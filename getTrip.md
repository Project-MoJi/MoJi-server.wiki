# 여정 가져오기

## 지원서 작성

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| GET| /:trip_idx| 여정 세부사항 가져오기 |

### 요청 헤더

```
Content-Type: application/json
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "success"
}
```

#### 생성 실패

```json
{
    "message": "database failure"
}
```

#### token 없을 때

```json
{
    "message": "access denied"
}
```


