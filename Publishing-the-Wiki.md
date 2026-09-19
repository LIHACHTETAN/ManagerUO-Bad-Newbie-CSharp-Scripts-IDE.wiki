# Как опубликовать эту Wiki

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Точный список файлов и последовательность для ручной загрузки: [Порядок загрузки файлов](Upload-Order).

GitHub Wiki — отдельный Git-репозиторий с окончанием `.wiki.git`.

## Через браузер

1. Откройте вкладку **Wiki** своего репозитория.
2. Создайте первую страницу с именем `Home`.
3. Клонируйте Wiki-репозиторий или добавляйте страницы по одной.
4. Скопируйте все `.md` и папку `images` из этого комплекта.
5. Убедитесь, что `_Sidebar.md` и `_Footer.md` находятся в корне Wiki.

## Через Git

После создания первой страницы:

```powershell
git clone https://github.com/OWNER/REPOSITORY.wiki.git
Copy-Item .\ClassicUO-GitHub-Wiki\*.md .\REPOSITORY.wiki\
New-Item -ItemType Directory -Path .\REPOSITORY.wiki\images -Force | Out-Null
Copy-Item .\ClassicUO-GitHub-Wiki\images\* .\REPOSITORY.wiki\images\ -Recurse -Force
cd .\REPOSITORY.wiki
git add .
git commit -m "Add ClassicUO documentation"
git push
```

Замените `OWNER` и `REPOSITORY` фактическими значениями.

## Рекомендуемые настройки репозитория

- включить Wiki в **Settings → Features**;
- создать GitHub Release;
- приложить ZIP и `.sha256.txt`;
- добавить ссылку на Wiki в основной `README.md`;
- не загружать пользовательские профили и игровые данные.

## Обновление документации

При следующем выпуске сначала сверяйте Runtime/API и поведение интерфейса, затем меняйте Wiki. Старую сигнатуру API нельзя переносить без проверки текущей регистрации.
