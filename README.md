# 🧱 Clean Architecture Empty Skeleton

Minimalistic, zero-logic project scaffold following clean architecture principles. Ready for you to build on.

## 📁 Structure

```
/texture_forge_ai/
├── api/
│   ├── __init__.py
│   ├── mission_routes.py
│   └── profile_routes.py
├── core/
│   ├── __init__.py
│   └── config.py
├── services/
│   ├── __init__.py
│   ├── ai_service.py
│   ├── dispatcher.py
│   └── module_service.py
├── database/
│   ├── __init__.py
│   └── json_handler.py
├── modules/
├── main.py
├── models.py
└── requirements.txt
```


## Run locally

Run `python3 launch_textureforge_ai.py` from an empty directory containing the script. It creates `texture_forge_ai/` in the current directory and overwrites matching generated files.

## Check the generated output

Confirm that the generated folders match the structure above, then run `python3 texture_forge_ai/main.py`. The generated entry point prints a welcome message. This scaffold has no automated test suite.
