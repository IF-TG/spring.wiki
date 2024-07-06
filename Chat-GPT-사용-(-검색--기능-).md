### GPT 특성

매우 느리다.(약 3초가량) API에서는 질문에 role을 정할 수 있다. role은 system, user, assistant로 나뉜다. system은 gpt의 역할을 부여해주거나 대화의 방향을 지정할 수 있다. user 는 실제 사용자가 입력한 값이다. assistant는 부가적인 정보를 gpt에게 알리는 것으로 보인다. 또한 함수를 두어 그 틀에 맞게 답변을 해주는 것이 가능하다. 이 함수는 `function_call`을 통해 호출하며 json 형식으로 요청했다. 요청 방식은 자연어로 실제 함수가 아닌 명령에 가깝다. 우선 system으로 사용된 명령은 다음과 같다.

 system : You are a travel destination search engine assistant. Respond with 10 keywords related to the user's input. Also sort by importance. Please provide the keywords in Korean. It would be better if each keyword includes a location.

"여행 가이드"라고 역할을 부여할때보다 "여행 관광지 검색 엔진"이라고 지정했을 때 더 원하는 결과가 나온다. json 형식 요청에 대한 안전성은 현재까지 오류를 발생한 적은 없다. (약 100회 이상 시도)

<details>
 <summary>전체 코드</summary>

```java

@Service
@RequiredArgsConstructor
@Slf4j
public class ChatGPTImpl implements ChatGPT{
    @Value("${api.chat_gpt.url.base_url}")
    private String chatGPTBaseUrl;
    @Value("${api.chat_gpt.url.chat_completions}")
    private String chatCompletionUrl;
    @Value("${api.chat_gpt.secure_key}")
    private String secureKey;

    @Value("${api.chat_gpt.destination.command}")
    private String command;

    @Value("${api.chat_gpt.destination.function}")
    private String function;

    private final RestTemplate restTemplate;

    @Override
    @Async
    public CompletableFuture<List<String>> findRelatedKeywords(String search){
        log.info("search keyword = {}", search);
        String uri = chatGPTBaseUrl + chatCompletionUrl;
        HttpHeaders httpHeaders = getHttpHeaders();
        ChatGPTRequestDto gpt = getHttpBody(search);
        HttpEntity<?> httpEntity = new HttpEntity<>(gpt, httpHeaders);
        return CompletableFuture.completedFuture(getKeywords(uri,httpEntity));
    }


    private ChatGPTRequestDto getHttpBody(String search) {
        List<GPTMessage> messages = getGptMessages(search, command);
        GPTCommendDto gptCommendDto = getGptCommendDto();
        List<GptFunction> gptFunctions = getGptFunctions(gptCommendDto);
        return ChatGPTRequestDto.builder()
                .messages(messages)
                .functions(gptFunctions)
                .function_call("desired_search_keywords")
                .build();
    }

    private List<String> getKeywords(String uri, HttpEntity<?> httpEntity) {
        ResponseGPTDto resultDto = restTemplate.postForObject(uri, httpEntity, ResponseGPTDto.class);

        List<String> keywords = new ArrayList<>();
        assert resultDto != null;
        resultDto.getChoices().forEach(
                choice->
                {
                    try {
                        keywords.addAll(new ObjectMapper().readValue(choice.getMessage().getFunction_call().getArguments(), ResponseArgument.class).getKeywords());
                    } catch (JsonProcessingException e) {
                        throw new RuntimeException(e);
                    }
                }
        );
        return keywords;
    }

    private List<GptFunction> getGptFunctions(GPTCommendDto gptCommendDto) {
        List<GptFunction> gptFunctions = new ArrayList<>();
        gptFunctions.add(new GptFunction("desired_search_keywords", function, new GPTParameter("object", gptCommendDto)));
        return gptFunctions;
    }

    private static GPTCommendDto getGptCommendDto() {
        GptItem gptItem = new GptItem("string");
        GptKeyword gptKeyword = new GptKeyword("array", gptItem);
        return new GPTCommendDto(gptKeyword);
    }

    private static List<GPTMessage> getGptMessages(String search, String systemMessage) {
        List<GPTMessage> messages = new ArrayList<>();
        messages.add(new GPTMessage("system", systemMessage));
        messages.add(new GPTMessage("user", search));
        return messages;
    }

    private HttpHeaders getHttpHeaders() {
        HttpHeaders httpHeaders = new HttpHeaders();
        httpHeaders.setContentType(MediaType.APPLICATION_JSON);
        httpHeaders.add("Authorization", "Bearer " + secureKey);
        return httpHeaders;
    }
}

```

</details>

### 구현

```java

 @Override
    @Async
    public CompletableFuture<List<String>> findRelatedKeywords(String search){
        String uri = chatGPTBaseUrl + chatCompletionUrl;
        HttpHeaders httpHeaders = getHttpHeaders();
        ChatGPTRequestDto gpt = getHttpBody(search);
        HttpEntity<?> httpEntity = new HttpEntity<>(gpt, httpHeaders);
        return CompletableFuture.completedFuture(getKeywords(uri,httpEntity));
    }

```

gpt의 느린 속도를 극복하고자 @Async를 사용하여 비동기적으로 처리했다. 리턴 값이 필요하므로 CompletableFutre에 감쌌다. 해당 감싼 [부분](https://github.com/IF-TG/spring/wiki/GET-:-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5-(with-Elasticsearch,-Chat-GPT,-Word2Vec,-Text-Rank)#service) 은 해당 부분에서 다음과 같이 사용된다. 

```java

    private List<String> getKeywords(String uri, HttpEntity<?> httpEntity) {
        ResponseGPTDto resultDto = restTemplate.postForObject(uri, httpEntity, ResponseGPTDto.class);

        List<String> keywords = new ArrayList<>();
        assert resultDto != null;
        resultDto.getChoices().forEach(
                choice->
                {
                    try {
                        keywords.addAll(new ObjectMapper().readValue(choice.getMessage().getFunction_call().getArguments(), ResponseArgument.class).getKeywords());
                    } catch (JsonProcessingException e) {
                        throw new RuntimeException(e);
                    }
                }
        );
        return keywords;
    }

```
gpt는 post 형식으로 body 에 내용을 넣어 요청한다. `getHttpHeader`에는 기본적인 헤더 정보와 Secret key를 작성한다. Secret key는 application.yml에 작성하였다. `getHttpBody`는 gpt에게 보낼 명령과 gpt api 형식에 맞게 작성하였다. 이후 RestTemplate를 사용해 응답을 받아오면 해당 키워드들을 `List<String> keywords`에 담아 반환한다.