# Md-life-2.0.1.1
Игра про молодежные движение в городе находка 
# Собирает APK игры в облаке GitHub: Actions → «Собрать APK» → Run workflow. Готовый файл появится в разделе Releases.
name: Собрать APK
on: { workflow_dispatch: {} }
permissions: { contents: write }
jobs:
  apk:
    runs-on: ubuntu-latest
    timeout-minutes: 40
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: android-actions/setup-android@v3
      - name: Проект Capacitor с игрой
        run: |
          pip install pillow || pip install --break-system-packages pillow
          python3 apk-build.py prepare
          cd app && npm install --no-audit --no-fund && npx cap add android
          cd .. && python3 apk-build.py patch
          cd app && npx cap sync android
      - name: Подпись (один и тот же ключ — обновления ставятся поверх, сохранения целы)
        run: |
          mkdir -p ~/.android
          if [ -f roofer-debug.keystore ]; then cp roofer-debug.keystore ~/.android/debug.keystore; else echo "::warning::roofer-debug.keystore не найден: ключ будет новым, обновление поверх старой версии не встанет"; fi
      - name: Сборка APK
        run: cd app/android && chmod +x gradlew && ./gradlew assembleDebug --no-daemon
      - run: cp app/android/app/build/outputs/apk/debug/app-debug.apk ROOFER-LIFE.apk
      - uses: actions/upload-artifact@v4
        with: { name: ROOFER-LIFE-apk, path: ROOFER-LIFE.apk }
      - uses: softprops/action-gh-release@v2
        with:
          tag_name: 'apk-${{ github.run_number }}'
          name: 'ROOFER LIFE — APK #${{ github.run_number }}'
          body: 'Скачайте ROOFER-LIFE.apk ниже и установите (на телефоне разрешите установку из этого источника).'
          files: ROOFER-LIFE.apk
