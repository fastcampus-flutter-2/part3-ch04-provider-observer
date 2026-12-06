# Changelog

이 프로젝트의 주요 변경 사항을 기록합니다.

## 2026-12-06

### 1. Flutter / Dart SDK 최신화
- Flutter `3.50.1` / Dart `3.14.0` 환경에 맞게 최신화
- `pubspec.yaml`의 Dart SDK 제약 조건 업데이트 (`>=3.3.4 <4.0.0` -> `^3.14.0`)

### 2. 주요 패키지 업데이트 내역
| 패키지 | 기존 버전 | 변경 버전 |
| --- | --- | --- |
| `flutter_riverpod` | `^2.5.1` (`2.5.1`) | `^3.4.3` (`3.4.3`) |
| `cupertino_icons` | `^1.0.6` (`1.0.8`) | `^2.0.0` (`2.0.0`) |
| `flutter_lints` (dev) | `^3.0.0` (`3.0.2`) | `^6.0.0` (`6.0.0`) |

### 3. 코드 마이그레이션 및 플랫폼(Android/iOS) 설정 업데이트
- **Riverpod 3.x 마이그레이션 (`lib/main.dart`)**:
  - `ProviderObserver`가 `base class`로 변경됨에 따라 `ProviderLogger`를 `final class`로 선언
  - `didAddProvider`, `didUpdateProvider`, `didDisposeProvider` 시그니처를 `ProviderObserverContext` 기반으로 업데이트
  - Riverpod 3.x에서 레거시로 분리된 `StateProvider.autoDispose`를 `Notifier` + `NotifierProvider.autoDispose` (`CounterNotifier`)로 마이그레이션
  - `print` 호출을 `debugPrint`로 변경하고 불필요한 문자열 보간 중괄호 정리, `FloatingActionButton`에 `+` 아이콘 추가
- **위젯 테스트 업데이트 (`test/widget_test.dart`)**:
  - `ProviderScope` 및 `ProviderLogger`를 포함하여 `MyHomePage` -> `SecondPage` 이동 및 카운터 증가 동작을 검증하도록 수정 (`flutter test` 통과)
- **Android 설정 최신화**:
  - Groovy DSL(`settings.gradle`, `build.gradle`, `app/build.gradle`)에서 Kotlin DSL(`.gradle.kts`)로 마이그레이션
  - Gradle `7.6.3` -> `9.5.0`, AGP `7.3.0` -> `9.3.1`, Kotlin `1.7.10` -> `2.4.20` (AGP 9 built-in Kotlin 적용, `id("kotlin-android")` 제거 및 `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }` 적용)
  - Java 17 (`JavaVersion.VERSION_17`), `minSdk = flutter.minSdkVersion`, `targetSdk = flutter.targetSdkVersion`, `compileSdk = flutter.compileSdkVersion`, `ndkVersion = flutter.ndkVersion` 적용
  - `android/gradle.properties`에서 더 이상 사용되지 않는 `android.enableJetifier=true` 제거 및 JVM 메모리 옵션 최신화
- **iOS 설정 최신화**:
  - `ios/Runner.xcodeproj/project.pbxproj`의 `IPHONEOS_DEPLOYMENT_TARGET`을 `12.0` -> `13.0`으로 상향

### 4. 정적 분석 및 테스트 결과
- `flutter analyze`: **0 errors, 0 warnings** (Flutter 3.47+의 `package:flutter/material.dart` deprecation 관련 info 2건만 존재)
- `flutter test`: **1/1 통과** (`ProviderLogger`의 `didAddProvider`, `didUpdateProvider`, `didDisposeProvider` 로그 출력 정상 확인)
