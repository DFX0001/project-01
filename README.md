# First Aid — Online Magazine (final homepage)

This is a single-page final homepage for the First Aid project. It contains the required sections for presentation and submission.

Local preview

1. Open File Explorer and go to the folder: `C:\Users\DANIAL\OneDrive\Desktop\info_projects\01`.
2. To preview in a browser you can simply double-click `index.html`.
3. (Optional) If you want a local HTTP server and have Python installed run:

```powershell
py -m http.server 8000
# or
python -m http.server 8000
```

Then open http://localhost:8000 in your browser.

Images / prototypes

- Place your author photo at `assets/danial.jpg`.
- Place your final prototype images as `assets/prototype01.jpg`, `assets/prototype02.jpg`, `assets/prototype03.jpg`.
- After adding these files, reload the page to see them.

Final requirements (for submission)

- Be fully functional and ready for presentation.
- Uploaded to GitHub and publicly accessible (GitHub Pages, Vercel, Netlify, etc.).
- Clearly explain your project (what it is, why it matters, who it is for, how it works).
- Include final sketches / prototypes and sponsor interview section.

Deployment (quick GitHub Pages)

1. Create a new GitHub repository.
2. From the project folder (`01`) run:

```powershell
cd "C:\Users\DANIAL\OneDrive\Desktop\info_projects\01"
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. In the repository settings enable GitHub Pages (use `main` branch and folder `/`). Your site will be available at `https://YOUR_USERNAME.github.io/YOUR_REPO/`.

What I can do next

- Help push the project to GitHub (you provide the repo URL).
- Prepare a submission checklist and export links for presentation.
- Add a contact / sponsor form or email integration.
# Первая Помощь — Онлайн-журнал (teaser)

Минималистичный одностраничный сайт-тизер для школьного/университетского проекта — страница описывает идею, требования и авторов.

Локальный просмотр:

1. Откройте терминал в папке `01`.
2. Запустите простой HTTP-сервер:

```bash
python -m http.server 8000
# Первая Помощь — Онлайн-журнал (teaser)

Минималистичный одностраничный сайт-тизер для школьного/университетского проекта — страница описывает идею, требования и автора.

Локальный просмотр:

1. Откройте терминал в папке `01`.
2. Запустите простой HTTP‑сервер (если установлен Python):

```bash
py -m http.server 8000
# или
python -m http.server 8000
```

3. Откройте в браузере http://localhost:8000/index.html

Добавление фото автора:

- Положите ваш файл фото в `01/assets/danial.jpg` (имя важно — `danial.jpg`) и оно автоматически отобразится в разделе «Автор».

Деплой:

- Рекомендуется GitHub Pages: создайте репозиторий, запушьте содержимое папки `01` в ветку `gh-pages` или включите Pages из `main` и укажите папку `/`.
- Можно также использовать Vercel или Netlify (drag&drop или привязка репозитория).

Дальше я могу:
- Заполнить контентами (тексты статей, 1–2 шаблона статей).
- Добавить форму подписки (с сервисом типа Formspree).
- Подготовить репозиторий и автоматический деплой.
