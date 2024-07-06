<details>
 <summary>전체 코드</summary>

```java 

@Component
@Slf4j
@RequiredArgsConstructor
public class TextRankImpl implements TextRank{
    private final Morpheme morpheme;
    private final TextRankWeight textRankWeight;

    @Value("${nlp.textrank.window}")
    private Integer windowSize;
    @Value("${nlp.epsilon}")
    private Double epsilon;
    @Value("${nlp.textrank.d}")
    private Double d;


    @Override
    public List<String> textRank(String text){
        List<String> noneByText = new ArrayList<>(morpheme.getNounByString(text));
        Map<String, Integer> wordIdxMap = getInputTextDictionary(noneByText);
        double[][] link = new double[wordIdxMap.size()][wordIdxMap.size()];
        double[] point = new double[wordIdxMap.size()];
        Arrays.fill(point, 1);
        initLink(noneByText, wordIdxMap, link);
        initWeight(wordIdxMap, link);
        calculating(link, point);
        return getResultKeywordList(wordIdxMap, point);
    }

    private static Map<String, Integer> getInputTextDictionary(List<String> noneByText) {
        Map<String, Integer> wordIdxMap = new HashMap<>();
        int count = 0;
        for (String s : noneByText) {
            if (!wordIdxMap.containsKey(s)) {
                wordIdxMap.put(s, count);
                count++;
            }
        }
        return wordIdxMap;
    }

    private void calculating(double[][] link, double[] point) {
        double threshold = 1;
        int size = point.length;
        while(epsilon<threshold){
            threshold = 0;
            for (int i = 0; i< size; i++){
                double score = 0;
                for (int j = 0; j< size; j++){
                    if (link[j][i]==0)continue;
                    double linkedNodeWeightSum = 0;
                    for (int k = 0; k< size; k++){
                        linkedNodeWeightSum += link[j][k];
                    }
                    score += link[j][i]/linkedNodeWeightSum* point[j];
                }
                double oldPoint = point[i];
                point[i] = (1-d) + d*score;
                threshold += (point[i]-oldPoint)*(point[i]-oldPoint);

            }
            threshold = Math.sqrt(threshold);
        }
    }
    private void initLink(List<String> noneByText, Map<String, Integer> wordIdxMap, double[][] link) {
        for (int i = 0; i< noneByText.size()-windowSize; i++){
            int startWindow = Math.max(0, i-windowSize);
            int endWindow = Math.min(noneByText.size(), i+windowSize+1);
            int windowIdx = switch (i) {
                case 0 -> 0;
                case 1 -> 1;
                default -> startWindow+windowSize;
            };
            String standWord = noneByText.get(windowIdx);
            for (int j = startWindow; j<endWindow; j++){
                if (j == windowIdx)continue;
                String linkedWord = noneByText.get(j);
                link[wordIdxMap.get(standWord)][wordIdxMap.get(linkedWord)] = 1;
                link[wordIdxMap.get(linkedWord)][wordIdxMap.get(standWord)] = 1;
            }
        }
    }
    private void initWeight(Map<String, Integer> wordIdxMap, double[][] link) {
        int inputTextDictionarySize= wordIdxMap.size();
        for (int i = 0; i< inputTextDictionarySize; i++){
            for (int j = 0; j< inputTextDictionarySize; j++){
                if (0==link[i][j])continue;
                int idxA = i;
                int idxB = j;
                String s1 = wordIdxMap.keySet().stream().filter(k-> wordIdxMap.get(k)==idxA).findFirst().orElseThrow(()->new NoSuchElementException("NoSuchElementException"));
                String s2 = wordIdxMap.keySet().stream().filter(k-> wordIdxMap.get(k)==idxB).findFirst().orElseThrow(()->new NoSuchElementException("NoSuchElementException"));
                link[i][j] *= textRankWeight.getScore(s1, s2)+1.0;
            }
        }
    }
    private static List<String> getResultKeywordList(Map<String, Integer> wordIdxMap, double[] point) {
        Integer[] idxList = IntStream.range(0, point.length)
                                     .boxed()
                                     .sorted(Comparator.comparingDouble(idx -> -point[idx]))
                                     .toArray(Integer[]::new);
        List<String> result  = new ArrayList<>();
        for (int i =0; i<10&&i<idxList.length; i++){
            int idx = i;
            result.add(wordIdxMap.keySet().stream().filter(k-> wordIdxMap.get(k).equals(idxList[idx])).findFirst().orElseThrow(()->new NoSuchElementException("NoSuchElementException")));
        }
        return result;
    }
}

```

</details>

### 시작

