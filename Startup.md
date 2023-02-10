# Setting up the environment

1. Install [git](https://git-scm.com/)
> 1. Set the name `git config --global user.name "John Doe"`
> 1. Set the email `git config --global user.email johndoe@example.com`
> 1. [More about configuring git
](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
2. Install [Visual Studio Code](https://code.visualstudio.com/) _(or another IDE to your liking)_
1. Install [Flutter](https://docs.flutter.dev/get-started/install)
1. Run `flutter doctor` to confirm that you are ready to use Flutter
1. [Switch to the beta channel of Flutter](https://docs.flutter.dev/development/tools/sdk/upgrading)
> 1. Run `flutter channel beta`
> 1. Then run `flutter upgrade`

# Run the application

1. Clone the repository `git clone https://github.com/Relorer/Edokuri.git`
1. Open the cloned repository in the ide _(for example in Visual Studio Code)_
1. Create a file in the root of the project with the name `.env`
1. Add `YANDEX_DICTIONARY_KEY=dict.lorem.key` line to the `.env` file (get the real key [here](https://yandex.com/dev/dictionary/), or ask for it from [@Relorer](https://www.github.com/Relorer))
1. Install dependencies `flutter pub get`
1. Build the generated files `flutter pub run build_runner build --delete-conflicting-outputs`
1. Generate localization files
> 1. Run `flutter pub run easy_localization:generate -S "assets/translations"`
> 1. Then run `flutter pub run easy_localization:generate -f keys -o locale_keys.g.dart -S "assets/translations"`
8. [Create](https://developer.android.com/studio/run/managing-avds) and run a virtual device
1. Run the app `flutter run`