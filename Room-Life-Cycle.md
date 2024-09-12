방 생성 및 참여부터 풀이 종료까지의 기능은 절차적인 순서를 따르는 Statefull한 방식으로 진행된다.  
기능 구현 이전에 프로세스 및 라이프사이클을 사전에 구상하고 문서화하여 모든 팀 구성원이 동일한 방향으로 개발을 진행할 수 있도록 하였다.  
결과적으로 다음과 같은 플로우를 작성하고 이를 통해 기능을 구현하였다.

<br>

## Flow Chart

![Room Life Cycle](https://github.com/user-attachments/assets/ddd0d135-85bf-41ca-a099-20b882c316ea)

<br>

## Flow Description

Rest API / WebSocket 두 가지 통신 방식 모두 사용하여 필요한 기능을 호출하여 방 생성 및 참여부터 풀이 종료까지의 기능을 구현한다.  
_Italics_ 로 표시된 부분은 데이터 변경 사항을 의미한다.

1. 방 생성(Rest API)
    - 방 생성 API(`/api/rooms`)를 통해 방 생성
    - 서버 측에서 방 생성 정보를 반환
    - _Room 테이블에 방 정보 생성 + Room Member 테이블에 방장 권한의 참가자 정보 생성_

2. 방 참여(SOCKET) ← 다른 참가자는 여기서부터 시작
    - 생성 시 반환 받은 정보 중에 `roomShortUuid` 를 통해 소켓 참여(`CONNECT` + `SUBSCRIBE`)
    - 방 입장(`/publication/enter`) 소켓 메시지 전송
    - 방 참여 중엔 메시지(`/publication/message`)를 통해 메시지 전송 가능
    - _Room Member 테이블에 참여 인원 추가_

3. 풀이 시작 전 퇴장(SOCKET)
    - 방 나가기 버튼을 누르거나 브라우저 종료 시 연결 끊김 요청 전송(`UNSUBSCRIBE` + `DISCONNECT`)
    - 방 퇴장(`/publication/quit`) 소켓 메시지 전송
    - 방장인 경우 방 참여 순으로 방장 변경
    - _방이 비어진 경우 Room 테이블에 방 정보 삭제_
    - _Room Member 테이블에 참여 인원 삭제_

4. 준비/준비 해제(SOCKET)
    - 준비(`/publication/ready`) 혹은 준비 해제(`/publication/unready`) 소켓 메시지를 통해 준비 상태 변경 가능
    - _Room Member 테이블에 준비 상태 변경_

5. 방장 변경(SOCKET)
    - 방장 변경(`/publication/change-host`) 소켓 메시지를 통해 방장 변경 가능
    - _Room Member 테이블에 방장 상태 변경_

6. 풀이 시작(SOCKET)
    - 방장 권한을 가진 사람이 서버 측에 풀이 시작(`/publication/start-coding`) 전송
        - `value` 값으로 time limit 계산해서 종료 시간을 제공 (FE에서 타이머 연동 가능)
    - 응답 받은 참가자들은 풀이 시작
    - _Solve History 테이블에 데이터가 최초 저장_

7. 풀이 중 실행(Rest API)
    - `/api/compile`
        - 입력 받은 값 단순 컴파일만 실행
    - `/api/solves/submission`
        - 기본 테스트 케이스 실행 및 결과 반환
        - _Solve History 테이블에 코드 업데이트_

8. 풀이 중 퇴장 및 참여(SOCKET)
    - 풀이 중 퇴장 시엔 재참여를 위해 참가자 정보 삭제하지 않음
    - 풀이 중 퇴장 한 참가자만(Room Member 테이블에 존재하는) 중도 참여 가능

9. 풀이 종료(Rest API + SOCKET)
    - (타이머 전 혹은 타이머 시간이 다 됐을 때)풀이를 마친 사용자는 코드 제출(`/api/solves/submission`) 호출
        - _Solve History 테이블에 최종 코드 및 풀이 상태 업데이트_
    - 코드 제출을 마친 사용자는 풀이 종료(`/publication/end-coding`) 소켓 메시지 전송
        - 이미 풀이를 마친 다른 사용자는 응답을 받으면 API(`/api/solves/result/{roomUuid}`)를 요청하여 풀이 내역 갱신

10. 풀이 정보 조회(API)
    - 풀이 종료 후 제출한 코드를 확인하기 위해 API(`/api/solves/result/{roomUuid}`) 요청
