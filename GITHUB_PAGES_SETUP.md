# Настройка GitHub Pages для нового репозитория

## Быстрая инструкция

### Шаг 1: Залить код в новый репозиторий

```bash
# Если репозиторий уже создан на GitHub
git remote add origin https://github.com/ВАШ_USERNAME/НАЗВАНИЕ_РЕПОЗИТОРИЯ.git
git branch -M main
git push -u origin main
```

### Шаг 2: Настроить GitHub Pages через веб-интерфейс

1. Откройте ваш репозиторий на GitHub
2. Перейдите в **Settings** (Настройки) - кнопка справа вверху
3. В левом меню найдите раздел **Pages** (или **Pages** в старых версиях)
4. В разделе **Source** (Источник) выберите:
   - **Branch:** `gh-pages` (если используете `mkdocs gh-deploy`)
   - **Branch:** `main` или `master` → папка `/docs` (если используете другой способ)
   - **Branch:** `main` или `master` → папка `/` (если деплоите из корня)
5. Нажмите **Save** (Сохранить)

### Шаг 3: Настроить workflow для автоматического деплоя

#### Вариант A: Использовать существующий workflow

Если у вас уже есть файл `deploy-mkdocs.yml` или `workflows/deploy-mkdocs.yml`, он должен автоматически запуститься после push.

#### Вариант B: Создать новый workflow

1. В репозитории нажмите на вкладку **Actions**
2. Нажмите **New workflow** (или **Set up a workflow yourself**)
3. Создайте файл `.github/workflows/deploy.yml`:

```yaml
name: Deploy MkDocs to GitHub Pages

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install mkdocs mkdocs-material

      - name: Deploy
        run: mkdocs gh-deploy --force
```

4. Сохраните файл (Commit changes)

### Шаг 4: Запустить деплой

#### Способ 1: Автоматический (через push)

```bash
git add .
git commit -m "Настройка GitHub Pages"
git push
```

Workflow запустится автоматически.

#### Способ 2: Ручной запуск

1. Перейдите в **Actions** на GitHub
2. Выберите workflow "Deploy MkDocs to GitHub Pages"
3. Нажмите **Run workflow** → **Run workflow**

### Шаг 5: Дождаться завершения деплоя

1. Перейдите в **Actions** на GitHub
2. Дождитесь завершения workflow (обычно 1-2 минуты)
3. Должна появиться зеленая галочка ✅

### Шаг 6: Проверить сайт

После успешного деплоя сайт будет доступен по адресу:

```
https://ВАШ_USERNAME.github.io/НАЗВАНИЕ_РЕПОЗИТОРИЯ/
```

Например:
```
https://Kew1710.github.io/ITMO_ICT_WebDevelopment_tools_2024-2025/
```

**Важно:** Первый деплой может занять 1-5 минут. Обновите страницу через несколько минут.

## Настройка через mkdocs gh-deploy

Если используете команду `mkdocs gh-deploy`:

1. Убедитесь, что в `mkdocs.yml` указан правильный `site_url`:
   ```yaml
   site_url: https://ВАШ_USERNAME.github.io/НАЗВАНИЕ_РЕПОЗИТОРИЯ/
   ```

2. Выполните команду:
   ```bash
   mkdocs gh-deploy --force
   ```

3. Это создаст/обновит ветку `gh-pages` автоматически

4. В настройках GitHub Pages выберите источник: **Branch: gh-pages**

## Проверка настроек GitHub Pages

1. Перейдите: **Settings** → **Pages**
2. Убедитесь, что:
   - **Source** указан правильно (ветка `gh-pages` или другая)
   - Есть зеленая галочка "Your site is live at..."
   - Указан правильный URL

## Частые проблемы

### Проблема: "Your site is ready to be published"

**Решение:**
- Убедитесь, что выбран правильный источник (ветка)
- Дождитесь завершения первого деплоя (может занять несколько минут)
- Проверьте, что workflow завершился успешно

### Проблема: Сайт показывает 404

**Решение:**
1. Проверьте URL - он должен быть: `https://USERNAME.github.io/REPO_NAME/`
2. Убедитесь, что в `mkdocs.yml` указан правильный `site_url`
3. Проверьте, что деплой завершился успешно
4. Подождите 1-5 минут и обновите страницу

### Проблема: Workflow не запускается

**Решение:**
1. Проверьте, что файл workflow находится в `.github/workflows/`
2. Убедитесь, что синтаксис YAML правильный
3. Проверьте, что вы пушите в правильную ветку (main/master)
4. Убедитесь, что в настройках репозитория включены Actions

### Проблема: "Permission denied" при деплое

**Решение:**
1. В workflow должен быть блок:
   ```yaml
   permissions:
     contents: write
   ```
2. Убедитесь, что у вас есть права на запись в репозиторий

## Быстрая проверка

После настройки проверьте:

1. ✅ **Settings** → **Pages** → видите URL сайта
2. ✅ **Actions** → последний workflow завершился успешно (зеленая галочка)
3. ✅ Сайт открывается по указанному URL
4. ✅ На сайте виден контент (не 404)

## Готово!

После выполнения всех шагов ваш сайт будет доступен на GitHub Pages, и Яндекс.Метрика начнет работать автоматически.

