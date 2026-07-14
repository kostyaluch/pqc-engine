# PQC Engine

Локальний двигун **Photo Quality Checker** (tools.tatet.me/photoquality): виконує аналіз фото нативними Tesseract і OpenCV — у рази швидше за перевірку в браузері.

## Встановлення

1. Скачайте останній `PQCEngine-vX.Y.Z.zip` зі сторінки [Releases](https://github.com/kostyaluch/pqc-engine/releases/latest).
2. Розпакуйте у будь-яку папку (наприклад `C:\PQCEngine\`) і запустіть `PQCEngine.exe`.
3. Оновіть сторінку Photo Quality Checker — з'явиться бейдж «⚡ Локальний двигун».
4. (Опційно) Автозапуск: `Win+R` → `shell:startup` → покладіть туди ярлик на exe.

Двигун слухає лише `127.0.0.1` і приймає запити тільки від tools.tatet.me. Без нього сайт працює як зазвичай, просто повільніше.

> Тут лише релізи. Вихідний код — у основному (приватному) репозиторії інструментів, папка `photoquality/engine/`.
