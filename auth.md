# 회원가입 및 로그인

## 회원가입

| 메소드 | 경로      | 설명     |
| ------ | --------- | -------- |
| POST   | /signupㅎ | 회원가입 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "email" : "이메일",
    "nickname" : "닉네임",
    "pw" : "비밀번호"
}
```

### 요청 바디 예시

```json
{
    "email" : "moji@moji.com",
    "nickname" : "모지",
    "pw" : "mojimoji"
}
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "Successfully Sign Up"
}
```

#### 생성 실패

```json
{
    "message": "Internal Server Error"
}
```



## 로그인

| 메소드 | 경로    | 설명   |
| ------ | ------- | ------ |
| GET    | /signin | 로그인 |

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
    "message": "Login Success"
}
```

#### 생성 실패

```json
{
    "message": "Internal Server Error"
}
```

#### 로그인 실패

```json
{
    "message": "Login Failed"
}
```

