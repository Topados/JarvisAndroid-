# Джарвис — Android project

Проект создан из предоставленных XML/Kotlin-фрагментов. Откройте папку `JarvisAndroid` в Android Studio, дождитесь Gradle Sync и выберите **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

Готовый APK Android Studio сохранит в `app/build/outputs/apk/debug/app-debug.apk`.

## Важно
- Для сборки требуется Android Studio, JDK 17 и Android SDK Platform 35.
- При первом запуске Android запросит разрешения. Выдавайте их только если понимаете, зачем они нужны.
- Команда отправки SMS может отправлять сообщение напрямую при наличии разрешения `SEND_SMS`; звонок может запускаться напрямую при наличии `CALL_PHONE`.
- Распознавание речи и русский голос зависят от установленных на устройстве сервисов Google/Android и языковых пакетов.
