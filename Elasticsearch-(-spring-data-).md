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

#### Service 
