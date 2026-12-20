# Словацька Народна Республіка

Інтерактивний сайт вигаданої мікронації СНР. Статичний сайт без збирання: потрібен лише `index.html` і папка `assets`.

## Як розмістити на GitHub Pages

1. Створіть акаунт на github.com і натисніть **New repository**. Назвіть, наприклад, `snr`, поставте **Public**.
2. Натисніть **uploading an existing file** і перетягніть усі файли та папку `assets` (`index.html`, `404.html`, `.nojekyll`, `README.md`, `assets/`). Натисніть **Commit changes**.
3. Відкрийте **Settings → Pages**. У розділі **Build and deployment** виберіть **Deploy from a branch**, гілка `main`, папка `/ (root)`, натисніть **Save**.
4. Через 1–2 хвилини сайт буде за адресою `https://ВАШ-НІК.github.io/snr/`.

## Через термінал

```
git init
git add .
git commit -m "СНР"
git branch -M main
git remote add origin https://github.com/ВАШ-НІК/snr.git
git push -u origin main
```

Потім увімкніть Pages, як у кроці 3.

## Власний домен

У **Settings → Pages → Custom domain** вкажіть домен і додайте в DNS запис `CNAME` на `ВАШ-НІК.github.io`.

## Структура

- `index.html`: увесь сайт (стилі та скрипти всередині)
- `assets/`: зображення, відео та гімн
- `404.html`: перенаправлення на головну
- `.nojekyll`: вимикає обробку Jekyll
