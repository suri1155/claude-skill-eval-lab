---
name: fastapi-endpoint
description: Use when creating a new API endpoint or modifying an existing endpoint in a FastAPI backend.
---

# FastAPI Endpoint Skill

When adding or changing an API endpoint in this FastAPI project, follow these rules:

1. Put route handlers in the `routers/` folder, one file per resource.
2. Define request and response models using Pydantic classes.
3. Use `async def` for route handlers.
4. Always set `response_model` and an explicit `status_code` on the route decorator.
5. Raise `HTTPException` with a clear message for error cases.
6. Add a short docstring to every endpoint.
7. Register any new router in `main.py` with `app.include_router(...)`.