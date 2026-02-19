# Pystiy Homework Project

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

## Git и GitHub

1. Инициализировать репозиторий:
   ```powershell
   git init
   git add .
   git commit -m "Initial project setup"
   ```
2. Создать репозиторий на GitHub и привязать:
   ```powershell
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPO.git
   git push -u origin main
   ```

