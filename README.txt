name: Build APK
on:
  workflow_dispatch:
  push:
    branches: [main, master]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Prepare www folder
        run: |
          mkdir -p www/img www/icons
          cp index.html manifest.json sw.js www/
          cp image*.jpg www/img/
          cp icon-*.png www/icons/
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - run: npm install
      - run: npx cap add android
      - run: npx cap sync android
      - run: cd android && chmod +x gradlew && ./gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: Qulqulluu-Yaared-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk
