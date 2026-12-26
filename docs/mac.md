# Blood Alert on the Mac

The app needs Apple silicon and macOS 15 or later. Unzip the download, drag **Blood Alert** to Applications and double-click it. SDL2 comes inside the app. The [manual](manual.md) has every key.

Saves, recordings, `settings.json`, `rules.ini` and `maps` are in `~/Library/Application Support/blood-alert`. Use `--data FOLDER` to keep them elsewhere.

## Make the app

Start in a fresh copy of the game, in the folder with `package.blood`. You need [Blood](https://blood-lang.org), [Socket Firewall](https://github.com/SocketDev/sfw-free) for the package download and Apple's command line tools. Blood uses the version in `package.blood` and writes files that Clang can turn into the program.

```sh
sfw blood pkg fetch
blood build --release --target macos-arm64 --emit ir -o blood-alert-mac
```

You can do that part on Linux too. In that case, take the game folder, including `blood-alert-mac`, to the Mac for the rest.

Download [SDL2-2.32.10.dmg](https://github.com/libsdl-org/SDL/releases/download/release-2.32.10/SDL2-2.32.10.dmg) into the game folder. These commands check the download before opening it, copy the Apple silicon part of the framework and sign the app for use on your own Mac.

```sh
(
  set -eu
  CC=clang sh blood-alert-mac/bootstrap.sh
  app="Blood Alert.app"
  contents="$app/Contents"
  mkdir "$app"
  mkdir -p "$contents/MacOS" "$contents/Resources" "$contents/Frameworks"
  cp blood-alert-mac/blood0 "$contents/MacOS/blood-alert"
  cp mac/Info.plist "$contents/"
  cp mac/BloodAlert.icns LICENSE.md NOTICE.md "$contents/Resources/"
  cp -R assets licenses "$contents/Resources/"

  echo '4a7ac31640d70214e848f994be8a12849c0f97918a7e6c2e27a40036166d1a7f  SDL2-2.32.10.dmg' | shasum -a 256 -c -
  disk=$(mktemp -d)
  hdiutil attach -readonly -nobrowse -noautoopen -mountpoint "$disk" SDL2-2.32.10.dmg
  trap 'hdiutil detach "$disk" && rmdir "$disk"' EXIT
  framework="$contents/Frameworks/SDL2.framework"
  ditto --noextattr --noqtn --norsrc --arch arm64 "$disk/SDL2.framework" "$framework"
  codesign --force --sign - "$framework"
  codesign --force --sign - "$app"
  codesign --verify --deep --strict "$app"
)
```

Open `Blood Alert.app` or run the program inside it. To compare a battle with the same one on Linux, run this without opening a window.

```sh
"Blood Alert.app/Contents/MacOS/blood-alert" --skirmish quarry --seed 1 --ticks 600 --digest 200
```
