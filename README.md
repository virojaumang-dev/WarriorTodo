# Warrior To-Do (Android)

## Get the APK without Android Studio (GitHub)
1. Create a new GitHub repository.
2. Upload the contents of this folder, including the hidden `.github` folder.
   If your upload skips it, use "Add file > Create new file", name it
   `.github/workflows/build-apk.yml` and paste in that file's text.
3. Open the Actions tab, run "Build APK", and wait for it to finish.
4. Download `WarriorTodo-apk`, unzip it, open `app-debug.apk` on your phone and
   allow installation from that source.

## Or with Android Studio
Open this folder, let it sync, then Build > Build APK(s).

## Notes
- The whole app is `app/src/main/assets/index.html`.
- The APK is a debug build for personal use, not for the Play Store. Each cloud
  build is signed with a new key, so installing a newer one means uninstalling
  the old one first, which erases your tasks.
