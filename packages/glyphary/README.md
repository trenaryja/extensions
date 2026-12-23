# Glyphary

An Android icon pack with every [react-icons](https://react-icons.github.io/react-icons/) icon, more than 50,000, and a picker that searches them all. It works with [Nova](https://novalauncher.com), [Lawnchair](https://lawnchair.app) and other launchers that let you pick icons from a pack.

## Install

```sh
brew install bun temurin android-commandlinetools android-platform-tools
sdkmanager "build-tools;37.0.0" "platforms;android-37.2"
```

```sh
git clone https://github.com/trenaryja/extensions.git
cd extensions
bun install
cd packages/glyphary
```

Android only installs signed apps, so make a key once and keep it. Updates have to be signed with the same one.

```sh
keytool -genkeypair -keystore ~/glyphary.p12 -storetype PKCS12 -alias glyphary -keyalg RSA -validity 10000
```

Then connect your phone with USB debugging on:

```sh
export ANDROID_HOME="$(brew --prefix)/share/android-commandlinetools"
export GLYPHARY_KEYSTORE=$(base64 < ~/glyphary.p12)
export GLYPHARY_KEYSTORE_PASSWORD=<your password>
bun run install-apk
```

## Using it

Edit an app's icon in your launcher and choose Glyphary. Search every set at once, or narrow it to one. You pick icons one app at a time; applying the pack to everything at once does nothing.
