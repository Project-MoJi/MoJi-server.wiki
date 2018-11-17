# 여정 세부정보 가져오기
## trip_idx로 검색하기

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| GET   | /detail/:trip_idx| 여정 세부정보 가져오기 |

### 요청 헤더

```
Content-Type: application/json
```

### 응답 바디
```json
{
    "message": "Successfully Get Trip",
    "result": [
        {
            "_id": "프로젝트 고유 IDX (문자열)",
            "user_idx": "유저 고유 IDX (숫자)",
            "nickname": "유저 닉네임",
            "total_cnt": "총 여정 개수",
            "like_cnt": "좋아요 개수",
            "my_like_cnt": "내 좋아요 개수",
            "representative_place": "대표 장소",
            "write_time": "게시글 쓴 날짜",
            "places": [
                "첫번째 여정의 장소",
                "두번째 여정의 장소",
            ],
            "dates": [
                "첫번째 여정의 날짜",
                "두번째 여정의 날짜",
            ],
            "details": [
                "첫번째 여정의 내용",
                "두번째 여정의 내용",
            ],
            "lats": ["첫번째 여정의 위도", "두번째 여정의 위도"],
            "longs": ["첫번째 여정의 경도", "두번째 여정의 경도"],
            "img_urls": [
                "첫번째 여정의 이미지",
                "두번째 여정의 이미지"
            ],
            "hash_tags": [
                "첫번째 여정의 해시태그",
                "두번째 여정의 해시태그"
            ],
            "img_cnts": [
                "첫번째 여정의 이미지 개수",
                "두번째 여정의 이미지 개수",
            ],
            "hash_tag_cnts": [
                "첫번째 여정의 해시태그 개수",
                "두번째 여정의 해시태그 개수",
            ],
            "share_users": [
                "권한공유 사용자 idx"
            ]
        }
    ]
}
```

#### 가져오기 성공

```json
{
    "message": "Successfully get trips"
}
```

#### 가져오기 실패

```json
{
    "message": "Fail to get trips"
}
```

#### 좋아요 가져오기 실패

```json
{
    "message": "Fail to get likes"
}
```



## 위도 경도로 검색하기

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| GET   | /location| 여정 세부정보 가져오기(위도, 경도) |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 쿼리

```
lat=:lat&long=:long
```

### 응답 바디
```json
{
    "message": "Successfully Get Trip",
    "result": [
        {
            "_id": "프로젝트 고유 IDX (문자열)",
            "user_idx": "유저 고유 IDX (숫자)",
            "nickname": "유저 닉네임",
            "total_cnt": "총 여정 개수",
            "like_cnt": "좋아요 개수",
            "my_like_cnt": "내 좋아요 개수",
            "representative_place": "대표 장소",
            "write_time": "게시글 쓴 날짜",
            "places": [
                "첫번째 여정의 장소",
                "두번째 여정의 장소",
            ],
            "dates": [
                "첫번째 여정의 날짜",
                "두번째 여정의 날짜",
            ],
            "details": [
                "첫번째 여정의 내용",
                "두번째 여정의 내용",
            ],
            "lats": ["첫번째 여정의 위도", "두번째 여정의 위도"],
            "longs": ["첫번째 여정의 경도", "두번째 여정의 경도"],
            "img_urls": [
                "첫번째 여정의 이미지",
                "두번째 여정의 이미지"
            ],
            "hash_tags": [
                "첫번째 여정의 해시태그",
                "두번째 여정의 해시태그"
            ],
            "img_cnts": [
                "첫번째 여정의 이미지 개수",
                "두번째 여정의 이미지 개수",
            ],
            "hash_tag_cnts": [
                "첫번째 여정의 해시태그 개수",
                "두번째 여정의 해시태그 개수",
            ],
            "share_users": [
                "권한공유 사용자 idx"
            ]
        }
    ]
}
```

#### 가져오기 성공

```json
{
    "message": "Successfully get trips"
}
```

#### 가져오기 실패

```json
{
    "message": "Fail to get trips"
}
```

#### 좋아요 가져오기 실패

```json
{
    "message": "Fail to get likes"
}
```





