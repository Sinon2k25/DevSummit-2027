# DevSummit 2027 — лендинг конференции на Django

Лабораторная работа: лендинг-сайт конференции разработчиков.

## Возможности
- Главная: о конференции, спикеры, ближайшие доклады, форма регистрации (POST, CSRF, проверка уникального email)
- Программа с фильтром по направлениям и пагинацией, страница доклада
- Список спикеров и страница спикера со всеми его докладами (слаги в URL, `get_absolute_url()`)
- Django Admin: 4 модели, `ForeignKey` (Talk → Track, Talk → Speaker), кастомная шапка админки
- Адаптивная вёрстка на Bootstrap 5 + собственный CSS
- Изображения через `ImageField` (`MEDIA_URL` / `MEDIA_ROOT`)

## Запуск
1. Создать и активировать виртуальное окружение:
   ```
   python -m venv venv
   venv\Scripts\activate        # Linux/macOS: source venv/bin/activate
   ```
2. `pip install -r requirements.txt`
3. `python manage.py migrate`
4. `python manage.py seed` — демо-данные (необязательно)
5. `python manage.py createsuperuser`
6. `python manage.py runserver`

Сайт: http://127.0.0.1:8000/  
Админка: http://127.0.0.1:8000/admin/ (там же можно загружать фото спикеров и обложки докладов)

## Структура
- `config/` — настройки проекта и корневые маршруты
- `landing/models.py` — Track, Speaker, Talk, Registration
- `landing/views.py`, `landing/urls.py` — представления и маршруты
- `landing/forms.py` — форма регистрации
- `landing/templates/landing/` — base.html и дочерние шаблоны
- `templates/admin/base_site.html` — кастомная шапка админки
- `static/css/style.css` — стили
- `media/` — загружаемые изображения
