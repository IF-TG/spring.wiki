#### 매핑 및 세팅
<details>
 <summary>자세히 보기</summary>

```json

{
  "analysis": {
    "analyzer": {
      "korean": {
        "type": "nori"
      }
    }
  }
}

{
  "properties": {
    "id": {
      "type": "long"
    },
    "title": {
      "type": "text",
      "analyzer": "korean"
    },
    "info": {
      "type": "text",
      "analyzer": "korean"
    },
    "blindInfo": {
      "type": "text",
      "analyzer": "korean"
    },
    "thumbnailUrl": {
      "type": "keyword"
    },
    "keywordList": {
      "type": "text",
      "analyzer": "korean"
    },
    "address": {
      "type": "text",
      "analyzer": "korean"
    },
    "contentType": {
      "type": "keyword"
    },
    "category": {
      "properties": {
        "largeCategory": {
          "type": "keyword"
        },
        "middleCategory": {
          "type": "keyword"
        },
        "smallCategory": {
          "type": "keyword"
        }
      }
    }
  }
}

````

</details>

#### 매핑 객체

<details>
 <summary>자세히 보기</summary>

```java

@Document(indexName = "e_destination")
@Getter
@Mapping(mappingPath = "elastic/destination-mapping.json")
@Setting(settingPath = "elastic/destination-setting.json")
@AllArgsConstructor
@ToString
@Builder
public class EDestination {
    @Id
    private Long id;
    private String title;
    private List<String> keywordList;
    private String thumbnailUrl;
    private String info;
    private String blindInfo;
    private String address;
    private Category category;
    private ContentType contentType;
}

```

</details>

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
            relatedKeywordList = chatGptRelatedKeywordListMap.get(keyword).getKeywordList();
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
            relatedKeywordList = chatGptRelatedKeywordListMap.get(keyword).getKeywordList();
            isGptRelated = true;
        }else{
            new Thread(()->chatGptRelatedKeywordListMap.put(keyword, new RelatedKeyword(chatGPT.findRelatedKeywords(keyword), LocalTime.now()))).start();
            relatedKeywordList = new ArrayList<>();
        }
        List<EDestination> eDestinationList = eDestinationCustomRepository.findAllByUserKeywordAndGPTKeywordList(keyword, relatedKeywordList , pageable);
        return new ResponseFindEDestinationList(eDestinationList, isGptRelated);
    }

```

elasticsearch로부터 관광지들을 검색하는 부분이다. gpt의 답변을 가져오는 것은 동적으로 실행되기 때문에 클라이언트에게 이를 알리기 위해서 `isGptRelated`가 존재한다. GPT를 사용하는 방법은 다음 링크에 설명되어있다. 링크<<업데이트할 것>>. 최종적으로 `EDestinationCustomRepository`에서 `findAllByUserKeywordAndGPTKeywordList`를 호출해 검색을 실행한다.

### repository

<details>
 <summary>전체 코드</summary>

```java

@RequiredArgsConstructor
@Repository
@Slf4j
public class EDestinationCustomRepository {

    private final ElasticsearchOperations elasticsearchOperations;

    public List<EDestination> findAllByUserKeywordAndGPTKeywordList(String userKeyword, List<String> gptKeywordList, Pageable pageable){
        Query userQuery = getUserKeywordQuery(userKeyword);
        List<Query> keywordMatchQueryList = getGptKeywordQuery(gptKeywordList);
        Query query = QueryBuilders.bool().should(userQuery).should(keywordMatchQueryList).build()._toQuery();
        SearchHits<EDestination> response = getSearchHits(pageable, query);
        return response.getSearchHits().stream().map(
                SearchHit::getContent
        ).collect(Collectors.toList());
    }

    private static Query getUserKeywordQuery(String userKeyword) {
        return NativeQuery.builder()
                          .withQuery(
                                                   q-> q.multiMatch(MultiMatchQuery.of(builder->
                                                           builder
                                                                   .query(userKeyword)
                                                                   .fields("title^2", "info", "blind_info", "address")
                                                                   .boost(1.5f)
                                                                   .operator(Operator.Or)
                                                                   .type(TextQueryType.MostFields)
                                                   ))
                                           ).getQuery();
    }
    private static List<Query> getGptKeywordQuery(List<String> gptKeywordList) {
        return gptKeywordList.stream().map(
                keyword->
                        NativeQuery.builder().withQuery(
                                p->p.match(builder ->
                                        builder
                                                .field("keywordList")
                                                .query(keyword)
                                                .operator(Operator.Or)
                                )
                        ).getQuery()
        ).toList();
    }
    private SearchHits<EDestination> getSearchHits(Pageable pageable, Query query) {
        NativeQuery nativeQuery = NativeQuery.builder()
                        .withQuery(query)
                        .withPageable(pageable)
                .build();

        SearchHits<EDestination> response =  elasticsearchOperations.search(nativeQuery, EDestination.class);
        return response;
    }
}

```

