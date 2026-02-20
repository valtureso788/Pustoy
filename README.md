# Pystiy Homework Project

Курс: Внедрение и поддержка компьютерных систем

## Структура проекта

```
Pystiy/
├── module1/          # Модуль 1: Основы работы с компьютерными системами
│   ├── __init__.py
│   └── main.py
├── requirements.txt
└── README.md
```

## Виртуальное окружение

1. Открыть PowerShell в папке проекта:
   ```powershell
   cd "C:\Users\Windows\Desktop\Pystiy"
   ```
2. Создать виртуальное окружение (если его ещё нет):
   ```powershell
   python -m venv .venv
   ```
3. Активировать:
   ```powershell
   .venv\Scripts\Activate.ps1
   ```

## Установка зависимостей

Файл `requirements.txt` уже создан.  
Добавьте в него нужные пакеты (по одному на строку), затем выполните:

```powershell
pip install -r requirements.txt
```

## Запуск модуля 1

```powershell
python -m module1.main
```

## Git и GitHub

Репозиторий уже инициализирован и подключен к GitHub.

Для отправки изменений:
```powershell
git add .
git commit -m "Описание изменений"
git push origin main
```

