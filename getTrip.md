# 여정 세부정보 가져오기
## 전체 가져오기(홈피드)

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| GET   | /| 모든 게시물 가져오기 |

### 요청 헤더

```
Content-Type: application/json
```
### 요청 쿼리

```
email=:email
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
            "like_cnt": [
                "전체 게시물 좋아요 갯수",
                "첫번째 게시물 좋아요 갯수",
                "두번째 게시물 좋아요 갯수",
            ],
            "my_like_cnt": [
                "전체 게시물 내 좋아요 갯수",
                "첫번째 게시물 내 좋아요 갯수",
                "두번째 게시물 내 좋아요 갯수",
            ],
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

#### 생성 성공

```json
{
    "message": "Successfully get trips"
}
```

#### 생성 실패

```json
{
    "message": "Fail to get trips"
}
```

#### 이메일이 존재하지 않을 때 
```json
{
    "message": "Not Exists User"
}
```


## trip_idx로 검색하기

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| GET   | /detail/:trip_idx| 여정 세부정보 가져오기 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 쿼리
```
email=:email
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
            "like_cnt": [
                "전체 게시물 좋아요 갯수",
                "첫번째 게시물 좋아요 갯수",
                "두번째 게시물 좋아요 갯수",
            ],
            "my_like_cnt": [
                "전체 게시물 내 좋아요 갯수",
                "첫번째 게시물 내 좋아요 갯수",
                "두번째 게시물 내 좋아요 갯수",
            ],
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

#### 이메일이 존재하지 않을 때 
```json
{
    "message": "Not Exists User"
}
```



## 지도에서 핀을 클릭했을 때 하나의 게시물만 보여주기

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| GET   | /best| 특정 위치에 해당하는 가장 인기있는 게시물 불러오기|

### 요청 헤더

```
Content-Type: application/json
```

### 요청 쿼리

```
lat=:lat&long=:long&email=:email
```

### 응답 바디
```json
{
    "message": "Successfully Get Trip",
    "result": [
        {
            "total_trip_cnt" : "총 게시물 개수",
            "_id": "프로젝트 고유 IDX (문자열)",
            "place": "장소 이름",
            "lat": "위도",
            "long": "경도",
            "img_url": "대표이미지"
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

#### 좋아요 가져오기 실패 (좋아요 순으로 정렬하여 가장 좋아요 수가 많은 것을 기준으로 함)

```json
{
    "message": "Fail to get likes"
}
```

#### 이메일이 존재하지 않을 때 
```json
{
    "message": "Not Exists User"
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
lat=:lat&long=:long&email=:email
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
            "like_cnt": [
                "전체 게시물 좋아요 갯수",
                "첫번째 게시물 좋아요 갯수",
                "두번째 게시물 좋아요 갯수",
            ],
            "my_like_cnt": [
                "전체 게시물 내 좋아요 갯수",
                "첫번째 게시물 내 좋아요 갯수",
                "두번째 게시물 내 좋아요 갯수",
            ],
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

#### 이메일이 존재하지 않을 때 
```json
{
    "message": "Not Exists User"
}
```