</details>

```java

 public List<EDestination> findAllByUserKeywordAndGPTKeywordList(String userKeyword, List<String> gptKeywordList, Pageable pageable){
        Query userQuery = getUserKeywordQuery(userKeyword);
        List<Query> keywordMatchQueryList = getGptKeywordQuery(gptKeywordList);
        Query query = QueryBuilders.bool().should(userQuery).should(keywordMatchQueryList).build()._toQuery();
        SearchHits<EDestination> response = getSearchHits(pageable, query);
        return response.getSearchHits().stream().map(
                SearchHit::getContent
        ).collect(Collectors.toList());
    }

```

먼저 `getUserKeywordQuery`는 multi match를 이용해서 사용자가 입력한 키워드로 검색한다. 또한 GPT의 답변으로 받은 키워드들이 존재한다면 `getGptKeywordQuery`에서 쿼리로 묶는다. 이 두 쿼리를 boolean 쿼리의 should로 묶는다. 마지막으로 페이징과 함께 검색한다. ( 요구사항 변경으로 검색에 특수한 필터, 필수 검색어가 추가될 경우 `must`와 `filter`추가 예정 )


```java

private static Query getUserKeywordQuery(String userKeyword) {
        return NativeQuery.builder()
                          .withQuery(
                                  q-> q.multiMatch(MultiMatchQuery.of(builder-> 
                                                  builder
                                                          .query(userKeyword)
                                                          .fields("title^2", "info", "blind_info", "address")
                                                          .boost(1.5f)
                                                          .operator(Operator.Or)
                                                          .type(TextQueryType.MostFields)
                                                   ))
                                           ).getQuery();
    }

```

`getUserKeywordQuery`는 상술하듯 user가 작성한 키워드를 통해서 검색하는 부분이다. 먼저 multi match 를 사용하기 위해서 `NativeQuery`를 사용하였다. [NativeQuery](https://moondooo.tistory.com/2) 사용자가 결과 값을 예상하고 검색했을 때를 위하여 `title`을 더 중요하게 다루며 해당 multi match 는 다른 추가적인 쿼리보다 1.5배 더 중요하게 설정하였다. multi match의 기본 타입인 `BestFields`는 가장 잘 매칭되는 필드를 기준으로 매칭되는데 GPT 답변으로 오는 키워드가 제대로 반영되지 않을 가능성이 있다. 따라서 `MostFields`를 이용해 모든 필드에 대한 score를 계산하도록 했다.

```java
private static List<Query> getGptKeywordQuery(List<String> gptKeywordList) {
        return gptKeywordList.stream().map(
                keyword->
                        NativeQuery.builder().withQuery(
                                p->p.match(builder ->
                                        builder
                                                .field("keywordList")
                                                .query(keyword)
                                                .operator(Operator.Or)
                                )
                        ).getQuery()
        ).toList();
    }

```

GPT의 답변을 이용하는 해당 부분은 `NativeQuery`를 사용하여 match 쿼리 List를 만든다. 필드는 text rank<<링크 추가 예정>> 로 추출한 `keywordList`에 검색한다. GPT의 답변이 많을 수 있으므로 (최대 10개) 많은 수의 문서를 검색하는 것은 성능 저하를 일으킬 수 있어 keywordList에 한정했다. 
