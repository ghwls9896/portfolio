# 실시간 채팅 · Flutter / Node.js

Flutter 화면에서 Socket.IO로 메시지를 보내고, Node.js 서버가 방 단위로 저장하고 방송하는 채팅 프로토타입입니다. 현재 클라이언트는 `room1`에 접속하며 사용자 ID는 실행 시각으로 생성합니다.

## 실행

서버 폴더에서 실행합니다.

```bash
npm ci
node index.js
```

포트는 3000입니다. 클라이언트 폴더에서 플랫폼 파일을 준비한 후 실행합니다.

```bash
flutter create . --project-name client
flutter pub get
flutter run -d chrome
```

`lib/main.dart`와 `pubspec.yaml`을 포함하고 플랫폼 자동 생성 파일은 생략했습니다. 실제 휴대폰에서는 `localhost`가 서버 PC를 가리키지 않으므로 서버 주소를 별도로 설정해야 합니다.

## 메시지 흐름

| 이벤트 | 방향 | 현재 구현 |
|---|---|---|
| `join_room` | 클라이언트 → 서버 | `roomId`, `userId`로 방 입장 |
| `message_history` | 서버 → 클라이언트 | 서버가 최근 20개 메시지를 전송 |
| `message_send` | 클라이언트 → 서버 | `roomId`, `userId`, `text` 전달 |
| `message` | 서버 → 방 구성원 | `sender`, `text`, `ts` 방송 |

서버는 방별 `Map`에 메시지를 적재합니다. 클라이언트는 텍스트를 입력해 즉시 화면에 추가하고, 서버에서 수신한 메시지도 목록에 추가합니다.

## 확인한 한계

- 서버는 `message_history`를 보내지만 현재 Flutter 코드에는 해당 이벤트를 받아 화면에 표시하는 핸들러가 없습니다.
- 송신자도 방의 `message` 방송을 받습니다. 로컬 에코와 추가 동작이 겹쳐 보낸 메시지가 두 번 표시될 수 있습니다. 메시지 ID나 서버 응답으로 중복을 제거하는 처리가 필요합니다.
- 메시지는 서버 메모리에만 저장됩니다. 로그인 인증, 방 권한 확인, 영구 저장, 전송량 제한이 없고 개발용 CORS 설정을 사용합니다. 공개 서비스가 아닌 로컬 실습용입니다.

서버 [`index.js`](server/index.js)와 클라이언트 [`main.dart`](client/lib/main.dart)를 비교한 코드 검토입니다. 이번 문서 수정에서 두 기기 통신이나 Flutter 빌드를 다시 실행하지 않았습니다.
