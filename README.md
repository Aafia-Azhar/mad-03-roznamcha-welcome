# Roznamcha: week 3 starter (step 1)

This is Roznamcha, the course app of Mobile Application Development. You build it one step a week from week 3 to week 15, in this repo. This week is step 1: the welcome screen.

This project needs Flutter 3.50.0 or newer.

## How to run

1. Connect your Android phone to your laptop with a USB cable. USB debugging must be on.
2. Open a te# Roznamcha: week 3 starter (step 1)

This is Roznamcha, the course app of Mobile Application Development. You build it one step a week from week 3 to week 15, in this repo. This week is step 1: the welcome screen.

This project needs Flutter 3.50.0 or newer.

## How to run

1. Connect your Android phone to your laptop with a USB cable. USB debugging must be on.
2. Open a terminal in this folder and run these two commands:

   ```bash
   flutter pub get
   flutter run
   ```

The first build takes several minutes. The untouched starter shows crossed boxes where your work goes.

## Your tasks

Read `lib/main.dart` and `lib/screens/welcome_screen.dart` first; the comments explain the given code. Then do TODO 1 in `lib/main.dart` and TODO 2 to 6 in `lib/screens/welcome_screen.dart` (TODO 2 also edits `pubspec.yaml`). The handout explains each, and shows the design.

### What was implemented (Step 1)
- **Theme & Typography (`TODO 1` & `TODO 3`):** Connected the app theme and styled the centered **Roznamcha** title (`displaySmall`, bold, `primary`) and greeting text (`bodyLarge`, `onSurfaceVariant`).
- **Hero Illustration (`TODO 2`):** Registered `assets/images/welcome.png` in `pubspec.yaml` and layered it (`180x180`) centered inside the circular `primaryContainer` `Stack`.
- **Feature Row (`TODO 4`):** Built a horizontal `Row` of three equal-width `Expanded` `FeatureItem` widgets (**Write**, **Mood**, and **Private**).
- **Bottom Action & Layout (`TODO 5` & `TODO 6`):** Added two `Spacer()` widgets to vertically center the main content and anchored a full-width `FilledButton` (**Get started**) at the bottom.

## Tests

Run the tests with this command:

```bash
flutter test
```

On the untouched starter, 2 tests pass and 9 fail. The two that pass check the given code. The failing tests are expected. GitHub Actions runs the same tests on every push, so it shows a red cross until you finish. When all six TODOs are done, the last line says `All tests passed!`

## My screenshot

| The welcome screen on my phone | `flutter test` output |
| :---: | :---: |
| ![The welcome screen on my phone](screenshot.png) | ![Flutter test results](screenshot1.png) |

## AI note

I asked AI to explain the starter code line by line and clarify Flutter layout concepts (`Stack`, `Spacer`, `Expanded`, and `Theme.of(context)`), while I implemented all the TODOs myself.

## Next weeks

Keep this repo. From week 4, each handout tells you how to add that week's starter files to it.
rminal in this folder and run these two commands:

   ```bash
   flutter pub get
   flutter run
   ```

The first build takes several minutes. The untouched starter shows crossed boxes where your work goes.

## Your tasks

Read `lib/main.dart` and `lib/screens/welcome_screen.dart` first; the comments explain the given code. Then do TODO 1 in `lib/main.dart` and TODO 2 to 6 in `lib/screens/welcome_screen.dart` (TODO 2 also edits `pubspec.yaml`). The handout explains each, and shows the design.

## Tests

Run the tests with this command:

```bash
flutter test
```

On the untouched starter, 2 tests pass and 9 fail. The two that pass check the given code. The failing tests are expected. GitHub Actions runs the same tests on every push, so it shows a red cross until you finish. When all six TODOs are done, the last line says `All tests passed!`

## My screenshot

![The welcome screen on my phone](screenshot.png)

Replace this picture with your own. Take a screenshot of the finished welcome screen on your phone, name it `screenshot.png`, and put it in the top folder of this repository, next to this README.

## AI note

Replace this line with one sentence that says what you asked AI, or write "I didn't use AI".

## Next weeks

Keep this repo. From week 4, each handout tells you how to add that week's starter files to it.
