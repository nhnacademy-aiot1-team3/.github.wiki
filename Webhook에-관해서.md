1. 특정 브렌치에 PR이나 PUSH가 발샐 했을 때 팀원에게 직접 말해야하는 번거로움을 해소하고 싶었다.
2. 이슈를 등록했을 때 자동으로 알림 기능이 있지 않을까 알아봄

찾다보니 Github WebHook을 사용하면 되었다.
우리가 자주 사용하는 Dooray Messenger에도 채팅방 url을 제공해준다.

## WebHook이란?

## 동작방식

## 사용방법

1. 알림 받고 싶은 두레이 단톡방에서 github 연동서비스의 연동 url복사
채팅방 -> 오른쪽 상단 [정보] -> [서비스 연동] -> 아무것도 없으면 서비스 추가 -> github 추가
                                                                      -> 연동 중인 서비스 목록 -> github 연동 url 복사

![Image](https://github.com/nhnacademy-aiot1-team3/trouble-issue/assets/55538952/133d40fc-f28d-4e47-a89a-a0991bbce32a)

2. Github WebHook 설정하기
적용하고 싶은 Repository -> settings -> Webhooks -> Add webhook

![Image](https://github.com/nhnacademy-aiot1-team3/trouble-issue/assets/55538952/c68eebc7-d337-4f5f-9601-cf065dfadccb)

3. 설정값 입력
Payload URL에 채팅방에서 복사한 연동URL 입력 -> content type : application/json -> Enable SSL verification  -> trigger 선택 -> Let me select individual events 이거 고르고 직접 선택할 수 있음 -> Add webhook

![Image](https://github.com/nhnacademy-aiot1-team3/trouble-issue/assets/55538952/7f661aea-289e-47b4-a307-7ffa1d2cedea)

너무 많은걸 설정하면 알림이 많이 오기 때문에 공유할 만한 것 들만 선택하면 좋을 듯 하다. 
