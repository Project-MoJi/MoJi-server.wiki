# 회원가입

| 메소드 | 경로      | 설명     |
| ------ | --------- | -------- |
| POST   | /signup | 회원가입 |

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

#### 이미 이메일이 존재할 때 

```json
{
    "message": "Already Exists email"
}
```

#### 이미 닉네임이 존재할 때 

```json
{
    "message": "Already Exists nickname"
}
```

#### 생성 실패

```json
{
    "message": "Internal Server Error"
}
```
