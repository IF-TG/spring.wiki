<details>
 <summary>전체 코드</summary>

```java 

@Service
@Slf4j
@RequiredArgsConstructor
public class TextRankImpl implements TextRank{
    private final Morpheme morpheme;
    private final TextRankWeight textRankWeight;
    private final int windowSize = 2;
    private final double epsilon = 0.0001;
    private final double d = 0.85;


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
                int idxA = i;
                int idxB = j;
                String s1 = wordIdxMap.keySet().stream().filter(k-> wordIdxMap.get(k)==idxA).findFirst().orElseThrow(()->new NoSuchElementException("NoSuchElementException"));
                String s2 = wordIdxMap.keySet().stream().filter(k-> wordIdxMap.get(k)==idxB).findFirst().orElseThrow(()->new NoSuchElementException("NoSuchElementException"));
                link[i][j] *= Math.abs(textRankWeight.getScore(s1, s2));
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

[사용하는 위치](https://github.com/IF-TG/spring/wiki/GET-:-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5-(with-Elasticsearch,-Chat-GPT,-Word2Vec,-Text-Rank))

### Text Rank

 해당 text rank는 문서에서 키워드를 추출하는 알고리즘이다. 동시출현한 각 단어들이 간선으로 연결되며 해당 단어가 다른 단어들에게 얼마나 더 영향력을 끼치는지가 중요하다. 즉 많은 간선을 가지고 있거나 그러한 영향력이 강한 단어와 연결되어 있으면 점수가 더 높아진다. 그렇게 가장 높은 점수부터 나열하여 최대 10개까지의 단어를 핵심 키워드로 정한다.

### 구현 

경복궁 = [경복궁, 국립, 근정전, 향원정, 때, 대표, 왕궁, 월대, 건물, 세조]
가쯔야 = [돈까스, 대표, 메뉴, 일식당, 일본식, 위치, 부근, 서울특별시, 매장]