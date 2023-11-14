## 전체 구조
(사진 추가 예정)


## 개발 배경 및 동기
<details>
 <summary>개발 배경 및 동기</summary>
본래 계획은 정보를 가져오는 tour api 에서 제공하는 검색 기능이나 trip advisor에서 제공하는 검색 기능을 제공하고자 했다.

#### 문제점
- ![한국 관광 공사 tour api search api](https://www.data.go.kr/data/15101578/openapi.do#/API%20%EB%AA%A9%EB%A1%9D/searchKeyword1)

  - tour api 에서 제공하는 키워드 검색은 단순히 데이터베이스 Like문과 비슷한 기능 정도를 제공한다. 때문에 검색 기능이 미약하다.

- ![trip advisor search api](https://tripadvisor-content-api.readme.io/reference/searchforlocations)
  
  - trip advisor의 검색 기능은 머신 러닝, 등 기능은 충실하지만 페이징을 지원하지 않는다. 즉 사용자가 어떤 검색을 할 때 최대 검색 가능 개수가 10개이다.

즉 tour api로부터 모든 데이터를 받아와서 직접 검색 기능을 만들게 되었다. 따라서 tour api 에서 제공하는 search api 보다 검색 성능이 높아야 하며 페이징을 지원해야한다.

#### 해결 과정
 
검색 기능을 구현하기 위해서는 다음과 같은 문제를 해결해야 했다. 
 1. 사용자의 쿼리는 무엇인가?
 2. 사용자가 원하는 것은 무엇인가?
 3. 이 관광지는 무엇인가?

1번 문제는 단순히 `elasticsearch` 에 사용자 입력을 작성해도 작동되지만 사용자의 쿼리를 추론하여 답하는 대화형 검색 기능을 만들어보고 싶었다. 무엇보다 `GPT` 를 쓰고싶었다.

2번 문제는 `elasticsearch` 를 사용하였다. `elasticsearch` 는 역인덱스를 지원하고 `nori` 라는 한국어 형태소 분석도 제공한다. 때문에 스프링 데이터와 연계하여 사용하였다.

3번 문제는 단순히 문서를 사용해도 되지만 검색에서는 정렬은 굉장히 중요하다. 때문에 각 관광지 정보를 토대로 키워드를 추출해 `GPT`에서 추출한 키워드와 매칭시키는 방식을 선택했다. 또한 키워드에 대해 검색하면 모든 문서에 대해 검색하는 것보다 검색 속도가 빠를 것이다. 때문에 Text rank를 사용하였다.( word2vec는 추후에 추가되었다. )

</details>

## Word2Vec

![Skip gram](https://github.com/IF-TG/spring/assets/47065431/29e91d49-aade-4b6d-a2d9-104a7d627151)


 Word2Vec은 크게 다음과 같이 나뉘다.
 1. CBOW는 주변 단어로 중심 단어를 예측한다.
 2. Skip gram은 중심 단어를 통해 주변 단어를 예측한다.

word2Vec는 위와 같은 과정을 통해 결과적으로 단어들을 의미상의 벡터로 표현할 수 있다.
이 프로젝트는 의미 부분에서는 skip gram이 더 효과가 좋다고 하여 skip gram을 이용하였다. [출처](https://arxiv.org/pdf/1301.3781.pdf%C3%AC%E2%80%94%20%C3%AC%E2%80%9E%C5%93)(p. 7)

