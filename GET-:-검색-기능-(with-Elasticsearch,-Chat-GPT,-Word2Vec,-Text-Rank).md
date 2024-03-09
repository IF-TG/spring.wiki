## 전체 구조
<details>
 <summary>사진</summary>

 ![전체 구조](https://github.com/IF-TG/spring/assets/47065431/b46467b2-1737-4272-87fa-d3078d57af99)

</details>

## 개발 배경 및 동기
<details>
 <summary>개발 배경 및 동기</summary>
본래 계획은 정보를 가져오는 tour api 에서 제공하는 검색 기능이나 trip advisor에서 제공하는 검색 기능을 제공하고자 했다.

#### 문제점
- [한국 관광 공사 tour api search api](https://www.data.go.kr/data/15101578/openapi.do#/API%20%EB%AA%A9%EB%A1%9D/searchKeyword1)

  - tour api 에서 제공하는 키워드 검색은 단순히 데이터베이스 Like문과 비슷한 기능 정도를 제공한다. 때문에 검색 기능이 미약하다.

- [trip advisor search api](https://tripadvisor-content-api.readme.io/reference/searchforlocations)
  
  - trip advisor의 검색 기능은 머신 러닝, 등 기능은 충실하지만 페이징을 지원하지 않는다. 즉 사용자가 어떤 검색을 할 때 최대 검색 가능 개수가 10개이다.

즉 tour api로부터 모든 데이터를 받아와서 직접 검색 기능을 만들게 되었다. 따라서 tour api 에서 제공하는 search api 보다 검색 성능이 높아야 하며 페이징을 지원해야한다.

#### 해결 과정
 
검색 기능을 구현하기 위해서는 다음과 같은 문제를 해결해야 했다. 
 1. 사용자의 쿼리는 무엇인가?
 2. 어떻게 사용자 쿼리에 응답해야 하는가?
 3. 검색 결과를 어떻게 보여줄 것인가?

1번 문제는 단순히 `elasticsearch` 에 사용자 입력을 작성해도 작동되지만 사용자의 쿼리를 추론하여 답하는 대화형 검색 기능을 만들어보고 싶었다. 무엇보다 `GPT` 를 쓰고 싶었다.

2번 문제는 `elasticsearch` 를 사용하였다. `elasticsearch` 는 역인덱스를 지원하고 `nori` 라는 한국어 형태소 분석도 제공한다. 때문에 스프링 데이터와 연계하여 사용하였다.

3번 문제는 단순히 문서를 사용해도 되지만 검색에서는 정렬은 굉장히 중요하다. 때문에 각 관광지 정보를 토대로 키워드를 추출해 `GPT`에서 추출한 키워드와 매칭시키는 방식을 선택했다. 또한 키워드에 대해 검색하면 모든 문서에 대해 검색하는 것보다 검색 속도가 빠를 것이다. 때문에 Text rank를 사용하였다.

</details>

## 구현

### Service 

<details>
 <summary>전체 코드</summary>

```java

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
@Slf4j
public class DestinationSearchServiceImpl implements DestinationSearchService{
    private final ChatGPT chatGPT;
    private final EDestinationCustomRepository eDestinationCustomRepository;
    private final Map<String, RelatedKeyword> chatGptRelatedKeywordListMap = new HashMap<>();
    private final UserSearchService userSearchService;
    private final UserRepository userRepository;
    private final DestinationScrapRepository destinationScrapRepository;
    private final int fixedRate = 600000;
    private final int resizingSize = 1000;
    @Getter
    @AllArgsConstructor
    private static class RelatedKeyword implements Comparable<RelatedKeyword> {
        private List<String> keywordList;
        private LocalTime createdAt;

        @Override
        public int compareTo(RelatedKeyword o) {
            return this.createdAt.compareTo(o.getCreatedAt());
        }

        public void updateTime(LocalTime now) {
            createdAt = now;
        }
    }

    @Getter
    @AllArgsConstructor
    private static class RelatedKeywordWithString{
        private String keyword;
        private RelatedKeyword relatedKeyword;
    }
    @Override
    public List<ResponseEDestinationDto> findAllByKeyword(Long userId, String keyword, Pageable pageable){
        saveSearchHistory(userId, keyword);
        ResponseFindEDestinationList response = findEDestinationList(keyword, pageable);
        List<EDestination> eDestinationList = response.getEDestinationList();
        List<Long> destinationScrapIdList = destinationScrapRepository.findAllWithDestinationByUserId(userId)
                                                                      .stream().map(ds->ds.getDestination().getId()).toList();
        return getResponseEDestinationDtoList(response, eDestinationList, destinationScrapIdList);
    }

    private void saveSearchHistory(Long userId, String keyword) {
        User user = userRepository.findById(userId).orElseThrow(()->new IllegalArgumentException("not found user"));
        userSearchService.saveKeywordHistory(user, keyword);
    }

    private static List<ResponseEDestinationDto> getResponseEDestinationDtoList(ResponseFindEDestinationList response, List<EDestination> eDestinationList, List<Long> destinationScrapIdList) {
        return eDestinationList.stream().map(ed -> ResponseEDestinationDto.builder()
                                                                          .id(ed.getId())
                                                                          .title(ed.getTitle())
                                                                          .thumbnailUrl(ed.getThumbnailUrl())
                                                                          .address(ed.getAddress())
                                                                          .largeCategory(ed.getCategory().getLargeCategory().getValue())
                                                                          .middleCategory(ed.getCategory().getMiddleCategory().getValue())
                                                                          .smallCategory(ed.getCategory().getSmallCategory().getValue())
                                                                          .contentType(ed.getContentType())
                                                                          .isScraped(destinationScrapIdList.contains(ed.getId()))
                                                                          .isGptRelated(response.isGptRelated)
                                                                          .build()).toList();
    }


    @Getter
    @AllArgsConstructor
    private static class ResponseFindEDestinationList{
        private List<EDestination> eDestinationList;
        private boolean isGptRelated;
    }
    private ResponseFindEDestinationList findEDestinationList(String keyword, Pageable pageable) {
        List<String> relatedKeywordList;
        boolean isGptRelated = false;
        if (chatGptRelatedKeywordListMap.containsKey(keyword)){
            RelatedKeyword relatedKeyword = chatGptRelatedKeywordListMap.get(keyword);
            relatedKeyword.updateTime(LocalTime.now());
            relatedKeywordList = relatedKeyword.getKeywordList();
            isGptRelated = true;
        }else{
            chatGPT.findRelatedKeywords(keyword).thenApply(result->chatGptRelatedKeywordListMap.put(keyword, new RelatedKeyword(result, LocalTime.now())));
            relatedKeywordList = new ArrayList<>();
        }
        List<EDestination> eDestinationList = eDestinationCustomRepository.findAllByUserKeywordAndGPTKeywordList(keyword, relatedKeywordList , pageable);
        return new ResponseFindEDestinationList(eDestinationList, isGptRelated);
    }

    @Scheduled(fixedRate = fixedRate)
    public void managementMap(){
        log.info("Scheduled start > resizing the chatGptRelatedKeywordListMap");
        PriorityQueue<RelatedKeywordWithString> q = new PriorityQueue<>(Comparator.comparing(RelatedKeywordWithString::getRelatedKeyword));
        chatGptRelatedKeywordListMap.keySet().forEach(c->q.add(new RelatedKeywordWithString(c, chatGptRelatedKeywordListMap.get(c))));
        while(resizingSize<chatGptRelatedKeywordListMap.size()){
            chatGptRelatedKeywordListMap.remove(q.poll().getKeyword());
        }
    }
}

```

</details>

```java

 @Override
    public List<ResponseEDestinationDto> findAllByKeyword(Long userId, String keyword, Pageable pageable){
        saveSearchHistory(userId, keyword);
        ResponseFindEDestinationList response = findEDestinationList(keyword, pageable);
        List<EDestination> eDestinationList = response.getEDestinationList();
        List<Long> destinationScrapIdList = destinationScrapRepository.findAllWithDestinationByUserId(userId)
                                                                      .stream().map(ds->ds.getDestination().getId()).toList();
        return getResponseEDestinationDtoList(response, eDestinationList, destinationScrapIdList);
    }

```

컨트롤러에서 키워드와 데이터베이스상에서의 유저 아이디를 받아 검색하는 기능을 수행한다. `findEDestinationList` 는 elasticsearch를 이용해 관련된 관광지를 검색한다. 또한 `destinationScrapIdList`에 유저가 스크랩한 관광지들의 `id`를 가져와 클라이언트에게 반환할 dto를 만드는 과정에 사용한다. `saveSearchHistory`는 `@Transactional(propagation = Propagation.REQUIRES_NEW)`를 사용하여 검색에 오류가 발생하더라도 롤백되지 않고 저장해 문제가 되는 검색기록을 알 수 있도록 했다.


```java
 
 private ResponseFindEDestinationList findEDestinationList(String keyword, Pageable pageable) {
        List<String> relatedKeywordList;
        boolean isGptRelated = false;
        if (chatGptRelatedKeywordListMap.containsKey(keyword)){
            RelatedKeyword relatedKeyword = chatGptRelatedKeywordListMap.get(keyword);
            relatedKeyword.updateTime(LocalTime.now());
            relatedKeywordList = relatedKeyword.getKeywordList();
            isGptRelated = true;
        }else{
            chatGPT.findRelatedKeywords(keyword).thenApply(result->chatGptRelatedKeywordListMap.put(keyword, new RelatedKeyword(result, LocalTime.now())));
            relatedKeywordList = new ArrayList<>();
        }
        List<EDestination> eDestinationList = eDestinationCustomRepository.findAllByUserKeywordAndGPTKeywordList(keyword, relatedKeywordList , pageable);
        return new ResponseFindEDestinationList(eDestinationList, isGptRelated);
    }

```

elasticsearch로부터 관광지들을 검색하는 부분이다. gpt의 답변을 가져오는 것은 동적으로 실행되기 때문에 클라이언트에게 이를 알리기 위해서 `isGptRelated`가 존재한다. 만약 이미 gpt의 답변이 존재한다면 해당 gpt의 답변을 좀 더 오래 유지시키기 위해서 답변을 가져온 시간을 업데이트해준다. 최종적으로 elasticsearch를 사용한 repository 인`EDestinationCustomRepository`에서 `findAllByUserKeywordAndGPTKeywordList`를 호출해 검색을 실행한다. 

### Elasticsearch

  해당 프로젝트에서는 elasticsearch를 검색 기능의 핵심으로 사용하였다. elasitcsearch는 일종의 no sql로 역인덱스를 통해 검색을 용이하게 해준다. 그외에도 분산된 저장 환경에도 알맞으며 Json 형태로 정보를 저장하고 검색한다. 또한 기본적으로 검색성능을 보장한다. elasticsearch로 검색하는 필드는 `title`, `address`, `info`, `blind info` 가 있다. 검색된 데이터의 정렬과 GPT의 답변을 매칭시키기 위해서 TEXT RANK 로 부터 추출된 키워드들을 `keywordList`에 저장한다. 검색 성능은 단순히 데이터베이스의 Like문을 사용하는 것보다 빠르며 기본적인 사용자의 오타에 반응하고 기본적인 검색성능을 발휘했다. 

#### 자세히

 - [elasticsearch](https://github.com/IF-TG/spring/wiki/Elasticsearch-(-spring-data-))


### Chat GPT API

 사용자의 쿼리로 부터 키워드들을 추론하는 역할을 한다. 예를 들어 사용자가 "나 배고파"라고 요청한다면 GPT는 "음식점", "맛집", "한식", "일식", ... 을 추천한다. 이와 같이 답변한 키워드들을 TEXT RANK에서 추출한 키워드들과 매칭시켜 검색결과를 사용자에게 반환한다. 

#### 자세히
 - [Chat GPT](https://github.com/IF-TG/spring/wiki/Chat-GPT-%EC%82%AC%EC%9A%A9-(-%EA%B2%80%EC%83%89--%EA%B8%B0%EB%8A%A5-))

<details>
 <summary><b>gpt 속도 극복</b></summary>
<br/>
<details>
 <summary>이전 버전</summary>   
   
![image](https://github.com/IF-TG/spring/assets/47065431/2b198867-5e11-4c15-8c98-5abf4aaeaed6)

**GPT 답변은 약 3초의 시간이 걸린다.**

```java

    private final Map<String, RelatedKeyword> chatGptRelatedKeywordListMap = new HashMap<>();

```

먼저 사용자의 쿼리가 들어오면 해당 쿼리가 map에 존재하는지 확인한다. map에 존재한다면 `RelatedKeyword`로 부터 GPT가 답변한 키워드 List들을 반환한다. 반대로 존재하지 않는다면 GPT에 비동기 요청하여 답변을 받아와 map에 넣는다. 때문에 이미 다른 누군가가 같은 쿼리를 하지 않는 이상 처음 사용자의 요청에서는 GPT의 답변의 효과를 보지 못한다. 대신 GPT의 답변을 받아와서 map에 저장된다면 유저가 다음 페이지를 요청하거나 클라이언트로부터 gpt가 반영된 답변(`isGptRelated')을 받을 때까지 요청해야한다. 이로인해 사용자는 처음에는 자신의 쿼리로 단순히 검색한 결과값을 받으며 이후에 gpt가 반영된 결과를 받는다. 대신 속도를 개선할 수 있으며 api 사용을 줄일 수 있다. **추후 radius의 사용을 고려중**

```java

@Scheduled(fixedRate = fixedRate)
    public void managementMap(){
        log.info("Scheduled start > resizing the chatGptRelatedKeywordListMap");
        PriorityQueue<RelatedKeywordWithString> q = new PriorityQueue<>(Comparator.comparing(RelatedKeywordWithString::getRelatedKeyword));
        chatGptRelatedKeywordListMap.keySet().forEach(c->q.add(new RelatedKeywordWithString(c, chatGptRelatedKeywordListMap.get(c))));
        while(resizingSize<chatGptRelatedKeywordListMap.size()){
            chatGptRelatedKeywordListMap.remove(q.poll().getKeyword());
        }
    }

```

해당 Map이 너무 커지는 것을 막기 위해서 10분마다 한번씩 가장 최근에 검색된 쿼리들로 정렬하여 오래된 쿼리들을 삭제하여 정해진 개수까지 삭제한다. 때문에 GPT의 답변이 사용되었다면 항상 현재 시간으로 다시 업데이트해줘야한다.
</details>

```java

@RequiredArgsConstructor
@Service
public class UserKeywordRedisCacheImpl implements UserKeywordRedisCache{
    private final RedisTemplate<String, List<String>> redisTemplate;
    private static final String USER_KEYWORD = "k_";

    @Override
    public List<String> getWordList(String keyword){
        List<String> wordList = redisTemplate.opsForValue().get(getKey(keyword));
        if (wordList!=null){
            redisTemplate.expire(getKey(keyword), 10, TimeUnit.HOURS);
        }
        return wordList;
    }

    @Override
    public void addWordList(String keyword, List<String> wordList){
        redisTemplate.opsForValue().set(getKey(keyword), wordList, 10, TimeUnit.HOURS);
    }
    private String getKey(String keyword) {
        return USER_KEYWORD + keyword;
    }
}

```

이제 Redis를 사용하여 사용자의 검색을 저장한다. 기본적인 구조는 <이전 버전>과 동일하지만 만료 시간을 설정하여 해당 요청이 더 이상 요청되지 않은지 10시간이 지나면 만료되도록 구현하였다.

</details>

### Text Rank

 해당 text rank는 문서에서 키워드를 추출하는 알고리즘이다. 동시출현한 각 단어들이 간선으로 연결되며 해당 단어가 다른 단어들에게 얼마나 더 영향력을 끼치는지가 중요하다. 즉 많은 간선을 가지고 있거나 그러한 영향력이 강한 단어와 연결되어 있으면 점수가 더 높아진다. 그렇게 가장 높은 점수부터 나열하여 최대 10개까지의 단어를 핵심 키워드로 정한다.

#### 자세히

 - [TEXT RANK](https://github.com/IF-TG/spring/wiki/TEXT-RANK-%ED%82%A4%EC%9B%8C%EB%93%9C-%EC%B6%94%EC%B6%9C)

### Word2Vec

 Text Rank는 문서의 길이가 어느정도 있어야 성능이 보장된다. 현제 데이터는 한국 관광 공사의 tour api 로 부터 가져온다. 문제는 이 데이터는 각 관광지에 대한 문서는 짧다. 때문에 전체 문서를 학습한 무언가로 text rank 의 성능을 높이고 싶었다. word2vec는 최종적으로 단어를 벡터로 표현하는 것으로서 의미가 비슷한 언어끼리는 코사인 유사도가 커진다. 즉 이 유사도를 TEXT RANK의 연결강도로 사용하여 의미상 가까이 있는 단어들 끼리 더 강한 연결강도를 가진다. 따라서 text rank와 word2vec 로 추출한 키워드들은 서로 비슷한 단어일 가능성이 높고, 해당 여행지는 일종의 클러스터로 간주할 수 있다.

 - [word2vec](https://github.com/IF-TG/spring/wiki/Word2Vec-(skip%E2%80%90gram))
