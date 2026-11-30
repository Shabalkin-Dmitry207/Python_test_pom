# UI Automation Framework (Python + Pytest + Playwright)

Pet-проект по автоматизации тестирования веб-приложения (saucedemo.com) с использованием паттерна Page Object Model.

## Стек технологий
* **Язык:** Python 3.x
* **Фреймворк для тестов:** Pytest
* **Инструмент автоматизации:** Playwright
* **Отчетность:** Allure Report

## Структура проекта
* `config/` — настройки (URL, учетные данные) и локаторы.
* `page/` — Page Object'ы (BasePage, LoginPage, AddCartPage).
* `tests/` — сами тесты (позитивные, негативные сценарии).
* `conftest.py` — фикстуры (запуск браузера, авторизация).
* `pytest.ini` — конфигурация Pytest.

## Как запустить
1. Установите зависимости и браузеры:
```bash
pip install -r requirements.txt
playwright install
```

2. Запустите тесты с генерацией отчета:
```bash
pytest --alluredir=allure-results
```

3. Посмотрите отчет:
```bash
allure serve allure-results
```