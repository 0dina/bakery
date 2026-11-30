# Bakery Program

C로 작성한 빵집 콘솔 프로그램과 Xcode 프로젝트입니다. 빵 목록, 구매, 검색, 항목 추가 기능을 학습한 코드입니다.

## 구성

| 위치 | 내용 |
| --- | --- |
| [bakery_porgram.xcodeproj/](bakery_porgram.xcodeproj/) | Xcode 프로젝트 |
| [main.c](bakery_porgram/main.c) | 메뉴 루프와 스레드 시작 |
| [bread.c](bakery_porgram/bread.c), [bread.h](bakery_porgram/bread.h) | 빵 데이터와 처리 함수 |
| [ui.c](bakery_porgram/ui.c), [ui.h](bakery_porgram/ui.h) | 콘솔 UI |
| [getch.c](bakery_porgram/getch.c), [getch.h](bakery_porgram/getch.h) | 키 입력 처리 |

## 실행

macOS의 Xcode에서 `bakery_porgram.xcodeproj`를 열어 콘솔 타깃을 빌드하고 실행합니다. 기존 폴더명 `bakery_porgram`은 프로젝트 참조와 일치하도록 유지합니다.

코드는 POSIX 스레드와 터미널 동작을 사용합니다. Windows에서 그대로 실행되는 구성은 제공하지 않습니다. 정산 메뉴는 소스에 미구현 항목으로 남아 있습니다.
