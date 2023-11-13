## Controller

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
    }
```
 컨트롤러에서 받고 있는 정보는 다음과 같다. MainCategory 는 `ORIGINAL`, `SEASON`, `REGION`, `THEME`, `COMPANION`이 있으며 이 카테고리 마다 subCategory가 있다.
 또한 OrderMethod 는 `RECOMMEND_ORDER`, `RECENT_ORDER`이 있다. 즉, MainCategory별 올 수 있는 subCategory마다 동적으로 조회하고 orderMethod 별로 동적으로 정렬해야 한다. 모든 정렬은 내림차순으로 했다.

```java

 private Page<Post> findAllBySubCategory(Pageable pageable, BooleanBuilder booleanBuilder, List<OrderSpecifier<?>> orderSpecifiers, List<Long> blockedUserIdList) {
        List<Post> findPostList = queryFactory
                .selectFrom(post)
                .innerJoin(post.user, user).fetchJoin()
                .where(booleanBuilder.and(user.id.notIn(blockedUserIdList)))
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .orderBy(orderSpecifiers.toArray(new OrderSpecifier<?>[0]))
                .fetch();

        JPAQuery<Long> countQuery = queryFactory
                .select(post.count())
                .from(post)
                .where(booleanBuilder);

        return PageableExecutionUtils.getPage(findPostList, pageable, countQuery::fetchOne);

    }

```

 실제 쿼리를 날리는 부분은 다음과 같다. 상술한 조건문에 차단한 유저가 


## RequestPostListDto
<details>
   <summary>소스코드</summary>

```java
@Data
@Slf4j
public class RequestPostListDto {
    private final Pageable pageable;
    private final OrderMethod orderMethod;
    private final MainCategory mainCategory;
    private Enum<?> subCategory;
    private final Long userId;

    @Builder
    public RequestPostListDto(int page, int perPage, OrderMethod orderMethod, MainCategory mainCategory, String subCategory, Long userId) throws IllegalAccessException {
        isNullCategory(orderMethod, mainCategory);
        log.info("request mainCategory={} subCategory={}", mainCategory, subCategory);
        this.pageable = PageRequest.of(page, perPage);
        this.orderMethod = orderMethod;
        this.mainCategory = mainCategory;
        this.userId = userId;
        getSubCategory(mainCategory, subCategory);
    }
    private static void isNullCategory(OrderMethod orderMethod, MainCategory mainCategory) throws IllegalAccessException {
        Optional.ofNullable(orderMethod)
                .orElseThrow(()->new IllegalAccessException("orderMethod cannot be null"));
        Optional.ofNullable(mainCategory)
                .orElseThrow(()->new IllegalAccessException("mainCategory cannot be null"));
    }
    private void getSubCategory(MainCategory mainCategory, String subCategory) {
        switch(mainCategory){
            case ORIGINAL -> this.subCategory = null;
            case SEASON -> getSeasonSubcategory(subCategory);
            case THEME -> getThemeSubcategory(subCategory);
            case REGION -> getRegionSubcategory(subCategory);
            case COMPANION -> getCompanionSubCategory(subCategory);
            default -> throw new RuntimeException("잘못된 요청 > MainCategory");
        }
    }
    private void getCompanionSubCategory(String subCategory){
        for(Companions c : Companions.values()){
            if(c.toString().equals(subCategory)){
                this.subCategory = c;
            }
        }
        isNullSubCategory();
    }
    private void getRegionSubcategory(String subCategory){
        for(Regions r : Regions.values()){
            if(r.toString().equals(subCategory)){
                this.subCategory = r;
            }
        }
        isNullSubCategory();
    }
    private void getThemeSubcategory(String subCategory){
        for(Themes t : Themes.values()){
            if(t.toString().equals(subCategory)){
                this.subCategory = t;
            }
        }
        isNullSubCategory();
    }
    private void getSeasonSubcategory(String subCategory) {
        for(Seasons s : Seasons.values()){
            if(s.toString().equals(subCategory)){
                this.subCategory = s;
            }
        }
        isNullSubCategory();
    }
    private void isNullSubCategory() {
        Optional.ofNullable(this.subCategory)
                .orElseThrow(() -> new IllegalArgumentException("Invalid subcategory selection"));
    }
}
```
</details>

 해당 dto에서 MainCategory 에 올 수 있는 subCategory를 검사하고 Enum<?> 타입에 저장한다. 서비스 레이어에서 처리하기 전 사전 작업을 진행했다.

## Service

```java
@Override
    public List<PostWithThumbnailDto> findAllPostWithPostRequestDto(RequestPostListDto requestPostListDto){
        User user = userRepository.findByUserIdWithUserBlockAndPostLike(requestPostListDto.getUserId());
        List<Long> blockedUserIdList = user.getUserBlockList().stream().map(UserBlock::getBlockedUserId).toList();
        List<Long> likedPostListByUser = user.getPostLikeList().stream().map(PostLike::getPostLikedId).toList();
        Page<Post> postList = findAllPostsBySubCategoryOrderByOrderMethod(requestPostListDto, blockedUserIdList);
        return postConvertDto.getPostWithThumbnailDtoList(postList, likedPostListByUser);
    }
