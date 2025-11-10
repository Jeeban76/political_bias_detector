# Political Bias Detector (Full Development Version)

This is a complete Django project for local development.

## Setup (recommended using Conda)
1. Create and activate environment:
   ```bash
   conda create -n biasdetector python=3.10 -y
   conda activate biasdetector
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run migrations and server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
4. Open http://127.0.0.1:8000/

## Notes
- The app uses a transformer model if available; otherwise it falls back to a simple keyword classifier.
- To avoid downloading large models during development, the fallback kicks in automatically.
