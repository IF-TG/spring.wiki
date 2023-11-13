## 컨트롤러

```java
    @GetMapping()
    public Result<List<PostWithThumbnailDto>> getPostListWithCategory(
            @RequestParam int page,
            @RequestParam int perPage,
            @RequestParam OrderMethod orderMethod,
            @RequestParam MainCategory mainCategory,
            @RequestParam String subCategory,
            @RequestParam Long userId) throws IllegalAccessException {
        return new Result<>(postService.findAllPostWithPostRequestDto(new RequestPostListDto(page, perPage, orderMethod, mainCategory, subCategory, userId)));
    }`

##RequestPostListDto
<detail>
```java

</detail>
