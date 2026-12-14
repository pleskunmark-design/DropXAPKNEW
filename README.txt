DropX APK (Android)

СПОСОБ 1 - без установки программ (GitHub, бесплатно)
 1. Зарегистрируйтесь на github.com и создайте новый репозиторий (New repository).
 2. Нажмите "uploading an existing file" и перетащите ВСЁ содержимое этой папки,
    включая скрытую папку .github (если её не видно - включите показ скрытых файлов).
 3. Нажмите Commit changes.
 4. Откройте вкладку Actions -> Build APK. Если сборка не пошла сама, нажмите Run workflow.
 5. Через 5-8 минут откройте завершённую сборку, внизу в Artifacts скачайте DropX-apk.
 6. Распакуйте zip - внутри app-debug.apk. Скопируйте на телефон и установите
    (разрешите "Установку из неизвестных источников").

СПОСОБ 2 - через Android Studio
 npm install
 npx cap add android
 npx cap sync android
 npx cap open android   -> Build > Build APK(s)

Чтобы обновить игру: замените www/index.html и соберите снова.
