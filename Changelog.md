_**Q:** How this is difference to the one in [Releases](https://github.com/iqfareez/app_waktu_solat_malaysia/releases) page?
**A:** This one excludes the pre-releases changelog. IOW, this changelog page is what the end-user would cares about._

_Also, this changelog focused on **Android** releases only. Maaf, web release di-anaktirikan_

## [Ver. `2.2.5`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/2.2.5%2B81) - 11 October 2021

- :arrow_up: Migrated **deprecated** [device_info](https://pub.dev/packages/device_info) and [package_info](https://pub.dev/packages/package_info) to **plus** version; [device_info_plus](https://pub.dev/packages/device_info_plus) and [package_info_plus](https://pub.dev/packages/package_info_plus) respectively.
- :new: **Subtle red indicator** will be shown if latest version of the app is available.
  - Location: **Menu** button on bottom navigation bar.
  - Android <= 23 will no longer supported in the upcoming version.
- :triangular_flag_on_post: Prayer table **time format** is now respecting setting. [#88](../issues/88)
- :fire: Removed azan notification introduction dialog. _(That one introduced in ver [`2.0.0`](#ver-200---31-august-2021) back then)_
- :scissors: Simplify devlog instagram URL
- :lipstick: Minor UI changes divider in About Page.

## [Ver. `2.2.4-hotfix`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/2.2.4-hotfix%2B80) - 1 October 2021

- :bug: Fix `FormatException: Trying to read MMM from 01 Okt-2021 05:43:00 at position 3`. Date format from JAKIM is **not standard** so the app can't parse it. Issue [#86](../issues/86).
- :pencil2: Update changelog link in About Page.

## [Ver. `2.2.3`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/2.2.3%2B79) - 28 September 2021

- : Fixed time from API is being **wrongly parsed** as 12-Hour system (supposedly 24-Hour system), causing wrong time shown for some zones _(eg: Zohor time in Sabah)_. Issue [#85](../issues/85). Thank you, anonymous user for alerting me about this issue. (Yes, this is repeated issue similar to [this](#ver-11389-hotfix---19-february-2021) update back then :man_facepalming:)
- :lipstick: Minor UI change manual location chooser - cleaner header textstyle.
- :alembic: Temporary disable `Salam Jumaat` wish (`summary`) in notification. Issue [#81](../issues/81).

## [Ver `2.2.2`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/2.2.2%2B78) - 22 September 2021

- :pencil2: Some improvement in **prayer time timetable**:
  - Fixed a **typo**: ~~Imsak~~ Syuruk. [#80](../issues/80).
  - Added **other prayer times** (Imsak & Dhuha)
  - Smaller gaps in between Column, so user wont have to scroll to far.
  - Added tooltip to some column headers.
- 👽 **API Migration** from mpti906 to JAKIM e-solat API. Fixed [#83](../issues/81). A part of [#82](../pull/82). [Why?](https://github.com/iqfareez/app_waktu_solat_malaysia/pull/82#issuecomment-927835374)
- :building_construction: Added [backup API](https://mpt-backup-api.herokuapp.com/) if Jakim's server is down.
- :art: Using [grouped_list](https://pub.dev/packages/grouped_list) in manual location chooser. List is now grouped by their negeri, with a minor UI change for better indication that the zone is currently selected.
- :truck: Changed the way how app is saving zone to device. Previously saving location using their index (`int`), but it will face problem if later JAKIM want to change their zone (add/remove). So now it will save the Jakim Code (`String`) itself. Your saved data will be migrated automatically.
- :lipstick: Fix overflow Inkwell in About dialog buttons.
- :building_construction: Make **azan notification** as **default**.
- :pencil2: Removed reference to [mpti906](https://mpt.i906.my/) in About Dialog.
- :arrow_up: Upgrade some dependencies
- :coffin: Other code cleanups, incl. purging unused reference, code & constants.

## [Ver `2.1.0`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/2.1.0%2B72) - 2 September 2021

- :bug: Fix wrong zone for some **Sarawak** district - Fix wrong mapping from JAKIM code to mpti906 location code that resulting in fetching the wrong prayer time. Affected user may need to change to other location and change back to your actual location to clear up the cache. (Thanks to some users for reporting this issue)
- 🚑 Fixed **jankiness issue** after ads is loaded. Replaces the official `google_mobile_ads` package with [@atrope](https://github.com/atrope)'s [fork](https://github.com/SuaMusica/googleads-mobile-flutter).
- ♿ Adjust link text colour contrast to **improve readability** in About page.
- :arrow_up: Upgrade 19+ dependencies.

## [Ver `2.0.0`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/2.0.0%2B71) - 31 August 2021

- 🚛 Migrate Flutter project to [**null safety**](https://dart.dev/null-safety).
- :sparkles: Added **azan notification**. Now there are two types of notification, default sound and azan. Existing user will be asked if they want to try. Source: https://soundcloud.com/alafasy/sets/athan. Closed [#39](../issues/39):
  - Both types will use **different notification channel**. This is required to [satisfy](https://developer.android.com/training/notify-user/channels) requirement of Android 8.0+ and to maintain backward compatibility. (Syuruk will use same default notification channel regardless of the notification type)
  - Added option to **select preferred notification** in onboarding page.
  - Added option to change preferred notification type in **Notification Settings** page. (Required app restart to apply changes)
  - Prompt existing user to change to azan notification.
- :fire: Remove **skip** button to skip page in Onboarding screen. (User can still swipe right)
- Added summary text in notification for **Syuruk** and **Zohor** (for Jumaat).
- Timestamp in notification is now showing the actual prayer time. (Not the time when the notification fired, because sometimes it get delayed). Closes [#71](../issues/71)
- :heavy_plus_sign: Added [flutter_restart](https://pub.dev/packages/flutter_restart) - Easy restart the app natively.
- Update [**Privacy Policy**](https://github.com/iqfareez/app_waktu_solat_malaysia/wiki/Privacy-Policy).
- Resizes image assets (smaller).
- :zap: Reduce **snackbar** time and simplify text (for Location Chooser).
- :fire: Remove old **hijri offset** setting.
- Added some Padding to loading & error animation (in GetPrayerTime).
- :heavy_minus_sign: Remove unused [isolate_handler](https://pub.dev/packages/isolate_handler). Realized that I never use the implementation before. :clown_face:
- :arrow_up: Major version dependencies upgrade: [provider](https://pub.dev/packages/provider): `^5.0.0 -> ^6.0.0` and [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications): `^6.0.0 -> ^8.1.1+1`
- Code cleanup (a lot...)
- and (probably) more not documented.

## [Ver `1.26.143`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.26.143%2B66) - 5 August 2021

- :heavy_plus_sign: Added [google_mobile_ads](https://pub.dev/packages/google_mobile_ads). Unobtrusive ad is now showing on the main page. Alert me if inappropriate ads is showing.
- :heavy_plus_sign: [firebase_remote_config](https://pub.dev/packages/firebase_remote_config). Hijri offset data now fetched from the server (controlled by me so remind me if I forgot to update, allow up to 8 hours for the changes fully propagates), removed manual adjustment setting. Issue [#54](../issues/54).
- :heavy_plus_sign: [in_app_review](https://pub.dev/packages/in_app_review). In App Review window will show after app launch count is equal to 10. Hoping to receive positive or constructive criticism after this.
- :heavy_plus_sign: [flutter_lints](https://pub.dev/packages/flutter_lints). Applied coding best practices followed with code cleanup, and refactoring.
- :sparkles: New **Monthly Prayer Table**, featuring beautiful [IIUM SHAS Mosque](https://i2.wp.com/news.iium.edu.my/wp-content/uploads/2017/06/10982272836_29abebc100_b.jpg?ssl=1) 🕌:heart:. [#55](../issues/55)
- Added **offline cache support**. By default, if criteria are met (same location, same month & same year), prayer data will load data from storage (if available) instead fetching from the API.
- :zap: MPTI906 new dart **model**. (https://jsontodart.zariman.dev is quite nice tool)
- :zap: Better error messages for `ZoneChooser` and `GetPrayerTime`.
- :goal_net: Throw error when detected location is **not in Malaysia**. Commit ref [b500e4c](../commit/b500e4c9ef15db4c69f2fef6a0e25f4a0ede5e49). Also fixed `invalid argument(s)` error.
- :art: Added some icons in `ZoneChooser` error dialog.
- Added button to open system location setting when failed to get location. Commit ref [8a80e5f](../commit/8a80e5f75be32ade13b2763ed5e99dd1327f9d86).
- :lipstick: Solat Card UI improvement:
  - More **subtle shadow** under solat card.
  - Will **not stretch** with the screen. Now constraints to fixed width. (I admit it still looks teribble when in landscape mode)
- Copy & Share changes:
  - Copy prayer times button moved to share fab.
  - The message `You can set defaults in Setting -> Sharing` will only show **on first opened**.
  - Added '**Copy**' option to default sharing setting in Setting page.
- Added **notification troubleshooter** page. (Issue [#77](../issues/77))
- Added **fix notification prompt** on main page. (Will be shown based on some condition)
- Changed **datatype** `String` to `GeoPoint` in Feedback page for `Position` field value.
- Limit URL string text by one line in FAQs page.
- **Prompt user to provide email** (so that I could reply) in **Feedback page** if the message sounded like a question. _(Nah not an AI, just checking if the text contains question mark `?`)_
- :lipstick: Main header part (that one houses date and location button, below the appbar) now **adapts** to its children. Means no longer overflow date/location widget.
- :adhesive_bandage: Fix wrong coloured button in no compass error.
- :arrow_up: Upgrade dependencies.
- :arrow_up: Upgrade **Gradle** version to 4.1.0.
  Changed `minSdkVersion` to `19`. Drop supports Android lower than version 4.4 (KitKat).
- 🆕 [CODE] improvements.
  - Make `LocationDatabase` static.
  - New `DebugToast` class.
  - Removed unused notification UI code. Commit [bcafcb3](../commit/bcafcb31d6351666c2b860ef1974b9779052042b)
  - `FlutterLocalNotificationsPlugin()` instance no longer referenced from the `main.dart`. Commit [555593c](../commit/555593c6caee32db693a11d30f4d3fc985cc2039).
  - Renamed file `cachedPrayerData.dart` to `temp_prayer_data.dart` and probably more that I forgot to take note.
- Changed `SizedBox` to `Padding` widget in app icon (AboutPage) so that the loading indicator will not be clipped & overflowed.
- Updated [Privacy Policy](https://github.com/iqfareez/app_waktu_solat_malaysia/wiki/Privacy-Policy).

## [Ver `1.20.127`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.20.127%2B59) - 4 July 2021

- Updated **Share the app** message in **Contribution page** which now includes both [Play Store link](http://bit.ly/MPTdl) and [web app link](http://waktusolat.web.app/).
- :art: Rounded corner **app icon** in About page.
- :art: **New theme changing animation** (Sun/Moon animation). Original code from [here](https://github.com/shubhamhackz/light_dark_toggle).
- Fix **cannot open URL** in Android 11 (API 30). Removed `canLaunch` checker and `forcewebview` parameter.
- :adhesive_bandage: Increase **timeout** to get GPS to `12`s.
- Rename title to **MY Prayer time**. Affect recent screen on Android.
- Minor `Provider` and GetStorage `optimization`. Commit ref [af1e8f3](../commit/af1e8f343a4aa2655a3396f1322ac1d00510bbc0)
- Showing a proper error screen when no compass sensor exists on device. No more blank grey screen. Fixes [#70](../issues/70).
- Set default **Hijri offset** to -1. This should affect new installs only. Commit ref [6503b6e](../commit/6503b6ed0e569f3f7b4233923db4691f0f00adbe)
- Smaller loading indicator in About Page (10px less than the icon). Commit ref [d77e4ae](../commit/d77e4ae48725ca3babb823ce84e0201105770d0c)
- :arrow_up: Upgrade dependencies.

## [Ver `1.20.120`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.20.120%2B56) - 30 May 2021

- :sparkles: Introducing **Onboarding screen**. This screen is shown when user open the app for the first time to setup few settings in app. User can 1) Set **location** and 2) Set **preferred theme**. Assets are from [BAM Free 3D Illustration Kit](https://www.uistore.design/items/bam-free-3d-illustration-kit/). Package used: [introduction_screen](https://pub.dev/packages/introduction_screen). Closes [#62](../issues/62).
- Removed **Retry** button when get location throw an error. Side effect of `FutureBuilder` implementation.
- The manual location chooser will **refresh** regardless of if the previous value is same.
- Add `10`s timeout to get location method.
- Changes `RichText` with `Text.rich` in `ZoneChooser` for Error Widget.
- :card_file_box: Changed my [Twitter](https://twitter.com/iqfareez) username in About page.
- :arrow_up: Upgrade and update dependencies (incl major).
- :truck: Refactor `ZoneChooser` class to be more modular so that it can be reusable by in Onboarding Screen.
- :triangular_flag_on_post: [DEBUG] Add Erase all data to clear all setting. Basically, a `GetStorage().erase`. You can find it after enabling app's developer mode.
- :truck: [CODE] Migrate from `GetX` to `Provider` for `ThemeController`.
- :truck: [CODE] Some methods are now marked as `static` so no need to create a new instance of them.
- :building_construction: [CODE] Changed `StreamBuilder` to `FutureBuilder` method for fetching prayer time. As a result, I be able to get rid that old **BLoC** method implemented in app. This result in creating `LocationProvider` to assist the operation.
  :truck: Change [bitly](http://bit.ly/MPTdl) link to [FDL](https://solat.page.link/get) link in copy and share message.
- :art: Update **MPT theme** image. [031fd12](../commit/031fd1246da42970c04d614880e0464b60b5d49a)
- :fire: Remove extra space in ZoneChooser error dialog. [9bc1fb1](../commit/9bc1fb16a32fdb87c6bdf483457b5baab61f850f)
- Snackbar after location has been selected is reduced to `1500`ms. [29147d2](../commit/29147d24f92af69a922c33626734c45904234bee)
- :art: Reorder About Page list items. Also, added some `padding` to copyright information. [de6adad](../commit/de6adad77874447507f7762cc16ed421917370ac)
- Adding back location **position** in debug dialog. Also included in Send Feedback metadata.
- Add more **debug toast** where it is necessary.
- :fire: Remove [get](https://pub.dev/packages/get) and [rxdart](https://pub.dev/packages/rxdart) from `pubspec.yaml` (but these packages are still used by some other dependencies)
- :lipstick: Changed content padding values in setting some `AlertDialog`.
- :heavy_plus_sign: [email_validator](https://pub.dev/packages/email_validator). The feedback form will not send if incorrect email format is entered. However, user still can leave the email field empty.
- :sparkles: Added **Frequently Asked Questions (FAQs)** page. Items are fetched from cloud database (Firestore). The page can be accessed from About Page or Send Feedback page.
- Add `SizedBox` widget at the bottom of setting page to give it breathable space.
- Bring back the **copyright** information in About Page.
- Set `addDefaultShareMenuItem` to `true` and set colour `navigationBarColor` for Chrome Custom Tabs
- Tell user (toast message) that they will receive a copy of their response if email address is provided.
- Increase **divider thickness** to 2 in AboutPage.dart.
- Added `more apps by me` link in AboutPage.dart.
- Restructured text in AboutPage.dart; Added link to e-solat [Jakim page](https://www.e-solat.gov.my/) and [MPTi906 API](https://mpt.i906.my/api.html) website.

## [Ver `1.18.98`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.18.98%2B51) - 13 April 2021 (

- :adhesive_bandage: Temp fix for offsetted **hijri date** [#54](../issues/54), I just change the assignation for G`etStorage()` when app started. This will affect only for new installs, where `GetStorage()` object not existed yet, existing user will need to adjust the hijri date manually. Guide to change offset date can be find [here](http://bit.ly/mpthijrioffset).
  Change colour for some elements.
- Hide keyboard after press send in **Send feedback** option.
- Change response text after submit feedback.
- **Share/Copy** timetable now respect the offset-ed hijri day.

## [Ver `1.18.97`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.18.98%2B51) - 28 March 2021

- **Flutter** 2.0
- Added `Scrollbar` to the location lists.
- :heavy_plus_sign: [cloud_firestore](https://pub.dev/packages/cloud_firestore), [firebase_core](https://pub.dev/packages/firebase_core), [device_info](https://pub.dev/packages/device_info)
- **Feedback page redesign**, user no longer use email as medium of sending the report. Now the data is transmitted via Firebase Firestore. The pro of this method is that user can remain **anonymous**, but it is recommended to **provide an email** address so that I can contact you for following up the issue.
- :art: Redesign a little bit in AboutPage.dart including changing font in version text, bring down the copyright legalese.
- :arrow_up: Upgrade most dependencies to **null safety** versions.
- Fix attempt for the [#56](../issues/56). Not sure about the issue tbh.
- Fixed **offset Hijri date** on both web and Android (Issue [#59](../issues/59)) - Ability to adjust the offset by +-2 days.
- [CODE] Enable `multidex` (Android)
- :fire: Code cleanup & minor UI fix.

## [Ver `1.15.94`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.15.93%2B46) - 28 February 2021

- :sparkles: Introduced **Share to WhatsApp** option. The texts will be formatted beautifully (**bold**, _italic_ etc.) Default setting can be changed in Setting page. So, there are three options of sharing now. **1- Ask, 2- Plain Text, 3-WhatsApp**.
- :sparkles: **Adjustable prayer time text** sizes. Defaulted to size **14**. Minimum is **12** and can go up to **22**. Issue [#8](../issues/8).
- Add `http://` to links so other apps _(e.g.: WhatsApp/Telegram)_ can generate a link preview.
- Upgraded 8 dependencies! Including [flutter_svg](https://pub.dev/packages/flutter_svg) that caused the release to be delayed [(dnfield/flutter_svg#479)](https://github.com/dnfield/flutter_svg/issues/479)
- Fix `CircularProgressIndicator` weird size in About page.
- Add share **subject** parameter, useful for example, email app.
- :globe_with_meridians: Added open on [**web**](https://waktusolat.web.app/).
- Fix some Flutter **button deprecation** including `OutlineButton`, `RaisedButton` & `FlatButton`. [Flutter notice](https://docs.google.com/document/d/1yohSuYrvyya5V1hB6j9pJskavCdVq9sVeTqSoEPsWH0/edit?usp=sharing).
- Change some random information. Yea random typo, grammar itu ini.
- Change `Accept this location` to `Set this location` in locationChooser dialog.
- [CODE] Upgrade f[lutter_local_notification](https://pub.dev/packages/flutter_local_notifications) to `4.0.1`, it has breaking changes. Looking at the [changelog](https://pub.dev/packages/flutter_local_notifications/changelog#400), I hoping there is some increase in notification scheduler performance.
- Others (may) not documented.

## [Ver `1.13.91-hotfix2`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.13.91-hotfix2%2B43) - 19 February 2021

- :globe_with_meridians: Custom fork [hijri](https://github.com/iqfareez/hijri_date) packages to make it more Malaysian friendly ([Huh?](../releases/tag/1.13.91-hotfix2%2B43#:~:text=so%20that%20tak%20guna%20sgt%20istilah%20mcm%20arabic%20tu)). Thanks to Aqil Mohd for the idea.
- :rewind: Reverted to the **good old** [**mpti906**](https://mpt.i906.my/api/prayer/sgr-1) API (yes again hahaha), no longer use [JAKIM](https://www.e-solat.gov.my/index.php?r=esolatApi/takwimsolat&period=month&zone=SGR01) API because very often downtime and affected the user experience. Thanks to Aqil Mohd again.
- Notification threshold until rescheduled reduced to **two days** (Previously three days).

## [Ver `1.13.89-hotfix`](../releases/tag/1.13.89-hotfix%2B42) - 19 February 2021

- Fixed **time conversion** conflict when converting 12:00 to epoch, and later affected UI view. It supposed to be converted to 12pm but it was converted to 12am (hshshhs :joy:). Closes [#49](../issues/49). Thanks to [butitik](https://github.com/butitik).
- Change notification **naming convention** to Malay to make it consistent with the UI, however channel name not (yet) effected. Related to [#45](../issues/45). Thanks to Aqil Mohd.

## [Ver `1.13.87`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.13.87%2B41) - 17 February 2021

- :heavy_plus_sign: Added [geocoding](https://pub.dev/packages/geocoding).
- Prayer time zone is now **detected in app**. This should fix the issue [#28](../issues/28) where some location is wrongly detected.
  - Caveat: Geocoding plugin uses **Google Play Service API**, so, devices like Huawei may not be supported.
  - Previously, user location is sent to `mpti906` API for getting JAKIM code. _(Introduced in ver. [`1.3.15`](#ver-1315---29-september-2020))_
  - Honorable mention to Mr. Aizal Manan who contribute ideas in fixing this issue.
- Prayer time data now fetched directly from [e-solat JAKIM](https://www.e-solat.gov.my/) API. No more [mpti906](https://mpt.i906.my/) API.
- :tada: Added **Qibla compass** feature. Thanks to [flutter_qiblah](https://pub.dev/packages/flutter_qiblah) and its example (I take most of the code from there hehe 👀)
- Bump `compileSdkVerison` and `targetSdkVersion` to **`30`** (Android 11 support)
- Change naming convention to Malay nomenclature [#45](../issues/45). However, notification name not effected (or the notification channel will be messed up).
- :fire: [Code] Remove prayer name dart class.
- :heavy_plus_sign: Added [font_awesome_flutter](https://pub.dev/packages/font_awesome_flutter) to replace most of material icons in app.
- Changes in prayer email feedback template
- Use `BouncingScrollPhysics` (like in iOS) in About page. _Saja nak kasi kepelbagaian design haha._

<!-- TODO: Replace https://github.com/iqfareez/app_waktu_solat_malaysia with `..` -->

## [Ver `1.12.76-stable`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.12.76-stable%2B36) - 27 January 2021

- :zap: **Fixed app not responding** issue. No automatic notification scheduling when open app or changing theme. It will reschedule back after 3 days on app reopening. Issue [#31](../issues/31) solved.
- Other notification improvements :bell::
  - **Expandable** when needed, ability to reveal more location text without clipping. Issue [#34](../issues/34) solved.
  - Notification gets its own **dedicated settings** :gear:. Including troubleshooting option if needed
    - Added ability to **limit the notification scheduling**. By default, the app will schedule notification until the end of the month. This process is sacrificing performance. UI will feel slow and unresponsive. So, this option is to set the max number of notifications the app can schedule is up to **7 days**. Commit reference: [df47ffa](../commit/df47ffaa9b358016b0cbdd65f8163ac84224e379)
    - Added force update notification kForceUpdateNotif in troubleshooting section. In case the user didn't receive any notification in app.
- **Secret debug** setting/dialog changes :shushing_face::
  - Added **developer mode** :man*technologist:. Long press logo (2 times) on AboutPage to turn it on. (Inspired by \_Telegram* and _Android_)
  - Added option to toggle **Verbose debug mode** on/off. Important information will be shown in toast messages.
  - Added few more fields including last notification get scheduled in DateTime format.
  - When developer mode is already enabled, dialog will shown in the first long press.
- :gear: Categorized according to category. Added padding around heading.
- :lipstick: Added space between URL and comma in feedback page, some apps will treat the comma is part of URL. Issue [#31](../issues/31). Reference commit [60c5e9c](../commit/af1fd4e1ecf11b6618b773890ef45c69cef41f71)
- Replaced **toast** `Location updated and saved` response with **Snackbar**. (Interfered with some verbose debug features)
- :mag: Fixed all imports. ~20 imports changed to relative path. Thanks to this [dart-import](https://marketplace.visualstudio.com/items?itemName=luanpotter.dart-import) extension. Commit reference [af1fd4e](../commit/af1fd4e1ecf11b6618b773890ef45c69cef41f71)
- :mag: `ScaffoldMessenger.of(context)` to fix Scaffold showSnackBar deprecated.
- :lipstick: Changed theme app **mockup images**. Firebase link changed. Using Pixel 3a device emulator is kinda cool.
- :arrow_up: Bump [device_info](https://pub.dev/packages/device_info): ^1.0.0 package.
- Added Firebase analytics to Android dependencies. Use for analytics purposes. We do not collect any personal data from the users. Commit reference [c8f8072](../commit/c8f80721115160bf375b8d1b285ca2b8a9c2c0e3)
- :page_facing_up: Update **copyright** year. [#40](../issues/40)
- Added [JAKIM e-solat](https://www.e-solat.gov.my/) link, accessible at Setting/About, the green banner. Clickable.
- App title in `About` page changed to `MPT 2021` (yeaa happy new year to you too). Copyright text format also fixed.
- Improved keyword grammatical mistakes in few, random `Setting` locations.
- Correctly implements `Share the app`. Share functionality is now working. Accessible at - `Setting/About/Contribution and Support`. Commit reference [18a6a19#r46369728](../commit/18a6a19acbd2415954af5f51e8915d45acd042d9#r46369728)
- :heavy_plus_sign: Added [flutter_web_browser](https://pub.dev/packages/flutter_web_browser). Some of the link now open in **custom tabs**, speedy and better experiences.

## [Ver `1.11.55`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.11.55%2B30) - 2 December

- :zap: Daily notification now **run isolated** from the main thread. This made possible by [isolate_handler](https://pub.dev/packages/isolate_handler) plugin, and also this [gist](https://gist.github.com/taciomedeiros/50472cf94c742befba720853e9d598b6). [#31](https://github.com/iqfareez/App-Waktu-Solat-Malaysia/issues/31)
  - However, there still a few noticeable slowdowns but it not as severe as the previous release (except when you change theme). Users at least can now change settings (am/pm or show other prayer time) without triggering the notification scheduler again.
- :bell: App will remind users at **00:05 on the first day of the month** to open the app for scheduling notification. _(As the API only provide prayer data for the current month, notification scheduling for the next month can't be done.)_

## Ver [`1.11.53-hotfix`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.11.53-hotfix) & [`1.11.53-hotfix.2`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.11.53-hotfix.2%2B28) - 30 November

- :bug: Fix notification behavior where it will create new channel for every time the app show notification. [See screenshot](https://user-images.githubusercontent.com/60868965/100547159-2c0ae600-32a0-11eb-8a53-f1685e0ef6f6.jpg).
  - If your notification setting is quite mess, it is suggested to uninstall MPT and then reinstall back.
- :pencil2: Fix **grammatical error** in notification. _(Yes, small things does matter)_

## [Ver `1.11.53`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.11.53%2B26) - 29 November

- :sparkles: Notification reminder is now available for Fajr, Syuruk, Zuhr, Asr, Maghrib, Isya', feature request [#25](https://github.com/iqfareez/App-Waktu-Solat-Malaysia/issues/25). See also: [caveats](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.11.53%2B26#:~:text=page%20email%20template.-,Caveats,-%3A).
- Changed GitHub username link (@fareezMaple -> @iqfareez) [#27](https://github.com/iqfareez/App-Waktu-Solat-Malaysia/issues/27)
- :heavy_plus_sign: Added [rxdart](https://pub.dev/packages/rxdart), [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications).
- Modify donation option the `Donation and Support`.
- Added more entries to secret debug dialog.
- Also added two new entries to `feedback` page email template.

## [Ver `1.10.51-hotfix`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.10.51-hotfix) - 18 November

- :pencil2: Fixed issue where **Labuan** (`WLY 02`) maps to wrong location code. Issue [#26](https://github.com/fareezMaple/App-Waktu-Solat-Malaysia/issues/26). Commit ref [1d2414c](https://github.com/iqfareez/app_waktu_solat_malaysia/commit/1d2414ca82bec20d397897bbd7253373a9016ee4)
- `Show other prayer time` ListTile's is now tappable. Switch can be triggered by tapping on ListTile. Commit ref [058a3f3](https://github.com/iqfareez/app_waktu_solat_malaysia/commit/058a3f35564302a6ebf91261ec528102c46d2970)

## [Ver `1.10.49`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.10.49%2B22) - 12 November

- :new: Added **Imsak**, **Syuruk** and **Dhuha** time - _(Imsak is 10 min before Fajr, Dhuha is 28 min after syuruk)_. Users need to enable them manually in setting).
- :lock: Security improvement. API call now using **`https`** protocol. Thanks to https://mpt.i906.my/ API. Besides, the app no longer use `android:usesCleartextTraffic="true"` flag in Android Manifest.
- :bug: Fixed `503` error on getting prayer time. (This caused by previous API)
- :pencil2: Fixed slightly wrong location in Kelantan.
- :heavy_plus_sign: Added [provider](https://pub.dev/packages/provider) - Users no longer need to restart the app to apply settings.
- :heavy_plus_sign: Added [auto_size_text](https://pub.dev/packages/auto_size_text) - Using smaller date widget, it caused overflowed on devices in small screen.
- **Release notes page** now open in browser.
- :arrow_up: Update some dependencies.
- :wastebasket: Code clean-up _(Delete unused file from the older API implementation etc.)_

<!-- https://github.com/iqfareez/app_waktu_solat_malaysia/releases?after=1.10.49%2B22 -->

## [Ver `1.1.40`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.1.40%2B19) - 20 October 2020

(yes, typo version number🌚)

- :watch: Users are now able to change **12-hour** or **24-hour** system.
- :broom: Cleaned up **menu** sheet.
- :rewind: Restored error message when failed to connect.
- :new: Dedicated **Settings** page.
- :new: New **About Page**.

## [Ver `1.6.32-hotfix`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.6.32-hotfix%2B15) - 11 October 2020

- MPT is now **open sourced** :tada:. It is licensed under [GPL-3.0](https://github.com/iqfareez/app_waktu_solat_malaysia/blob/master/LICENSE).
- :wheelchair: Fixed some text are not readable during light/dark mode. Refer issue [#18](https://github.com/fareezMaple/App-Waktu-Solat-Malaysia/issues/18)
- :wastebasket: Cleaned up feedback email template. Removed unwanted content. Refer issue [#19](https://github.com/fareezMaple/App-Waktu-Solat-Malaysia/issues/19)
- **Privacy Policy** and **Release Notes** now open in app WebView.
- Theme page shortcut in bottomAppBar.

## [Ver `1.5.29`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.5.29%2B14) - 8 October 2020

- :last_quarter_moon: Added **dark mode**. Thanks to this [article](https://medium.com/swlh/flutter-dynamic-themes-in-3-lines-c3b375f292e3).
- :bug: Refix the issue where user can't copy / share on the first run after installation. [#17](https://github.com/fareezMaple/App-Waktu-Solat-Malaysia/issues/17)
- :heavy_plus_sign: Depend on [get](https://pub.dev/packages/get) package.
- :lipstick: In manual location list, currently selected location is now **highlighted**. This will help user to quickly know which location is currently selected.
- :lipstick: Simplify feedback page (Removed emoji reaction etc)
- :lipstick: Increase space between solatCard. Previously 500 was changed to 320 factors.
- :bento: Change splash screen icon to match with app icon.
- :page_facing_up: Added **Contribution** page
- :zap: No longer use restart widget, used streambuilder to refresh prayer time _(Safer approach but make the code spaghettier :spaghetti:)_
- :truck: Most of FlatButton is changed to TextButton widget. _(Flutter 1.22 new widget)_
- :bulb: Added hint that MPT will become open sourced.
- :shushing_face: Added **secret debug dialog**. Tap and hold the app icon in about page will.....
- :pencil2: Toast appears when user select `Accept this location` in ZoneChooser.
- :pencil2: Change string `Location updated` to `Location updated and saved` to better tell user that their selected location will be preserved.
- :pencil2: Fix some string grammar / capitalization mistake.
- :pencil2: Changed `Subuh` to `Fajr` and `Zohor` to `Zuhr` for more consistent language. (Prayer Time page | Share and Copy)
- :pencil2: Consistent in capitalization in bottomAppBar options.
- :broom: Code clean-up

## [Ver `1.3.15`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.3.15%2B10) - 29 September 2020

- :sparkles: Location can be set **based on your location** (GPS or network) - again, credit to [mpti906](https://mpt.i906.my/api.html) API.
  - :heavy_plus_sign: Added [geolocator](https://pub.dev/packages/geolocator)
  - You need to **accept the permission** when prompted. If it fails to get gps location, it will fall back to manual selection.
  - Previously set location data may get deleted.
- :heavy_plus_sign: Added [flutter_spinkit](https://pub.dev/packages/flutter_spinkit) - nice looking loading indicators - Implemented in GetPrayertime and ZonePicker screens.
- :man_technologist: Code reformats, location data no longer fetched from JSON assets, used class instead.

## [Ver `1.2.11`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.2.11%2B9) - 21 September 2020

- :alien: Fixed issue [#14](https://github.com/fareezMaple/App-Waktu-Solat-Malaysia/issues/14): Current API, [AzanPro](https://api.azanpro.com), is out of date from JAKIM and some location shows wrong prayer time. Changed API provider to [WaktuSolat](http://waktusolatapp.com/api/v2/) API.
- :passport_control: Added two new permissions in manifest: `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` (to be used later)
- :wastebasket: Removed unused permission: `VIBRATE`
- :pencil2: Changed toast response when copy timetable from Copied to Timetable copied.
- :pencil2: Change material app title to `My Prayer Time` (more short), this should reflect on Recent Action (Android)
- :pencil2: Swap `Kuala Lumpur, Putrajaya` string in location chooser.

## [Ver `1.2.7`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.2.7%2B8) - 16 September 2020

- :heavy_plus_sign: Added [share](https://pub.dev/packages/share)
  - **Share** prayer timetable.
  - FAB end-docked to bottomAppBar.
- Added **copy** the whole timetable functionality. Beside menu icon. Basically, copy and share message is the same content.
- TextAlignment and TextStyle in About Dialog.

## [Ver `1.0.6`](https://github.com/iqfareez/app_waktu_solat_malaysia/releases/tag/1.0.6%2B7) - 8 September 2020

- :pencil2: Concatenated word `Version` with version number in About Dialog.
- :pencil2: Removed word `BETA` on the AppBar
- :pencil2: `Rate App` has been changed to `Rate and Review`.
- :pencil2: Added string `Prayer time data provided by JAKIM` in AboutDialog.
- Feedback screen now pop itself after send button is pressed.
- BottomAppBar now pop itself after user tapped into Rate and review

<!-- https://github.com/iqfareez/app_waktu_solat_malaysia/releases?after=1.5.23-beta%2B12 -->

Ver 1.0.0 - 5 September 2020 (VersionCode 6)

Updated and completed the UI and functionality of feedback page (Include updating design, backend code, navigation etc., uses email for sending feedback)
Added open link functionality in required places (Open to default web browser).
Added device_info dependencies (Use in Feedback Page).

BETA
Ver 1.0.0-beta.3.hotfix - 30 August 2020 (VersionCode 5)

Fixed issue #6 in the previous release
Renamed changelogs history to Release notes in About Dialog
Space between prayer timecards is now resize with screen size (dynamic vertical margin).

Ver 1.0.0-beta.3 - 30 August 2020 (VersionCode 4)

App icon redesigned
Splash colour changed to #16A085 (orange)
Share FAB temporarily disabled
Introduce Menu UI modalBottomSheet (Menu item: Rate app, Send feedback, about app)
Added privacy policy and changelogs link.
User selected location are now saved, and load when the app starts (Implemented get_storage)
Added url_launcher dependency
Introduce feedback page (Accessible via menu > Send Feedback)

Old ➡ New

Ver 1.0.0-beta.2 - 25 August 2020 (VersionCode 3)

Added <uses-permission android:name="android.permission.VIBRATE"/> in Manifest - Vibrate feedback when user copy
Cancelled some initial plan :( - lead to some UI changes
Added day of the week, as well as Gregorian and Ummul Qura date
Added bottomAppBar - includes Floating Action Button, and some demo icons.
Changed fonts on some location
SingleChildScrollView now wraps whole AppBody()
Changed status bar and appbar colour to white (previosly black)
Code refactors and cleanup
Changed targetSdkVersion from 28 to 29 (Android 10) as required by Google.

Ver 1.0.0-beta - 19 August 2020 (VersionCode 2)

Ability to change location
Minor UI tweaks
Tap and hold prayer timecards to copy to clipboard
Stopped converting EPOCH timestamp into human-readable time locally. Using API instead.

ALPHA
Ver 1.0.0-alpha - 24 July 2020 (VersionCode 1)

Minimum Viable Product achieved. The basic functionality is implemented correctly. User can view five daily prayer time and that's it.

MVP

PRE-ALPHA
15 Jun 2020

Project repository created. My initial commit 🎉

Timeline sorted from latest to oldest.

_Original changelog page: https://telegra.ph/MPT-Changelogs---Malaysia-Prayer-Time-Flutter-07-20
Permanently migrate to this wiki due to content limit._
