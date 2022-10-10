사용자가 매치에 참여 신청을 하거나, 신청했던 매치의 호스트로부터 수락/거절 등의 결과를 반환받을 때 실시간으로 알림이 오도록 하기 위해 적용하게 된 기술입니다. 처음에는 Websokcet을 통해서 실시간 알림을 구현하려고 했습니다. 하지만 DB에 저장되는 내용을 실시간으로 뿌려주기만 하면 되는데 굳이 양방향 통신을 해야 하나? 라는 생각에 검색을 해보게 되었고 SSE(Server-Sent-Events)를 알게 되었습니다. 

SSE 구현중 문제가 발생했습니다. 

## [문제 발생]

SQLTransientConnectionException: hikari-pool-1 – Connection is not available, request timed out after 30000ms.

에러가 발생하며 일정 시간이 지나면 SSE connection 뿐만 아니라 서버 전체가 문을 닫아버렸고, 위 에러로 검색해보니 블로그에서 Dead Lock에 대해 설명하고 있었습니다.

[우아한 형제들 기술 블로그]
https://techblog.woowahan.com/2664

## [문제 해결 과정]

위 블로그 글을 기반으로 저의 문제에 대입해 보았고, 처음에 생각했던 것은 SseEmitter가 closing 되지 않아 DB thread를 붙잡고 놓아주지 않아 발생하는 문제라고 생각했습니다.

하지만 Front에서 Emitter closing은 이미 되고 있었고 블로그 가이드를 따라 max-pool-size를 늘려봤음에도 문제는 해결되지 않았습니다.

![image](https://user-images.githubusercontent.com/86644517/194813420-acff20c7-2d48-42ed-a232-a13c7c145e0d.png)

다른 해결 방법을 찾고자 코드를 살펴보다 보니, 구독을 하기 위해 SSE를 처음 Connect 시킬 때, 로그아웃 하기 전까지 Connection이 유지되고 있는 것을 발견했습니다.

당시 코드입니다. 

![image](https://user-images.githubusercontent.com/86644517/194813968-6ec1676e-f13d-4f27-b3f4-f04aff487aa3.png)

보이는 바와 같이 subscribe 로직에 DB관련 코드들이 들어있었고, subscribe는 closing되지 않으니 여기서 DB를 호출해서 thread가 부족한건가? 라는 생각에 DB와 관련된 로직을 분리시킨 후 작동시켜보았습니다.

- DB event와 분리된 Connection 

![image](https://user-images.githubusercontent.com/86644517/194814696-78dc875b-3834-46cd-a1cc-e153b5c8b24f.png)

- 분리된 DB 로직

![image](https://user-images.githubusercontent.com/86644517/194814723-323cc75d-70ff-4ea7-af01-dfa9b11fc597.png)

정상적으로 동작 하는것을 확인할 수 있었습니다.
