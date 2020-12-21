# React
> **Example of what it could look like:**\
```json
    {
      "application": "react",
      "commands": ["yarn create react-app ."],
      "path": "react",
      "package_origin": "package.json",
      "packages": []
    },
```

***

# Flutter
> **Example of what it could look like:**\
```json
    {
      "application": "flutter",
      "commands": ["flutter create ."],
      "path": "flutter",
      "package_origin": "pubspec.yaml",
      "packages": []
    },
```

***
# Django
> **Example of what it could look like:**\
```json
    {
      "application": "django",
      "packages": ["Django", "django-cors-headers"],
      "package_origin": "requirements.txt",
      "commands": [
        "virtualenv env",
        "touch requirements.txt",
        ".\\env\\Scripts\\activate & pip install -r requirements.txt -U & pip list & django-admin startproject core"
      ],
      "path": "django"
    }
```

***
# Django combined with React
> **Example of what it could look like:**\
```json
    {
      "application": "django-react",
      "packages": ["Django", "django-cors-headers", "djangorestframework"],
      "package_origin": "requirements.txt",
      "commands": [
        "virtualenv env",
        "touch requirements.txt",
        ".\\env\\Scripts\\activate & pip install -r requirements.txt -U & pip list & django-admin startproject backend",
        "mv ./env/ ./backend/ & mv ./requirements.txt ./backend/",
        "yarn create react-app frontend"
      ],
      "path": "django-react"
    },
```