```

 먼저 user 정보로부터 차단한 유저들과 좋아요한 Post 들을 찾는다. 이때 둘 다 컬렉션 조인을 실행하는데, `MultipleBagFetchException` 오류가 발생하므로 두 양방향 매핑을 Set 자료형을 사용해 해결했다.(다른 문제 발생 시 batch로 변경) 이때 `blockedUserIdList` 는 조회에 사용하며 `likedPostListByUser`는 DTO로 매핑할 때 사용한다.

 <details>
   <summary>query dsl 호출 부분</summary>

```java
private Page<Post> findAllPostsBySubCategoryOrderByOrderMethod(RequestPostListDto requestPostListDto, List<Long> blockedUserIdList) {
        return qPostListRepository.findAllBySubCategoryOrderByOrderMethod(
                requestPostListDto.getPageable(),
                requestPostListDto.getOrderMethod(),
                requestPostListDto.getSubCategory(),
                blockedUserIdList
        );
    }
```

</details>

## Querydsl

```java

@Override
    public Page<Post> findAllBySubCategoryOrderByOrderMethod(Pageable pageable, OrderMethod orderMethod, Enum<?> subCategory, List<Long> blockedUserIdList) {
        BooleanBuilder booleanBuilder = new BooleanBuilder();
        if(subCategory != null) {
            booleanBuilder.and(post.postCategoryList.any().subCategory.eq(subCategory.toString()));
        }
        List<OrderSpecifier<?>> orderSpecifiers = getOrderSpecifiersFromPost(orderMethod);
        return findAllBySubCategory(pageable, booleanBuilder, orderSpecifiers, blockedUserIdList);
    }

```
subCategory는 MainCategory가 `ORIGINAL`일 경우, null이 나올 수 있기 때문에 null이 아닐 경우 post와 `oneToMany`관계인 postCategory가 subCategory를 가지는 조건문 을 설정했다.

```java

private static List<OrderSpecifier<?>> getOrderSpecifiersFromPost(OrderMethod orderMethod) {
        List<OrderSpecifier<?>> orderSpecifiers = new ArrayList<>();

        if (orderMethod.equals(OrderMethod.RECENT_ORDER)){
            orderSpecifiers.add(new OrderSpecifier<>(Order.DESC, post.createAt));
        }else if(orderMethod.equals(OrderMethod.RECOMMEND_ORDER)){
            orderSpecifiers.add(new OrderSpecifier<>(Order.DESC, post.likeNum));
            orderSpecifiers.add(new OrderSpecifier<>(Order.DESC, post.createAt));
        }
        return orderSpecifiers;
    }

```
동적 정렬을 위해 `OrderSpecifier`을 사용하였다. `RECENT_ORDER`일 경우 `createAt`통해서만 정렬하지만 `RECOMMEND_ORDER`가 왔을 경우 `likeNum`으로 정렬하고 다시 `createAt`으로 정렬한다. 

<details>
 <summary>전체 코드</summary>

```java
@Repository
@Getter
@Slf4j
public class QPostListRepositoryImpl implements QPostListRepository {
    @PersistenceContext
    private final EntityManager em;
    private final JPAQueryFactory queryFactory;

    @Autowired
    public QPostListRepositoryImpl(EntityManager em){
        this.em = em;
        queryFactory = new JPAQueryFactory(em);
    }
    @Override
    public Page<Post> findAllBySubCategoryOrderByOrderMethod(Pageable pageable, OrderMethod orderMethod, Enum<?> subCategory, List<Long> blockedUserIdList) {
        BooleanBuilder booleanBuilder = new BooleanBuilder();
        if(subCategory != null) {
            booleanBuilder.and(post.postCategoryList.any().subCategory.eq(subCategory.toString()));
        }
        List<OrderSpecifier<?>> orderSpecifiers = getOrderSpecifiersFromPost(orderMethod);
        return findAllBySubCategory(pageable, booleanBuilder, orderSpecifiers, blockedUserIdList);
    }
    private static List<OrderSpecifier<?>> getOrderSpecifiersFromPost(OrderMethod orderMethod) {
        List<OrderSpecifier<?>> orderSpecifiers = new ArrayList<>();

        if (orderMethod.equals(OrderMethod.RECENT_ORDER)){
            orderSpecifiers.add(new OrderSpecifier<>(Order.DESC, post.createAt));
        }else if(orderMethod.equals(OrderMethod.RECOMMEND_ORDER)){
            orderSpecifiers.add(new OrderSpecifier<>(Order.DESC, post.likeNum));
            orderSpecifiers.add(new OrderSpecifier<>(Order.DESC, post.createAt));
        }
        return orderSpecifiers;
    }
    private Page<Post> findAllBySubCategory(Pageable pageable, BooleanBuilder booleanBuilder, List<OrderSpecifier<?>> orderSpecifiers, List<Long> blockedUserIdList) {
        List<Post> findPostList = queryFactory
                .selectFrom(post)
                .innerJoin(post.user, user).fetchJoin()
                .where(booleanBuilder.and(user.id.notIn(blockedUserIdList)))
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .orderBy(orderSpecifiers.toArray(new OrderSpecifier<?>[0]))
                .fetch();

        JPAQuery<Long> countQuery = queryFactory
                .select(post.count())
                .from(post)
                .where(booleanBuilder);

        return PageableExecutionUtils.getPage(findPostList, pageable, countQuery::fetchOne);

    }
}
```

</details>

