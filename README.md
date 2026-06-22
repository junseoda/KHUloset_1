# KHUloset_1

> Early Flutter mobile prototype using Dart and Kakao Flutter SDK.

## 프로젝트 성격

Flutter 기반 모바일 앱 프로토타입입니다. 현재 저장소는 완성형 서비스라기보다 Flutter 앱 구조와 외부 SDK 연동을 학습한 초기 구현으로 보는 것이 적합합니다.

## 기술 스택

- Dart
- Flutter
- Kakao Flutter SDK
- Cupertino Icons

## 실행 방법

Flutter SDK가 설치된 환경에서 실행합니다.

```bash
flutter pub get
flutter run
```

## 폴더 구조

```text
KHUloset_1/
  AndroidManifest.xml
  main.dart
  pubspec.yaml
```

## 현재 상태

- 기본 Flutter 프로젝트 파일 일부와 `main.dart`가 루트에 있는 단순 구조입니다.
- Android/iOS 표준 프로젝트 폴더가 완전한 형태로 포함되어 있지는 않습니다.
- 채용용 대표 프로젝트보다는 모바일 학습 및 프로토타입 기록으로 분류하는 것을 권장합니다.

## 학습/구현 포인트

- Flutter 앱 entry point 구성
- Material/Cupertino 기반 UI 학습
- Kakao Flutter SDK 의존성 설정

## TODO

- 표준 Flutter 프로젝트 구조로 재정리
- README에 화면 캡처 추가
- Kakao SDK 설정값이 노출되지 않도록 `.env` 또는 platform secret 관리 방식 정리
