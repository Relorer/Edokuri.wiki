Localization files are located in `edokuri\assets\translations\`

After the localization changes, it is necessary to generate localization files
> 1. Run `flutter pub run easy_localization:generate -S "assets/translations"`
> 1. Then run `flutter pub run easy_localization:generate -f keys -o locale_keys.g.dart -S "assets/translations"`

Example of using localization: `LocaleKeys.recent.tr();` where _recent_ is the name of the record in the localization files

[More about easy_localization](https://pub.dev/packages/easy_localization)