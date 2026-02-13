# Продвинутые техники

Здесь описаны расширенные возможности настройки.

## Кастомизация темы

### Изменение цветов

```yaml
theme:
  palette:
    - scheme: default
      primary: teal
      accent: orange
```

### Добавление логотипа

```yaml
theme:
  logo: assets/logo.png
  favicon: assets/favicon.png
```

## Использование плагинов

### Установка плагинов

```bash
pip install mkdocs-git-revision-date-localized-plugin
```

### Настройка в mkdocs.yml

```yaml
plugins:
  - search
  - git-revision-date-localized
```

## Работа с JavaScript

### Подключение скриптов

```yaml
extra_javascript:
  - js/custom.js
  - https://example.com/external.js
```

### Пример custom.js

```javascript
document.addEventListener('DOMContentLoaded', function() {
    console.log('Сайт загружен!');
});
```

## Оптимизация для SEO

```yaml
site_description: Описание для поисковых систем
site_author: Автор сайта

extra:
  generator: false  # Скрыть генератор MkDocs
```

## Мультиязычность

```yaml
plugins:
  - search
  - i18n:
      default_language: ru
      languages:
        en: English
        ru: Русский
```

## Советы по производительности

1. Минифицируйте CSS и JavaScript
2. Используйте кэширование
3. Оптимизируйте изображения
4. Включайте только необходимые плагины

## Отладка

### Проверка конфигурации

```bash
mkdocs --config-file mkdocs.yml build --verbose
```

### Проверка ссылок

```bash
mkdocs build --strict
```

## Безопасность

- Обновляйте зависимости регулярно
- Не включайте чувствительные данные
- Используйте HTTPS
- Проверяйте сторонние скрипты

