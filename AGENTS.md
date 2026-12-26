# AI agent guidelines

## Project

**grocery-list-maker-flutter**: an Android app to make grocery lists and share them, built with Flutter, BLoC and Hive.

This is an old project. Keep it working and safe. Do not modernize or restructure it unless the owner asks.

## Checks

Run these commands with Flutter 3.3.10 before you call a change done. CI runs the same ones, a secret scan of the whole history and a vulnerability scan of `pubspec.lock`. The repo has no tests.

```bash
flutter pub get
flutter analyze --no-pub
flutter build bundle
```

## Good to know

- Use Flutter 3.3.10. The SDK constraint in `pubspec.yaml` is below Dart 3, and CI uses this version.
- CI does not build the Android app. Before you merge a change in `android/`, such as a Dependabot PR for Gradle, build the APK yourself.
- The owner makes a release by hand, because the APK is signed with a key that is not in the repo. The tag is the version of `pubspec.yaml` with a `v`, such as `v1.0.1+10`.
- The `*.g.dart` files are generated. After you change a model, run `flutter pub run build_runner build --delete-conflicting-outputs`.

## CI

- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout, unless a later step pushes.
- Never use `pull_request_target`.
- When you add a package manager, add an entry to `.github/dependabot.yml`.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
