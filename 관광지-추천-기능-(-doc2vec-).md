## 전체 코드

<details>
 <summary>이미지</summary>

![image](https://github.com/IF-TG/spring/assets/47065431/2d7ead66-6c2f-4689-a729-c11a81f551d7)

</details>


<details>
 <summary>관광지 벡터 코드</summary>

```java

@Component
@Slf4j
public class DestinationVectorImpl implements DestinationVector{
    private final EmbeddingModel em;
    private double[][] destinationVector;
    private Map<Long, Integer> mapping;
    private final DestinationOverviewNounExtractor de;

    @Value("${nlp.doc2vec.learnRate}")
    private Double learnRate;

    @Value("${nlp.doc2vec.epoch}")
    private int epoch;

    @Value("${nlp.dimension}")
    private Integer dimension;

    @Value("${nlp.doc2vec.pv_dm.window}")
    private Integer window;

    private boolean isReady;

    public DestinationVectorImpl(@Qualifier("PvDMUsingDestinationOverviewVector") EmbeddingModel em, DestinationOverviewNounExtractor de) {
        this.em = em;
        this.de = de;
        this.isReady = false;
    }

    @Override
    @Time
    public void init(){
        destinationVector = em.learningWeight(
                LearningBuilder.builder()
                        .epoch(epoch)
                        .learnRate(learnRate)
                        .dimension(dimension)
                        .documentWordList(initAndGetDocumentWordList())
                        .window(window)
                        .build()
        ).getInputHiddenWeight();
        isReady = true;
    }

    @Override
    public double[] getVectorByDestinationId(Long destinationId){
        if (!isReady)throw new RuntimeException("not ready destination vector");
        Integer mappingIdx = mapping.get(destinationId);
        if (mappingIdx==null){
            log.info("{} have no mappingIdx", destinationId);
            return null;
        }
        return destinationVector[mappingIdx];
    }

    @Override
    public double[] getVectorByIdx(Integer idx) {
        return destinationVector[idx];
    }

    @Override
    public Map<Long, Integer> getMapping(){
        return mapping;
    }

    private List<List<String>> initAndGetDocumentWordList() {
        Map<Long, List<String>> allNounMappingByDestination = de.findAllNounMappingByDestination();
        initArray(allNounMappingByDestination);
        return getDocumentWordList(allNounMappingByDestination);
    }

    private List<List<String>> getDocumentWordList(Map<Long, List<String>> allNounMappingByDestination) {
        List<List<String>> documentWordList = new ArrayList<>();
        AtomicInteger index = new AtomicInteger(0);
        allNounMappingByDestination.keySet().forEach(destinationId->{
            mapping.put(destinationId, index.getAndIncrement());
            documentWordList.add(allNounMappingByDestination.get(destinationId));
        });
        return documentWordList;
    }

    private void initArray(Map<Long, List<String>> allNounMappingByDestination) {
        destinationVector = new double[allNounMappingByDestination.size()][dimension];
        mapping = new HashMap<>();
    }
}

```

</details>

<details>
 <summary>PV-DM</summary>

```java

@Component("PvDMUsingDestinationOverviewVector")
@RequiredArgsConstructor
@Slf4j
public class PvDMUsingDestinationOverviewVector implements Doc2Vec {
    private final Morpheme morpheme;
    private final Word2Vec word2Vec;
    private final DestinationWordVector dv;
    private final Backpropagation bp;

    @Override
    public WeightBuilder learningWeight(LearningBuilder builder) {
        validWeightBuilder(builder);

        for (int i = 0; i<builder.getEpoch(); i++){
            learn(builder);
        }

        return builder.getWeightBuilder();
    }

    private void learn(LearningBuilder builder) {
        for (int documentIdx = 0; documentIdx< builder.getDocumentWordList().size(); documentIdx++){
            validWordListSize(builder, documentIdx);
            int wordListSize = builder.getDocumentWordList().get(documentIdx).size();
            for (int targetIdx = builder.getWindow(); targetIdx<wordListSize; targetIdx++){
                double[] inputVector = getInputVector(builder, documentIdx, targetIdx);
                double[] result = forwardPass(builder, inputVector);
                learning(builder, documentIdx, targetIdx, inputVector, result);
            }
        }
        normalized(builder);
    }
    private void normalized(LearningBuilder builder) {
        double[][] vectors = builder.getWeightBuilder().getInputHiddenWeight();
        for (double[] vec : vectors){
            NormalizedVector.normalizedVector(vec);
        }
    }

    private static void validWordListSize(LearningBuilder builder, int documentIdx) {
        if( builder.getDocumentWordList().get(documentIdx).size()<= builder.getWindow())
            throw new RuntimeException("The length of the document " + documentIdx + " is shorter than the window size, so it will not be trained.");
    }

    private double[] getInputVector(LearningBuilder builder, int documentIdx, int targetIdx) {
        double[] inputVector = new double[builder.getDimension()];
        arraySum(inputVector, builder.getWeightBuilder().getInputHiddenWeight()[documentIdx]);
        for (int inputVectorIdx = targetIdx - builder.getWindow(); inputVectorIdx< targetIdx; inputVectorIdx++){
            double[] inputWordVector = dv.getVectorByString( builder.getDocumentWordList().get(documentIdx).get(inputVectorIdx));
            arraySum(inputVector, inputWordVector);
        }
        divideVector(inputVector, builder.getWindow()+1);
        return inputVector;
    }

    private double[] forwardPass(LearningBuilder builder, double[] inputVector) {
        return bp.forwardPassVectorWithSoftmax(
                inputVector,
                builder.getWeightBuilder().getHiddenOutputWeight(),
                ActivationFunction.linear()
        );
    }

    private void learning(LearningBuilder builder, int documentIdx, int targetIdx, double[] inputVector, double[] result) {
        bp.learnVectorForOneHotOutputWithSoftmax(
                inputVector,
                builder.getWeightBuilder().getInputHiddenWeight()[documentIdx],
                builder.getWindow()+1.0,
                builder.getWeightBuilder().getHiddenOutputWeight(),
                builder.getLearnRate(),
                result,
                targetIdx,
                ActivationFunctionDifferential.linear()
        );
    }

    private static void divideVector(double[] inputVector, double divisor) {
        for (int dimensionIdx = 0; dimensionIdx < inputVector.length; dimensionIdx++){
            inputVector[dimensionIdx] /= divisor;
        }
    }

    private static void arraySum(double[] baseArray, double[] array){
        for (int i = 0; i<baseArray.length; i++){
            baseArray[i] += array[i];
        }
    }

    @Override
    public double[] forwardPassWithSoftmax(WeightBuilder weightBuilder, int oneHotInput) {
        return word2Vec.forwardPassWithSoftmax(weightBuilder, oneHotInput);
    }

    public void validWeightBuilder(LearningBuilder builder) {
        if (builder.getWeightBuilder()==null){
            initWeightBuilder(builder);
        }else{
            if (builder.getWeightBuilder().getHiddenOutputWeight()==null|| builder.getWeightBuilder().getInputHiddenWeight()==null){
                initWeightBuilder(builder);
            }
        }
    }

    private void initWeightBuilder(LearningBuilder builder) {
        WeightBuilder weightBuilder = initParameter(builder);
        builder.setWeightBuilder(weightBuilder);
    }
    private WeightBuilder initParameter(LearningBuilder builder) {
        double[][] inputHiddenWeight = InitArray.initArrayToRandom(builder.getDocumentWordList().size(), builder.getDimension());
        double[][] hiddenOutputWeight = InitArray.initArrayToRandom(builder.getDimension(), morpheme.getWordIdxMap().size());
        return WeightBuilder
                .builder()
                .inputHiddenWeight(inputHiddenWeight)
                .hiddenOutputWeight(hiddenOutputWeight)
                .build();
    }
}

```

</details>

<details>
 <summary>벡터 계산</summary>

```java

@Component
@Slf4j
public class ShallowNeuralNetwork implements Backpropagation{
   /**
   *  다른 함수들은 생략
   */

    @Override
    public void learnVectorForOneHotOutputWithSoftmax(
            double[] inputVector,
            double[] learningVector,
            @Nullable Double avg,
            double[][] hiddenOutputWeight,
            Double learnRate,
            double[] result,
            int targetIdx,
            Function<Double, Double> activationFunctionDifferential){
        double[] delta = new double[result.length];

        int resultSize = result.length;
        for (int i =0; i<resultSize; i++){
            if (i == targetIdx){
                delta[i] = result[i]-1;
            }else{
                delta[i] = result[i];
            }
        }
        int dimension = inputVector.length;
        for (int i =0; i<dimension; i++){
            double hiddenDelta = 0;
            for (int j =0; j<resultSize; j++){
                hiddenOutputWeight[i][j]-=learnRate*inputVector[i]*delta[j];
                hiddenDelta += hiddenOutputWeight[i][j]*delta[j];
            }
            hiddenDelta *= activationFunctionDifferential.apply(inputVector[i]);

            learningVector[i] -= learnRate*hiddenDelta/(avg==null?1:avg);
        }
    }

    @Override
    public double[] forwardPassWithSoftmaxForOneHotEncoding(
            double[][] inputHiddenWeight,
            double[][] hiddenOutputWeight,
            int oneHotInput,
            Function<Double, Double> activationFunc) {
        double[] result = forwardPassForOneHotEncoding(inputHiddenWeight, hiddenOutputWeight, oneHotInput, activationFunc);
        return ActivationFunction.softmaxArray().apply(result);
    }

    private static double[] forwardPassForOneHotEncoding(
            double[][] inputHiddenWeight,
            double[][] hiddenOutputWeight,
            int oneHotInput,
            Function<Double, Double> activationFunc) {
        int size = hiddenOutputWeight[0].length;
        int dimension = inputHiddenWeight[0].length;
        double[] result = new double[size];
        for (int i = 0; i<dimension; i++){
            for (int j = 0; j<size; j++){
                result[j] += activationFunc.apply(inputHiddenWeight[oneHotInput][i])*hiddenOutputWeight[i][j];
            }
        }
        return result;
    }
}

```

</details>

## 개발 배경 및 동기

<details>

### 기존 방식
`word2vec`와 `text rank`를 이용하여 관광지 검색 기능을 만든 후 이를 통해 관광지 추천 기능을 만들고자 했다. 처음에는 `text rank`로 추출한 키워드들의 `word2vec`상에서의 벡터들로 평균을 구한 값을 해당 관광지의 대표 벡터로 하고자 했다. 이는 `word2vec` 상에서 가까울 수록 `text rank`의 연결 강도가 강해지므로 추출된 키워드들은 벡터 상에서 가까울 것이라고 생각했기 때문이다. 하지만 성능이 그리 좋지 않았다. 추출된 키워드들은 다른 모든 키워드들과 가까운 것이 아니라 2개 이상의 독립된 군집을 가지는 경우가 더 많았고 이를 평균으로 구하기 때문에 성능이 좋지 않았다. 

### 현재 방식
때문에 기존 `word2vec`를 이용하여 확장된 `doc2vec`, 그 중 `pv-dm`을 사용하였다. `pv-dm`은 문서id 가 포함된 `CBOW`와 상당히 유사하다. 또한 동시에 단어 벡터를 학습하는데 이때 단어의 벡터를 `word2vec`에서 이미 학습된 데이터를 가져와 전이 학습을 시켰다. 적어도 학습 시간이 단축되는 효과를 가질 수 있었다. 이렇게 얻은 `doc2vec`에 대해 유저 고유한 벡터들에 대해 코사인 유사도를 통해 유사한 관광지들을 추천한다. 코사인 유사도를 통해 검색하는 기능은 `elasitcsearch`의 `scriptScore`로 구현하였다. 


</details>

### DestinationVector

```java

private double[][] destinationVector;
private Map<Long, Integer> mapping;

/**
* 생략
*/


public DestinationVectorImpl(@Qualifier("PvDMUsingDestinationOverviewVector") EmbeddingModel em, DestinationOverviewNounExtractor de) {
        this.em = em;
        this.de = de;
        this.isReady = false;
    }

    @Override
    @Time
    public void init(){
        destinationVector = em.learningWeight(
                LearningBuilder.builder()
                        .epoch(epoch)
                        .learnRate(learnRate)
                        .dimension(dimension)
                        .documentWordList(initAndGetDocumentWordList())
                        .window(window)
                        .build()
        ).getInputHiddenWeight();
        isReady = true;
    }

```
현재 `EmbeddingMode` 의 구현체는 `skip gram`, `pv-dm`, `dbow` 등이 있으므로 `@Qualifier`를 통해 `pv-dm`을 가져왔다. 해당 `pv-dm`은 `word2vec`에서 학습한 `DestinationOverview` 단어의 벡터를 가져오기 때문에 문서 벡터만 학습을 시키면 된다. mapping은 문서 고유id와 벡터의 id를 매핑시키는 용도이다. 

### EDestinationSaveServiceImpl

```java

@Service
@Slf4j
@RequiredArgsConstructor
public class EDestinationSaveServiceImpl implements EDestinationSaveService{
    private final EDestinationRepository eDestinationRepository;
    private final TextRank textRank;
    private final DestinationVector destinationVector;

    @Override
    public void saveEDestination(List<Destination> destinationList) {
        log.info("destinationList size = {}", destinationList.size());
        destinationList.forEach(d->{
            List<String> keywordList = textRank.textRank(d.getOverview());
            double[] vectorByDestinationId = destinationVector.getVectorByDestinationId(d.getId());
            EDestination eDestination = getEDestination(d, keywordList, vectorByDestinationId);
            eDestinationRepository.save(eDestination);
        });
    }

```

최종적으로 `elasticsearch`에 저장되는 데이터는 `gpt`의 답변과 매칭시키기 위한 `text rank`로 추출한 키워드들과, `DestinationVector`에서 `pv-dm`을 통해 생성된 벡터들을 저장한다. `pv-dm`으로 생성된 벡터들은 유저 고유 벡터들과 코사인 유사도를 통해 사용자에게 관광지가 추천될 것이다.

## PV-DM

기본적으로 `word2vec`의 `cbow`와 유사하다. 단지 문서 벡터만 추가된 것이다.  CBOW 모델이 주변 단어들을 이용해 중심 단어를 예측하는 것과 비슷하게, PV-DM은 문서 벡터를 추가하여 문서 내에서 단어를 예측한다. 이를 통해 문서의 벡터와 함께 단어의 벡터 또한 학습한다. 하지만 `word2vec`로 이미 단어를 학습했기 때문에 해당 벡터들을 고정 시키고 문서 벡터만 학습 시켰다. 적어도 학습 시간 단축의 효과를 가질 수 있었다. 또한 단어 벡터들을 파일로 저장하기 때문에 잘 학습된 벡터들을 선택하여 사용할 수 있다. 이렇게 생성한 관광지 문서의 벡터들을 해당 관광지의 대표 벡터로 `elasticsearch`에 저장했다.

<details>
 <summary>자세히</summary>

```java
    @Override
    public WeightBuilder learningWeight(LearningBuilder builder) {
        validWeightBuilder(builder);
        for (int i = 0; i<builder.getEpoch(); i++){
            learn(builder);
        }
        return builder.getWeightBuilder();
    }

public void validWeightBuilder(LearningBuilder builder) {
        if (builder.getWeightBuilder()==null){
            initWeightBuilder(builder);
        }else{
            if (builder.getWeightBuilder().getHiddenOutputWeight()==null|| builder.getWeightBuilder().getInputHiddenWeight()==null){
                initWeightBuilder(builder);
            }
        }
    }
```

`validWeightBuilder`는 올바른 `LearningBuilder`인지 검사한다. 이때 미리 초기화된 연결 강도가 없을 경우 생성한다. 생성할 때의 값은 작은 랜덤 값을 가진다. 이후 `epoch`만큼 학습을 반복 시키며 각각의 문서 별로 학습이 진행된다. 

```java

private void learn(LearningBuilder builder) {
        for (int documentIdx = 0; documentIdx< builder.getDocumentWordList().size(); documentIdx++){
            validWordListSize(builder, documentIdx);
            int wordListSize = builder.getDocumentWordList().get(documentIdx).size();
            for (int targetIdx = builder.getWindow(); targetIdx<wordListSize; targetIdx++){
                double[] inputVector = getInputVector(builder, documentIdx, targetIdx);
                double[] result = forwardPass(builder, inputVector);
                learning(builder, documentIdx, targetIdx, inputVector, result);
            }
        }
        NormalizedVector.normalizedVector(builder.getWeightBuilder().getInputHiddenWeight());
    }

private double[] getInputVector(LearningBuilder builder, int documentIdx, int targetIdx) {
        double[] inputVector = new double[builder.getDimension()];
        arraySum(inputVector, builder.getWeightBuilder().getInputHiddenWeight()[documentIdx]);
        for (int inputVectorIdx = targetIdx - builder.getWindow(); inputVectorIdx< targetIdx; inputVectorIdx++){
            double[] inputWordVector = dv.getVectorByString( builder.getDocumentWordList().get(documentIdx).get(inputVectorIdx));
            arraySum(inputVector, inputWordVector);
        }
        divideVector(inputVector, builder.getWindow()+1);
        return inputVector;
    }

    private double[] forwardPass(LearningBuilder builder, double[] inputVector) {
        return bp.forwardPassVectorWithSoftmax(
                inputVector,
                builder.getWeightBuilder().getHiddenOutputWeight(),
                ActivationFunction.linear()
        );
    }

    private void learning(LearningBuilder builder, int documentIdx, int targetIdx, double[] inputVector, double[] result) {
        bp.learnVectorForOneHotOutputWithSoftmax(
                inputVector,
                builder.getWeightBuilder().getInputHiddenWeight()[documentIdx],
                builder.getWindow()+1.0,
                builder.getWeightBuilder().getHiddenOutputWeight(),
                builder.getLearnRate(),
                result,
                targetIdx,
                ActivationFunctionDifferential.linear()
        );
    }
```

`inputVector`는 주변  단어들의 벡터들을 가져오고 문서 벡터와 모두 합하여 평균 벡터를 만든다. 이후 `forwardPass`를 호출하여 `Backpropagation` 클래스에서 `forwardPassVectorWithSoftmax`를 통해 벡터들을 계산시킨다. 이후 `learnVectorForOneHotOutputWithSoftmax` 함수를 통해 학습시킨다. 마지막에 `NormalizedVector`로 L2 정규화를 했다. 이는 벡터들의 크기를 1로 고정시키며 코사인 유사도 계산에 있어서 유용하다. 

```java

@Override
    public double[] forwardPassVectorWithSoftmax(
            double[] inputVector,
            double[][] hiddenOutputWeight,
            Function<Double, Double> activationFunc
    ){
        double[] result = new double[hiddenOutputWeight[0].length];
        int dimension = inputVector.length;
        int resultSize = result.length;
        for (int i = 0; i<dimension; i++){
            for (int j = 0; j<resultSize; j++){
                result[j] += inputVector[i] * hiddenOutputWeight[i][j];
            }
        }
        return ActivationFunction.softmaxArray().apply(result);
    }

```

`Backpropagation`의 구현체인 `ShallowNeuralNetwork`의 `forwardpass`이다. 히든 레이어의 활성화 함수가 없으므로 사실상 벡터들의 행렬곱이다. 이후 결과에 softmax를 취했다.

```java

@Override
    public void learnVectorForOneHotOutputWithSoftmax(
            double[] inputVector,
            double[] learningVector,
            @Nullable Double avg,
            double[][] hiddenOutputWeight,
            Double learnRate,
            double[] result,
            int targetIdx,
            Function<Double, Double> activationFunctionDifferential){
        double[] delta = new double[result.length];

        int resultSize = result.length;
        for (int i =0; i<resultSize; i++){
            if (i == targetIdx){
                delta[i] = result[i]-1;
            }else{
                delta[i] = result[i];
            }
        }
        int dimension = inputVector.length;
        for (int i =0; i<dimension; i++){
            double hiddenDelta = 0;
            for (int j =0; j<resultSize; j++){
                hiddenOutputWeight[i][j]-=learnRate*inputVector[i]*delta[j];
                hiddenDelta += hiddenOutputWeight[i][j]*delta[j];
            }
            hiddenDelta *= activationFunctionDifferential.apply(inputVector[i]);

            learningVector[i] -= learnRate*hiddenDelta/(avg==null?1:avg);
        }
    }

```

`pv-dm`은 `skip gram`혹은 `dbow`와 반대로 하나의 단어를 예측한다. 따라서 타겟 단어 하나에 대해 벡터들을 학습시킨다. 이때 입력 벡터들의 합에 평균을 가했으므로 히든 오차에서도 평균을 가했다.

</details>

## elasticsearch

`elasticsearch`는 `pv-dm`을 통해 생성한 벡터를 저장하고 `script scrore`쿼리를 통해 코사인 유사도 등, 검색 결과 점수를 조정할 수 있다. 이를 통해 유저 고유 벡터와 코사인 유사도를 가해 점수를 계산하여 사용자의 성향이 비슷한 관광지들을 추천하는데 사용했다. 이때 유저 고유 벡터는 관광지가 가지는 벡터와 같은 크기의 임의로 지정한 작은 값을 가지게 했다. (추후 모니터링 후 변경 가능) 유저 벡터는 관광지를 클릭하면, 즉 `/destination/detail`을 호출하면 비동기로 유저 벡터를 해당 관광지 벡터에 가깝게 조정했다 (변화량) = 0.05*((관광지 벡터)-(유저벡터)). 

<details>
 <summary>자세히보기</summary>

```java

@Document(indexName = "e_destination")
@Getter
@Mapping(mappingPath = "elastic/destination-mapping.json")
@Setting(settingPath = "elastic/destination-setting.json")
@AllArgsConstructor
@Builder
public class EDestination {
    @Id
    private Long id;
   //생략
    @Field(type = FieldType.Dense_Vector, dims = 100)
    private double[] embedding;
}

```
`embedding`을 `@Field`을 통해 `DenseVector`로 지정했다. 이는 `dims`의 크기만큼 벡터 데이터를 저장한다. 

```java

private List<EDestination> findByUserVectorAndContentType(String field, double[] userVector, Pageable pageable){
        Script script = getScript(userVector);

        NativeQuery query = NativeQuery.builder()
                                       .withQuery(q -> q
                                               .scriptScore(scriptScoreQueryBuilder -> scriptScoreQueryBuilder
                                                       .script(script)
                                                       .query(QueryBuilders.bool().filter(QueryBuilders.term(builder-> builder.field("contentType").value(field))).filter(QueryBuilders.exists(builder -> builder.field("embedding"))).build()._toQuery())
                                               )
                                       )
                                       .withPageable(pageable)
                                       .build();
        System.out.println("query = " + query.getQuery().toString());
        return elasticsearchOperations.search(query, EDestination.class).stream()
                                      .map(SearchHit::getContent).toList();
    }

    private Script getScript(double[] userVector){
        JsonData jsonData;
        try{
           jsonData = JsonData.fromJson(new JsonMapper().writeValueAsString(userVector));

        }catch (JsonProcessingException e) {
            throw new RuntimeException(e);
        }


        return Script.of(
                builder -> builder.inline(InlineScript.of(inline->
                        inline.lang(ScriptLanguage.Painless)
                              .source("cosineSimilarity(params.query_vector, 'embedding') + 1.0")
                              .params(Collections.singletonMap("query_vector", jsonData)))
                        )
        );
    }

```

</details>


