VIBE CODING SIMULATOR — ANDROID PROJECT

Это Android Studio-проект, который упаковывает текущую HTML-версию игры в приложение Android через WebView.
Внутри уже лежит версия с русским/английским языками. Игровой прогресс и выбранный язык хранятся локально на устройстве.

КАК ПОЛУЧИТЬ APK:
1. Установи Android Studio на компьютер: https://developer.android.com/studio
2. Распакуй архив VibeCodingSimulator-Android-Project.zip.
3. В Android Studio выбери Open и открой папку VibeCodingAndroid.
4. Дождись синхронизации Gradle (нужен интернет при первой сборке).
5. Выбери Build → Build Bundle(s) / APK(s) → Build APK(s).
6. После сборки нажми Locate. APK будет в app/build/outputs/apk/debug/app-debug.apk.
7. Перешли APK на Android-телефон и установи. Если Android спросит разрешение, разреши установку из этого источника.

ВАЖНО:
- В текущей среде нет Android SDK/Gradle, поэтому готовый .apk здесь не был собран. Этот архив — исходный Android-проект для сборки APK в Android Studio.
- Это автономная версия игры. Общая таблица игроков, аккаунты, синхронизация прогресса между телефонами и настоящие серверные ивенты требуют отдельного backend-сервера.

СБОРКА APK БЕЗ УСТАНОВКИ ANDROID STUDIO (через GitHub Actions):
1. Создай новый репозиторий на github.com.
2. Загрузи туда ВСЕ файлы и папку из этого проекта (содержимое папки VibeCodingAndroid).
3. Открой вкладку Actions репозитория и включи GitHub Actions, если GitHub попросит.
4. Выбери workflow "Build Android APK" → Run workflow.
5. Дождись зелёной галочки, открой завершённый запуск и скачай Artifact "Vibe-Coding-Simulator-APK".
6. Распакуй скачанный artifact — внутри будет app-debug.apk.

Сборка через GitHub требует аккаунт GitHub и интернет. Не публикуй в репозитории пароли или ключи.
