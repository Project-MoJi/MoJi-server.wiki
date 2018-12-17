# 로그인

| 메소드 | 경로    | 설명   |
| ------ | ------- | ------ |
| POST    | /signin | 로그인 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "email" : "이메일",
    "pw" : "비밀번호",
    "fcm_token" : "fcm 토큰값"
}
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "Login Success",
    "nickname" : "닉네임",
    "token" : "토큰값"
}
```

#### 생성 실패

```json
{
    "message": "Internal Server Error",
    "nickname" : "",
    "token" : ""
}
```

#### 로그인 실패

```json
{
    "message": "Login Failed",
    "nickname" : "",
    "token" : ""
}
```