```java

    @Override
    public List<String> textRank(String text){
        List<String> noneByText = new ArrayList<>(morpheme.getNounByString(text)); //1
        Map<String, Integer> wordIdxMap = getInputTextDictionary(noneByText); //2
        double[][] link = new double[wordIdxMap.size()][wordIdxMap.size()]; //3
        double[] point = new double[wordIdxMap.size()]; //4
        Arrays.fill(point, 1); //4
        initLink(noneByText, wordIdxMap, link); //5
        initWeight(wordIdxMap, link); //5
        calculating(link, point); //6
        return getResultKeywordList(wordIdxMap, point); //7
    }

```

 1. 먼저 해당 문서로부터 명사들을 추출한다. 이때 `morpheme`는 kohonen이라는 형태소 추출 라이브러리를 사용해 사전을 만드는 클래스이다. 
 2. `wordIdxMap`은 해당 문서들로 인덱스를 첨부한 사전으로 만든다. 해당 인덱스는 1부터 중복되지 않은 단어의 개수이다. 어떤 단어가 어떤 인덱스인지 검색하기 위하여 존재한다.
 3.  `link`는 연결강도이며 두 단어가 동시 출현한적이 없다면 0이다. 
 4. `point`는 해당 단어의 점수를 나타낸다 (초기값은 1). `link`와 `point` 모두 중복되지 않는 단어의 수의 크기를 가진다. 
 5. `initLink`는 동시출현한 단어들끼리 연결하며 `initWeight`는 해당 연결된 간선들에 연결강도를 부여한다. 
 6. `calculating`은 text rank를 계산한다. 
 7. `getResultKeywordList`는 `point`를 나열하여 상위 10개를 추출한다.

### 간선 연결

```java

    private void initLink(List<String> noneByText, Map<String, Integer> wordIdxMap, double[][] link) {
        for (int i = 0; i< noneByText.size()-windowSize; i++){
            int startWindow = Math.max(0, i-windowSize);
            int endWindow = Math.min(noneByText.size(), i+windowSize+1);
            int windowIdx = switch (i) {
                case 0 -> 0;
                case 1 -> 1;
                default -> startWindow+windowSize;
            };
            String standWord = noneByText.get(windowIdx);
            for (int j = startWindow; j<endWindow; j++){
                if (j == windowIdx)continue;
                String linkedWord = noneByText.get(j);
                link[wordIdxMap.get(standWord)][wordIdxMap.get(linkedWord)] = 1;
                link[wordIdxMap.get(linkedWord)][wordIdxMap.get(standWord)] = 1;
            }
        }
    }

```

text rank는 동시출현한 단어들 끼리 간선으로 연결한다. 이때 `nounByText`는 문서에서 출현한 순서대로 추출한 명사들이다. 먼저 중심단어를 정하고 그 주변 window 크기만큼 서로 간선을 연결해준다. 

### 연결강도 초기화

``` java

    private void initWeight(Map<String, Integer> wordIdxMap, double[][] link) {
        int inputTextDictionarySize= wordIdxMap.size();
        for (int i = 0; i< inputTextDictionarySize; i++){
            for (int j = 0; j< inputTextDictionarySize; j++){
                if (0==link[i][j])continue;
                int idxA = i;
                int idxB = j;
                String s1 = wordIdxMap.keySet().stream().filter(k-> wordIdxMap.get(k)==idxA).findFirst().orElseThrow(()->new NoSuchElementException("NoSuchElementException"));
                String s2 = wordIdxMap.keySet().stream().filter(k-> wordIdxMap.get(k)==idxB).findFirst().orElseThrow(()->new NoSuchElementException("NoSuchElementException"));
                link[i][j] *= textRankWeight.getScore(s1, s2)+1.0;
            }
        }
    }

```

`link`를 돌며 연결된 간선들을 word2vec를 이용한 두 단어의 코사인 유사도로 연결강도를 설정한다. 이때 코사인 유사도는 -1부터 1인데 text rank에 오작동을 일으켜 최소값을 0으로 만들었다. 

### 계산

```java

    private void calculating(double[][] link, double[] point) {
        double threshold = 1;
        int size = point.length;
        while(epsilon<threshold){
            threshold = 0;
            for (int i = 0; i< size; i++){
                double score = 0;
                for (int j = 0; j< size; j++){
                    if (link[j][i]==0)continue;
                    double linkedNodeWeightSum = 0;
                    for (int k = 0; k< size; k++){
                        linkedNodeWeightSum += link[j][k];
                    }
                    score += link[j][i]/linkedNodeWeightSum* point[j];
                }
                double oldPoint = point[i];
                point[i] = (1-d) + d*score;
                threshold += (point[i]-oldPoint)*(point[i]-oldPoint);

            }
            threshold = Math.sqrt(threshold);
        }
    }

```

text rank의 계산식은 다음과 같다.

![image](https://github.com/IF-TG/spring/assets/47065431/1a9c9966-97b8-4cb2-8df3-4bcd81425bf4)

이때 d는 확률값으로 0.85로 설정했다. 즉 포인트를 계산중인 단어가 연결된 단어들에 대해 영향력이 얼마나 큰지에 따라 `point`가 결정된다. 이때 `threshold`는 수렴했는지를 확인하기 위해 존재하며 학습 변화량이 `epsilon`보다 작을때까지 반복한다. 

#### text rank 로 추출한 예시
경복궁 = [경복궁, 국립, 근정전, 향원정, 때, 대표, 왕궁, 월대, 건물, 세조]<br>
가쯔야 = [돈까스, 대표, 메뉴, 일식당, 일본식, 위치, 부근, 서울특별시, 매장]