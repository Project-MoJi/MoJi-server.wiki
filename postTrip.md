# 여정 기록

| 메소드 | 경로    | 설명   |
| ------ | ------- | ------ |
| POST    | /| 여정 기록|

### 요청 헤더

```
Content-Type: multipart/form-data
```

### 요청 바디
* **주의사항 : 여정 총 갯수와 places, dates, details, lats, longs, img_cnts, hash_tag_cnts 의 배열 길이가 같아야 한다.**
*  **img_cnts : 각 게시물(#) 당 이미지 개수. #1 이미지 개수: 2개/ #2 이미지 개수: 3개 이면 [2,3]**
*  **hash_tag_cnts : 각 게시물 당 해시태그 개수. 위와 동일** 

```json
{
        "email"                : "유저 이메일 주소",
        "total_cnt"            : "여정 총 갯수",
        "representative_place" : "대표 장소",
        "places"               : "장소(배열)",
        "dates"                : "날짜(배열)",
        "details"              : "내용(배열)",
        "lats"                 : "위도(배열)",
        "longs"                : "경도(배열)",
        "hash_tags"            : "해시태그(배열)",
        "img_cnts"             : "이미지개수(배열)", 
        "hash_tag_cnts"        : "해시태그개수(배열)",
        "img"                  : "이미지파일(배열)",
        "share_users"          : "권한 공유(배열)"
}
```


### 요청 바디 예시
```json
{
        "email"                : "jihyun2@moji.com",
        "total_cnt"            : "2",
        "representative_place" : "경복궁",
        "places"               : ["강원도 춘천시 후평동", "서울시 구로구 구로동"],
        "dates"                : ["2017-01-01", "2018-02-02"],
        "details"              : ["오랜만에 춘천 나들이~", "집에 다시 돌아가는 길.."],
        "lats"                 : [0, 0],
        "longs"                : [0, 0],
        "hash_tags"            : ["춘천", "나들이", "그립다", "그리운집", "대추"],
        "img_cnts"             : [2, 2], 
        "hash_tag_cnts"        : [3, 2],
        "img"                  : ["img1", "img2", "img3", "img4"],
        "share_users"          : ["nuli95@naver.com"]
}
```
* **위의 예시를 따르면 해시태그는 다음과 같이 분류된다. #1{춘천, 나들이, 그립다} #2{그리운집, 대추}**

### 응답 바디

#### 생성 성공

```json
{
    "message": "Successfully Upload trip"
}
```

#### 유저가 없는 경우

```json
{
    "message": "Not Exist User"
}
```

#### 권한 공유 유저가 없는 경우

```json
{
    "message": "Not Exist User (Share)"
}
```

#### 잘못된 요청값이 들어간 경우

```json
{
    "message": "Database Failure"
}
```

#### 요청 바디의 주의사항에 맞지 않는 경우

```json
{
    "message": "Not Matched Total Counts"
}
```