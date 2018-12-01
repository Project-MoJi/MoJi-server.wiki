# 좋아요

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| POST   | /| 좋아요 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 파라미터 

```
```

### 요청 바디

```json
{
    "email" : "이메일",
    "trip_idx": "게시물 고유 idx",
    "content_num" : "좋아요한 여정의 순서(전체 = 0, 첫번째 = 1, 두번째 = 2...)"
} 
```

### 응답 바디

#### 좋아요 성공

```json
{
    "message": "Successfully like"
}
```

#### 좋아요 실패

```json
{
    "message": "Fail to like trip"
}
```

#### 좋아요할 게시물을 찾는데 실패

```json
{
    "message": "Fail to find trip"
}
```

#### 게시물을 찾는데 실패

```json
{
    "message": "Fail to get trips"
}
```

#### 유저가 없을 때

```json
{
    "message": "Not Exists User"
}
```