# ChangeGuard Marketplace Website & Assets (`website/`)

Ця папка містить готовий статичний сайт та PNG-логотипи для модерації в **Atlassian Marketplace**.

## Файли
- `assets/logo-144.png` — іконка `144×144` px (завантажується в Marketplace як **App Logo**).
- `assets/logo-512.png` — іконка високої роздільності `512×512` px.
- `index.html` — головна сторінка продукту (Overview + Pricing).
- `docs.html` — документація адміністратора (посилання для поля **Documentation URL**).
- `privacy.html` — політика приватності Runs on Atlassian (поле **Privacy Policy URL**).
- `eula.html` — ліцензійна угода (поле **EULA URL**).
- `support.html` — підтримка та SLA (поле **Support URL**).

## Перед публікацією (обов'язково)
1. Заміни `support@yourdomain.com` у файлах `privacy.html`, `support.html`, `eula.html` на свій реальний email підтримки (наприклад, створений для проєкту Gmail або доменний email).
2. Завантаж вміст папки `website/` на безкоштовний **GitHub Pages**:
   - Створи публічний репозиторій на GitHub (наприклад, `changeguard-docs`).
   - Залий туди файли з папки `website/` (щоб `index.html` лежав у корені репозиторію).
   - У налаштуваннях репозиторію: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
   - Через 1 хвилину отримаєш URL виду `https://<tvoyi-nik>.github.io/changeguard-docs/`.
3. Встав ці посилання у форму **Atlassian Marketplace Partner Portal**:
   - **Vendor / App Website:** `https://<tvoyi-nik>.github.io/changeguard-docs/`
   - **Documentation:** `https://<tvoyi-nik>.github.io/changeguard-docs/docs.html`
   - **Privacy Policy:** `https://<tvoyi-nik>.github.io/changeguard-docs/privacy.html`
   - **EULA:** `https://<tvoyi-nik>.github.io/changeguard-docs/eula.html`
   - **Support:** `https://<tvoyi-nik>.github.io/changeguard-docs/support.html`
