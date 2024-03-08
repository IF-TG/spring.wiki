## 전체 코드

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