# Команды обновления сайта «Архив семьи Загоскиных»

Локальная папка проекта: `/Users/vaz/Documents/Архив`

## 1. GitHub Pages (`https://vaz-ru.github.io/zagoskin-archive/`)

```bash
cd /Users/vaz/Documents/Архив
git add -A
git commit -m "Описание изменений"
git push origin main
```

## 2. Собственный сервер (`https://vaz-ru.mooo.info/zagoskin`)

Доступ по SSH/SFTP: `vaz@vaz-ru.mooo.info:2222`  
Папка на сервере: `/opt/MySite/zagoskin/` (строчными буквами)

### Полная синхронизация изменённых файлов (`rsync`)

```bash
rsync -avz --progress \
  --chmod=Du=rwx,Dg=rx,Do=rx,Fu=rw,Fg=r,Fo=r \
  --exclude='.git/' \
  --exclude='.DS_Store' \
  --exclude='.nojekyll' \
  --exclude='.gitignore' \
  --exclude='docker-compose.yml' \
  --exclude='nginx.conf' \
  --exclude='*.drawio*' \
  --exclude='*.mmd' \
  --exclude='DEPLOY.md' \
  -e 'ssh -p 2222' \
  "/Users/vaz/Documents/Архив/" \
  vaz@vaz-ru.mooo.info:/opt/MySite/zagoskin/
```

> Флаг `--chmod=Du=rwx,Dg=rx,Do=rx,Fu=rw,Fg=r,Fo=r` предотвращает ошибку `403 Forbidden` на новых PDF и сканах, копируемых с macOS.  
> Слэш `/` в конце `"/Users/vaz/Documents/Архив/"` обязателен.

### Если на сервере всё же появилась ошибка 403 Forbidden

```bash
ssh -t -p 2222 vaz@vaz-ru.mooo.info \
  'sudo chmod -R a+rX /opt/MySite/zagoskin'
```

### Проверка прав на файлы в случае проблем

```bash
ssh -p 2222 vaz@vaz-ru.mooo.info \
  'ls -la /opt/MySite/zagoskin/ /opt/MySite/zagoskin/Vl_archive/'
```

### Быстрая загрузка только 4 основных файлов (`scp`)

```bash
scp -P 2222 \
  "/Users/vaz/Documents/Архив/"{index.html,zagoskin_tree.html,zagoskin_tree.svg,vaz_27_11_2026.ged} \
  vaz@vaz-ru.mooo.info:/opt/MySite/zagoskin/
```

## 3. Проверка после выгрузки

Откройте сайт и обновите кэш браузера: **`Cmd + Shift + R`**.
