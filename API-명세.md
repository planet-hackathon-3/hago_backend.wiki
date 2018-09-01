## GET

- `/cats/`: 저장된 `CatImage` 인스턴스 중 랜덤으로 30개를 반환한다.
  - `limit` 파라미터: 반환할 `CatImage` 인스턴스의 개수
  - EX) 
```
[
    {
        "id": 355,
        "id_for_api": "6oj",
        "url": "https://25.media.tumblr.com/tumblr_lw19gvbfFS1qhmn4do2_500.jpg",
        "like_count": 0
    },
    {
        "id": 381,
        "id_for_api": "pa",
        "url": "https://28.media.tumblr.com/tumblr_m307wtuPEJ1qzex9io1_400.png",
        "like_count": 0
    },
    ...
]
```
- `/cats/<image_id>/`: 지정된 `image_id`를 `id` 값으로 가지는 `CatImage` 인스턴스의 정보를 반환한다.
  - EX) 
```
{
    "id": 355,
    "id_for_api": "6oj",
    "url": "https://25.media.tumblr.com/tumblr_lw19gvbfFS1qhmn4do2_500.jpg",
    "like_count": 0
}
```

- `/cats/tip/random/`: 저장된 Tip 중 하나를 랜덤으로 가져온다.
  - 사용되는 SQL 구문: `SELECT "cats_tip"."id", "cats_tip"."created", "cats_tip"."modified", "cats_tip"."content" FROM "cats_tip" ORDER BY RANDOM() ASC  LIMIT 1'`
  - EX)
```
{
    "id": 2,
    "content": "더미 2번 팁"
}
```

## POST

- `/cats/<image_id>/like/`: 지정된 `image_id`를 `id` 값으로 가지는 `CatImage` 인스턴스의 `like_count` 값을 1 증가시킨다.
  - EX)
```
{
    "success": true
}
```
혹시나 실패할 경우
```
{
    "success": false
}
```