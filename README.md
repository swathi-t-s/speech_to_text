# SpeakFlow AI — Django Speech-to-Text

A starter implementation of the hiring assignment: browser microphone recording, near-real-time chunk transcription with Faster-Whisper, user accounts, and per-user transcription history with CRUD.

## Features
- User registration, login and logout (Django authentication).
- Browser microphone capture with `MediaRecorder`.
- Audio is sent to Django in roughly 7-second WebM chunks.
- Faster-Whisper performs speech recognition; language can be auto-detected, English (`en`) or Hindi (`hi`).
- Each non-empty chunk is stored in the database against the signed-in user.
- Dashboard supports viewing, editing and deleting transcript records.
- SQLite works out of the box; MySQL is supported through environment settings.

## Requirements
- Python 3.10 or newer (Python 3.11 recommended).
- A working microphone and a modern browser.
- Internet access on first model use so Faster-Whisper can download its model.
- For MySQL: MySQL Server and the build prerequisites needed by `mysqlclient`.

## Windows setup

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
copy .env.example .env
```

By default `.env.example` uses SQLite so you can start immediately. For MySQL, create the database:

```sql
CREATE DATABASE speech_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Then edit `.env`:

```ini
DB_ENGINE=mysql
DB_NAME=speech_db
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=127.0.0.1
DB_PORT=3306
```

Run migrations and start the server:

```powershell
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ and create a normal user account.

## First transcription
The first request downloads the configured Whisper model (`tiny` by default). This can take time and requires internet access. The model is cached for later use. CPU settings (`WHISPER_DEVICE=cpu`, `WHISPER_COMPUTE_TYPE=int8`) are selected for compatibility, but transcription speed depends on your computer.

## Important implementation notes
- This is near-real-time chunk processing, not true token-by-token streaming. A partial result generally appears after a chunk has been recorded and processed.
- Chunks are stored as separate transcript rows. If a phrase is split at a chunk boundary, the model may omit a word or punctuation. For a production system, use a streaming ASR service or overlapping audio windows with de-duplication.
- This starter stores transcript text, not raw microphone audio. `audio` is an optional model field for future file-upload support.
- Browser microphone access generally requires HTTPS in deployment; localhost is allowed for development.
- Add HTTPS, secure cookies, rate limiting, monitoring, and stronger deployment settings before production use.
- Do not commit `.env`, passwords, or secret keys to GitHub.

## Project layout

```text
speech_project/       Django settings and URL configuration
transcription/        model, views, forms and Faster-Whisper service
templates/             HTML templates
static/css/            Styles
static/js/             Browser microphone recording
```

## Useful commands

```bash
python manage.py check
python manage.py makemigrations transcription
python manage.py migrate
python manage.py test
```

## GitHub

```bash
git init
git add .
git commit -m "Initial Django speech to text application"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/speech-to-text-django.git
git push -u origin main
```

## Deployment
Deploy to a Python-capable host (for example, a VM or container platform). Configure environment variables, MySQL/PostgreSQL, persistent media if needed, HTTPS, and a production WSGI server such as Gunicorn. This archive is source code; it is not already deployed.
