# Публикация на GitHub Pages

Репозиторий: **[RodionDa/otkr](https://github.com/RodionDa/otkr)**

## Отправьте файлы с компьютера

В PowerShell:

```powershell
cd $HOME\Desktop\otkr
git init -b main
git add -A
git commit -m "Свадебное приглашение"
git remote add origin https://github.com/RodionDa/otkr.git
git push -u origin main
```

Если `git remote add` уже выдаёт ошибку «remote origin already exists»:

```powershell
git remote set-url origin https://github.com/RodionDa/otkr.git
git push -u origin main
```

## Включите GitHub Pages

В репозитории: **Settings** → **Pages** → **Source:** Deploy from a branch → **Branch:** `main`, папка **`/ (root)`** → Save.

## Адрес сайта в интернете

После включения Pages (подождите 1–2 минуты):

**[https://RodionDa.github.io/otkr/](https://RodionDa.github.io/otkr/)**

## Файлы в репозитории

В корне: `index.html`, `styles.css`, `катя.jpg`, `илья.jpg`.
