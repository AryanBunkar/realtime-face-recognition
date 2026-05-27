# Face Recognition Streamlit App

This repo contains a Streamlit front-end located in `streamlit_app.py` and an optional FastAPI backend under `app/`.

## Deploy to Streamlit Cloud

1. Push this repository to GitHub.
2. Make sure `streamlit_app.py` is the app entrypoint.
3. In Streamlit Cloud, create a new app and select this GitHub repo.
4. Set the main file to `streamlit_app.py`.
5. Streamlit Cloud will install dependencies from `requirements.txt` automatically.

## Run locally

```powershell
python -m pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Notes

- The app now runs face detection, recognition, and identity registration directly inside Streamlit.
- The `app/` backend code is still present, but it is not required for the Streamlit deployment.
- If you want to use the FastAPI backend locally instead, start it with:

```powershell
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
