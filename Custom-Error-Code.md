## 사용 이유
Custom Error Code를 사용해 발생한 예외에 대하여 구체적인 메시지 전달을 위해 사용

## Error Code 

### 도메인
number | domain
-- | --
00 | Auth
01 | Member
02 | Solve
03 | Room
04 | Problem
05 | RoomMember
06 | AWS S3
07 | Compile

### 에러 종류
number | situation
-- | --
0 | 도메인 또는 dto 객체를 생성할 때 잘못된 경우 즉, MethodArgumentValidException 또는 ConstraintViolationException이 발생한 경우
1 | 도메인 로직 상의 오류인 경우
2 | 인증, 인가가 안된 경우
3 | 존재하지 않는 리소스에 접근한 경우
4 | 외부 API 연동 중 에러가 발생한 경우

### 에러 코드 예시
E00201


