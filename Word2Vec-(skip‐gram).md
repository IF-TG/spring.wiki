![Skip gram](https://github.com/IF-TG/spring/assets/47065431/29e91d49-aade-4b6d-a2d9-104a7d627151)


 Word2Vec은 크게 다음과 같이 나뉘다.
 1. CBOW는 주변 단어로 중심 단어를 예측한다.
 2. Skip gram은 중심 단어를 통해 주변 단어를 예측한다.

word2Vec는 위와 같은 과정을 통해 결과적으로 단어들을 의미상의 벡터로 표현할 수 있다.
이 프로젝트는 의미 부분에서는 skip gram이 더 효과가 좋다고 하여 skip gram을 이용하였다. [출처](https://arxiv.org/pdf/1301.3781.pdf%C3%AC%E2%80%94%20%C3%AC%E2%80%9E%C5%93)(p. 7)

