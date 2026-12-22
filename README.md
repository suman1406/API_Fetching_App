# Flutter API Fetching Application

A small Flutter Developer Assignment for Zylentrix demonstrating HTTP data fetching, asynchronous UI states and navigation.

## Features

- Fetch a list of posts and parse JSON into the `Post` model.
- Display post titles using a scrolling list.
- Use a future-backed UI with loading, empty and error states.
- Navigate to a post's detail view and toggle between light and dark Material 3 themes.

## Implementation

The current implementation is intentionally compact: `lib/main.dart` contains the app, data model and screen widgets. There are no separate model, service or screen folders in the tracked version. `pubspec.yaml` declares Flutter, HTTP and Google Fonts; `test/widget_test.dart` is the included starter widget test.

## Run locally

Install Flutter with a compatible Dart SDK (the manifest uses Dart ^3.6.0), and connect a device or start an emulator.

```bash
flutter pub get
flutter devices
flutter run
```

Use `flutter analyze` and `flutter test` to check the workspace. The external sample API requires internet connectivity and could be unavailable. The included test and platform builds were not executed during the documentation review.

**Author:** Suman Panigrahi.
