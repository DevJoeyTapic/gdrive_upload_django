# GDrive Upload

- Project directory map
    ```
    project_root/
    ├─ server/
    │  ├─ manage.py
    │  ├─ settings.py
    │
    ├─ api/
    │  ├─ views.py
    │  ├─ urls.py
    │  ├─ drive_service.py
    │
    ├─ creds/
    │  └─ drive_credentials.json
    ├─ .env
    ```

- Create and activate python environment
    ```
    python -m venv .venv
    venv\Scripts\activate
    ```

- Install Django and dependencies
    ```
    pip install django django-extensions
    pip install djangorestframework
    pip install djangorestframework-simplejwt
    pip install google-auth google-auth-oauthlib google-auth-httplib2 google-api-python-client

    ```

