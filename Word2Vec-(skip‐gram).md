<details>
 <summary>전체 소스코드</summary>

```java

public class Word2Vec2VImpl implements Word2Vec{
    protected final int DIMENSION = 100;
    private final double learnRate = 0.005;
    protected double [][] inputHiddenWeight;
    private double [][] hiddenOutputWeight;
    protected final Morpheme morpheme;
    private final int windowSize = 2;
    private final int epoch = 20;
    private Integer size;

    @Autowired
    public Word2Vec2VImpl(Morpheme morpheme){
        this.morpheme = morpheme;
    }


    @Override
    public void initData(){
        size = morpheme.getWordIdxMap().size();
        List<String> nounList = morpheme.findAllNounByDestination();
        initArray();
        for (int i = 0; i<epoch; i++){
            System.out.println("w1 > " + hiddenOutputWeight[0][0]);
            System.out.println("w2 > " + inputHiddenWeight[0][0]);
            System.out.println("epoch > " + i);
            learningWeight(nounList);
        }
    }

    private void learningWeight(List<String> nounList) {
        for (int i = 0; i< nounList.size()-windowSize; i++){
            int startWindow = Math.max(0, i-windowSize);
            int endWindow = Math.min(nounList.size(), i+windowSize+1);
            int windowIdx = switch (i) {
                case 0 -> 0;
                case 1 -> 1;
                default -> startWindow+windowSize;
            };
            int oneHotInput = morpheme.getIdx(nounList.get(windowIdx));
            for (int j = startWindow; j<endWindow; j++){
                if (j == windowIdx) continue;
                int oneHotOutput = morpheme.getIdx(nounList.get(j));
                double[] result = forwardPassWithSoftmax(oneHotInput);
                learn(result, oneHotInput, oneHotOutput);
            }
        }
    }

    private void learn(double[] result, int oneHotInput, int oneHotOutput) {
        double[] delta = new double[size];
        for (int i =0; i<size; i++){
            if (i == oneHotOutput){
                delta[i] = result[i]-1;
            }else{
                delta[i] = result[i];
            }
        }
        for (int i =0; i<DIMENSION; i++){
            double hiddenDelta = 0;
            for (int j =0; j<size; j++){
                hiddenOutputWeight[i][j]-=learnRate*inputHiddenWeight[i][oneHotInput]*delta[j];
                hiddenDelta += hiddenOutputWeight[i][j]*delta[j];
            }
            inputHiddenWeight[i][oneHotInput] -= learnRate*hiddenDelta;
        }
    }

    private double[] forwardPass(int oneHotInput) {
        double[] result = new double[size];
        for (int i =0; i<DIMENSION; i++){
            for (int j = 0; j<size; j++){
                result[j] += inputHiddenWeight[i][oneHotInput]*hiddenOutputWeight[i][j];
            }
        }
        return result;
    }

    private void initArray() {
        inputHiddenWeight = new double[DIMENSION][morpheme.getWordIdxMap().size()];
        hiddenOutputWeight = new double[DIMENSION][morpheme.getWordIdxMap().size()];
        initArrayToRandom(inputHiddenWeight);
        initArrayToRandom(hiddenOutputWeight);
    }

    private void initArrayToRandom(double[][] weightArray) {
        Random random  = new Random();
        int size = morpheme.getWordIdxMap().size();
        for (int i = 0; i < DIMENSION; i++) {
            for (int j = 0; j < size; j++) {
                weightArray[i][j] = -0.5 + random.nextDouble();
            }
        }
    }

    public double[] forwardPassWithSoftmax(int oneHotInput){
        double[] result = forwardPass(oneHotInput);
        double[] softmax = new double[result.length];
        double tmp = 0;
        double max = 0;
        for (double v : result){
            if (max<v){
                max = v;
            }
        }
        for (double v : result) {
            tmp += Math.exp(v-max);
        }
        for (int i =0; i<result.length; i++){
            softmax[i] = Math.exp(result[i]-max)/tmp;
        }
        return softmax;
    }
}

```

</details>

<details>
 <summary>이미지</summary>

