# Osori-FE

오!소리(OSORI)의 보행자 앱입니다. 저소음 차량 접근을 알리는 촉각 경고 시스템의 앱으로, Flutter로 만들었고 iOS와 Android에서 쓸 수 있습니다.

## 개요

보행자 디바이스의 블루투스 감지 결과를 진동과 알림으로 알리고, 위치를 붙여 백엔드로 보냅니다. 주변 사고다발지역과 AI 채팅도 보여 줍니다. 디바이스 펌웨어는 `device/osori_badge/`에 있습니다.

## 실행

```sh
flutter pub get
flutter run                                                  # 배포 서버(https://43-200-19-220.sslip.io)에 연결
flutter run --dart-define=AI_URL=http://localhost:8787       # 로컬 서버 (실기기는 http://<PC IP>:8787)
```

서버 주소 하나로 백엔드와 AI 서비스를 함께 씁니다. 그 주소의 Caddy가 `/api/v1`을 [Osori-BE](https://github.com/BMW-Osori/Osori-BE)로, `/api/chat`·`/api/bursts`를 AI 서비스([Osori-Presentation](https://github.com/BMW-Osori/Osori-Presentation))로 넘깁니다.

## 테스트

```sh
flutter test --dart-define=AI_URL=http://127.0.0.1:18788 test/report_test.dart   # API 호출
flutter test --dart-define=AI_URL=http://127.0.0.1:18787 test/stream_test.dart   # 채팅 스트리밍
flutter test test/ui_test.dart                                                   # 화면 넘침
flutter test test/ble_test.dart                                                  # BLE 조각 → 한 줄 JSON
```

## 출처

글꼴 Pretendard(SIL OFL), 지도 © OpenStreetMap contributors. 채팅 모델 표기는 `NOTICE`를 봅니다.

## 함께 쓰는 저장소

| 저장소 | 역할 |
| --- | --- |
| [Osori-Hardware](https://github.com/BMW-Osori/Osori-Hardware) | 디바이스 시연 영상, 사진, 3D 프린트 파일 |
| [Osori-FE](https://github.com/BMW-Osori/Osori-FE) | 앱 (Flutter), 디바이스 펌웨어 |
| [Osori-BE](https://github.com/BMW-Osori/Osori-BE) | 백엔드 (Spring Boot, PostgreSQL) |
| [Osori-Presentation](https://github.com/BMW-Osori/Osori-Presentation) | 시연 사이트와 AI 서비스 |
| [Osori-QWEN](https://github.com/BMW-Osori/Osori-QWEN) | 채팅 모델 튜닝 (Qwen2.5-3B) |

오!소리 프로젝트 소개와 진행 과정은 [BMW-Osori 조직 페이지](https://github.com/BMW-Osori)에 있습니다.
