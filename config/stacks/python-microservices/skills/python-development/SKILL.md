---
name: ck:python-development
description: Build Python microservices with Django and Flask. Use for business logic, repository pattern, Celery tasks, RabbitMQ events, pytest testing, and API development.
license: MIT
version: 1.0.0
argument-hint: "[service] [task]"
---

# Python Development Skill

## When to Use

- Adding new features to Django microservice or Flask services
- Implementing repository + service layer patterns
- Writing or fixing Celery tasks and RabbitMQ event handlers
- Writing pytest tests with Factory Boy
- Django or Alembic database migrations
- Debugging Python service issues

## Service Quick Reference

| Service | Framework | Location | Migration tool |
|---------|-----------|----------|----------------|
| microservice | Django 1.8 | `curama/microservice/` | Django migrations |
| calendar | Flask | `curama/calendar/` | Alembic |
| asyncticket | Flask | `curama/asyncticket/` | Alembic |
| seminar | Flask | `curama/seminar/` | Alembic |
| sisyphus | Celery | `curama/sisyphus/` | — |
| mailmit | Celery | `curama/mailmit/` | — |

## Implementation Workflow

### Adding a feature to the Django microservice

1. **Domain first** — identify which app the feature belongs to (`apps/<domain>/`)
2. **Model** — update `models.py` if new fields/tables needed, then `makemigrations` + review SQL
3. **Repository** — data access in `logic/<domain>/repository.py`
4. **Logic** — business operations in `logic/<domain>/logic.py`
5. **View/API** — add endpoint in `apps/<domain>/views.py`
6. **Tests** — `logic/<domain>/tests/` with pytest + Factory Boy

### Adding a Celery task

```python
# curama/sisyphus/tasks/<domain>.py
from celery import shared_task

@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def process_reservation(self, reservation_id):
    try:
        # business logic
        pass
    except Exception as exc:
        raise self.retry(exc=exc)
```

### Adding a Flask endpoint (calendar/asyncticket/seminar)

```python
# Follow existing pattern in the service's controllers/
from flask import Blueprint, request, jsonify
from flask_injector import inject

bp = Blueprint('reservation', __name__)

@bp.route('/reservations', methods=['GET'])
@inject
def list_reservations(logic: ReservationLogic):
    data = logic.find_all()
    return jsonify(data)
```

## Key Best Practices

**Repository Pattern** — never query DB directly from logic or views:
```python
# BAD: DB access in logic layer
def get_active_stores():
    return Store.objects.filter(status='active')  # in logic.py — wrong

# GOOD: delegate to repository
class StoreLogic:
    def get_active(self):
        return self._repo.find_active()  # repository.py handles DB
```

**No raw SQL with f-strings** — always use parameterized queries:
```python
# BAD: SQL injection risk
cursor.execute(f"SELECT * FROM users WHERE email = '{email}'")

# GOOD
cursor.execute("SELECT * FROM users WHERE email = %s", [email])
```

**Celery tasks are idempotent** — always design tasks to be safely re-run:
```python
@shared_task
def sync_store_data(store_id):
    store = Store.objects.get(id=store_id)
    if store.sync_status == 'done':
        return  # idempotency guard
    # ... do work
```

**Factory Boy in tests** — never create model instances directly:
```python
# BAD
user = User.objects.create(email='test@test.com', ...)

# GOOD
user = UserFactory()
user = UserFactory(email='custom@test.com')  # override specific fields
```

## Testing Approach

Run tests with `PYTHONPATH` set:

```bash
cd curama/microservice/
PYTHONPATH=$PWD pytest tests/test_reservation.py -v
PYTHONPATH=$PWD pytest --cov ./ --cov-config .coveragerc
```

Use markers to control DB usage:
```bash
pytest -m unittest        # fast, no DB
pytest -m integrationtest # uses DB
```

Structure new test files as:
```python
import pytest
from apps.user.tests.factories import UserFactory

class TestReservationLogic:
    @pytest.mark.integrationtest
    def test_create_reservation(self):
        user = UserFactory()
        # ...

    @pytest.mark.unittest
    def test_calculate_price(self):
        # no DB needed
        assert calculate_price(100, 0.1) == 110
```
