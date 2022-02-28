# 회의록 2월 23일 (수요일)

## 회원가입할때 받을 값들 정의 (form data)
- email : 이메일 형식, 글자수 제한 ? (필수 항목) 1~ 50 글자
- password : 어떤 형태 ? 글자수 제한 ? (필수 항목) 8~16 글자 영어, 특수문자, 숫자
- nickname : 글자수 제한 ? (필수 항목) 1 ~ 50 글자
- profileImage : 프로필 이미지 1개 (없을경우에는 어떻게 할까?) 프로필 이미지 없으면 백엔드에서 default 이미지 설정

***

## 로그인,회원가입 단어
signup, signin 사용

***

## error 상황에서 응답 어떤식으로 줄지 ?
- 중복된 이메일로 회원가입 시도한 경우 응답
```
http status code : 409 (Conflict)

{
    "status": 409,
    "message": "Duplicated Email.",
    "fieldErrors": []
}
```

- 잘못된 요청값이 포함된 경우 응답
```
http status code : 400 (Bad Request)

{
    "status": 400,
    "message": "Binding Error.",
    "fieldErrors": [
        {
            "field": "email",
            "defaultMessage": "올바른 형식의 이메일 주소여야 합니다",
            "rejectedValue": "rudgus"
        },
        {
            "field": "password",
            "defaultMessage": "공백일 수 없습니다",
            "rejectedValue": ""
        },
        ... (생략) ...
    ]
}
```

fieldErrors.field : 잘못된 필드명
fieldErrors.defaultMessage : 에러메세지
fieldErrors.rejectedValue : 잘못 입력된 필드의 값