![Skip gram](https://github.com/IF-TG/spring/assets/47065431/29e91d49-aade-4b6d-a2d9-104a7d627151)

</details>

 Word2Vec은 크게 다음과 같이 나뉘다.
 1. CBOW는 주변 단어로 중심 단어를 예측한다.
 2. Skip gram은 중심 단어를 통해 주변 단어를 예측한다.

word2Vec는 위와 같은 과정을 통해 결과적으로 단어들을 의미상의 벡터로 표현할 수 있다.
이 프로젝트는 의미 부분에서는 skip gram이 더 효과가 좋다고 하여 skip gram을 이용하였다. [출처](https://arxiv.org/pdf/1301.3781.pdf%C3%AC%E2%80%94%20%C3%AC%E2%80%9E%C5%93)(p. 7)

skip gram은 히든레이어의 활성화함수로 선형함수를 쓰며 출력 레이어에서 softmax를 사용하며 계산의 용이성과 오차가 잘 반영되는 cross-entropy를 사용한다.

#### 시작

```java

@Override
    public void initData(){
        size = morpheme.getWordIdxMap().size();
        List<String> nounList = morpheme.findAllNounByDestination();
        initArray();
        for (int i = 0; i<epoch; i++){
            learningWeight(nounList);
            System.out.println("w1 > " + hiddenOutputWeight[0][0]);
            System.out.println("w2 > " + inputHiddenWeight[0][0]);
            System.out.println("epoch > " + i);
        }
    }

```

~~출력문은 발산 확인용으로 넣었다.~~ 
morpheme은 komoran 형태소 분석 라이브러리를 사용해 데이터로부터 명사를 모은 사전을 만드는 클래스이다. `initArray()`는 [히든 노드 개수][사전 크기] 크기의 배열 2개를 작은 랜덤값으로 초기화하고 epoch만큼 연결강도를 학습시킨다. 

#### 타겟 노드, 입력 노드 설정

```java

private void learningWeight(List<String> nounList) {
        for (int i = 0; i< nounList.size()-windowSize; i++){
            int startWindow = Math.max(0, i-windowSize);
            int endWindow = Math.min(nounList.size(), i+windowSize+1);
            int windowIdx = switch (i) {
                case 0 -> 0;
                case 1 -> 1;
                default -> startWindow+windowSize;
            };
            int oneHotInput = morpheme.getIdx(nounList.get(windowIdx));
            for (int j = startWindow; j<endWindow; j++){
                if (j == windowIdx) continue;
                int oneHotOutput = morpheme.getIdx(nounList.get(j));
                double[] result = forwardPassWithSoftmax(oneHotInput);
                learn(result, oneHotInput, oneHotOutput);
            }
        }
    }

```

window 범위, 중심 단어 인덱스, 타겟값을 설정하여 계산함수 `forwardPassWithSoftmax`에 보낸다. 해당 메소드의 출력으로 데이터로부터 추출된 사전 크기(=출력노드 개수) 의 결과값이다. 해당 결과가와 타겟 단어 인덱스, 중심 단어 인덱스를 이용해 학습시킨다.

#### softmax

```java

public double[] forwardPassWithSoftmax(int oneHotInput){
        double[] result = forwardPass(oneHotInput);
        double[] softmax = new double[result.length];
        double tmp = 0;
        double max = 0;
        for (double v : result){
            if (max<v){
                max = v;
            }
        }
        for (double v : result) {
            tmp += Math.exp(v-max);
        }
        for (int i =0; i<result.length; i++){
            softmax[i] = Math.exp(result[i]-max)/tmp;
        }
        return softmax;
    }

```

해당 메소드는 `forward`메소드의 결과값에 softmax를 수행하는 함수이다. 자연상수에 제곱하는 연산이 필요하기 때문에 값이 넘어갈 수 있어 모든 값들을 최대 값으로 빼준 후 계산했다. softmax는 자연상수에 해당 출력 노드의 출력값 제곱한 것을 모든 출력노드에 대해 지수상수 제곱을 더해 나눈 것이다. 따라서 결과는 0과 1사이의 값이며 모든 출력을 더하면 1이다.

#### 출력

```java

private double[] forwardPass(int oneHotInput) {
        double[] result = new double[size];
        for (int i =0; i<DIMENSION; i++){
            for (int j = 0; j<size; j++){
                result[j] += inputHiddenWeight[i][oneHotInput]*hiddenOutputWeight[i][j];
            }
        }
        return result;
    }

```

출력노드의 활성화함수를 거치기 전 (출력노드의 입력)이다. 히든레이어의 활성화함수는 선형함수이므로 생략가능하며, 원-핫 인코딩이므로 입력 노드 하나를 제외하고는 0이다. 즉 히든 노드의 출력은 1인 입력노드 간의 연결강도이다. 때문에 임의의 출력노드의 입력은, (모든 히든노드 간의 연결강도)*(그 히든노드와 입력 노드간의 연결강도)를 모두 더한 것이다.

#### 학습

```java

private void learn(double[] result, int oneHotInput, int oneHotOutput) {
        double[] delta = new double[size];
        for (int i =0; i<size; i++){
            if (i == oneHotOutput){
                delta[i] = result[i]-1;
            }else{
                delta[i] = result[i];
            }
        }
        for (int i =0; i<DIMENSION; i++){
            double hiddenDelta = 0;
            for (int j =0; j<size; j++){
                hiddenOutputWeight[i][j]-=learnRate*inputHiddenWeight[i][oneHotInput]*delta[j];
                hiddenDelta += hiddenOutputWeight[i][j]*delta[j];
            }
            inputHiddenWeight[i][oneHotInput] -= learnRate*hiddenDelta;
        }
    }

```

학습 방칙으로는 오류 역전파를 사용하므로 cross etropy와 softmax를 편미분하면 (출력값)-(타겟값)이다. 이때 타겟값은 현재 타겟인 출력노드를 제외하고는 0이므로 출력노드일때만 1을 빼준다. 연결강도의 종류를 다음과 같이 분류하여 학습할 수 있다.
 - [히든-출력 연결강도] : -(학습률)(히든노드의 출력)*(델타)이고 (히든노드의 출력) = (1인 입력노드간의 연결강도)이므로 `-learnRate*inputHiddenWeight[i][oneHotInput]*delta[j]`
 - [입력-히든 연결강도] : 일반적인 델타 법칙으로 인해 ~~선형함수이므로 활성화함수 미분은 생략~~ (히드노드의 델타)=(출력노드의 델타)*(그 출력노드와 히든노드의 연결강도)의 합이다. 입력노드의 출력은 1로 고정이므로 다음과 같다. `inputHiddenWeight[i][oneHotInput] -= learnRate*hiddenDelta`
