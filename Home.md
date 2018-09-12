# CLI

## rallycoding ES Lint
`npm install --save-dev eslint-config-rallycoding`

## Firebase
`npm i --save firebase@5.0.3`

## Redux Thunk
`npm install --save redux-thunk`

## React Redux
`npm install --save react-redux redux`

## React Router (navigation)
npm install --save react-native-router-flux

## Check connected devices
`adb devices`

## Initialize new project

`react-native init projectname --version 0.55.4`

Current version 0.55.6 has bug, so use older version.

https://stackoverflow.com/questions/51178688/unexpected-token-import-as-error-when-creating-new-react-native-project

https://github.com/facebook/react-native/issues/14209

## Check react-native version

`react-native -v`

## Run react native

`react-native run-android`

## Generate APK

https://facebook.github.io/react-native/docs/signed-apk-android

`keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`

Set the generated file my-release-key.keystore under android/app in your project.

Follow above instructions on editing `gradle.properties`

cd to android folder

`gradlew assembleRelease`

APK is inside `\android\app\build\outputs\apk`