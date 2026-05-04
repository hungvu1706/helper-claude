# Python Microservices Stack Rules

## Stack

- **Core Framework**: Django 1.8 (microservice), Flask 0.12 (calendar, asyncticket, seminar)
- **ORM**: Django ORM + Aldjemy (SQLAlchemy compatibility layer) for Django; SQLAlchemy for Flask
- **Migrations**: Django migrations (microservice), Alembic (Flask services)
- **Database**: PostgreSQL (master-replica setup)
- **Cache**: Redis (auth, cache, tracker instances)
- **Queue**: Celery 3.x + RabbitMQ (kombu)
- **Testing**: pytest, pytest-django, Factory Boy
- **Serialization**: marshmallow, bpmappers (Django), colander (Flask)
- **Dependency Injection**: Flask-Injector (Flask services)
- **Batch**: Apache Airflow (batchserver/)

## Git

- **Base branch:** `master`
- **Branch naming:** `feature/{ticket}-{slug}`, `fix/{ticket}-{slug}`, `hotfix/{ticket}-{slug}`
- **Hotfix flow:** Branch from `master` → PR directly to `master`

## Commands

```bash
# Dependencies
./pipInstall.sh                          # Install all Python deps

# Testing
cd curama/microservice/
PYTHONPATH=$PWD pytest --cov ./ --cov-config .coveragerc

cd curama/calendar/
PYTHONPATH=$PWD pytest --cov ./ --cov-config .coveragerc

cd curama/contracts/
PYTHONPATH=$PWD pytest --cov ./ --cov-config .coveragerc

# Django migrations (microservice)
cd curama/microservice/
python manage.py makemigrations <app_name>
python manage.py migrate

# Alembic migrations (Flask services: calendar, asyncticket, seminar)
cd curama/calendar/
alembic -c settings/alembic.ini revision --autogenerate -m "description"
alembic -c settings/alembic.ini upgrade head

cd curama/seminar/
alembic -c test_alembic.ini upgrade head

# Frontend (curama-frontend/)
cd curama-frontend/
npm test               # Jest tests
npm run lint           # ESLint
grunt concurrent:dev   # Dev server with live reload
```

## Architecture

### Service Structure

```
curama/
├── microservice/          # Core Django monolith
│   ├── apps/              # Django apps per domain (user, store, billing, reserve…)
│   ├── logic/             # Business logic layer
│   │   ├── <domain>/logic.py        # Business operations
│   │   └── <domain>/repository.py   # Data access abstraction
│   └── models.py          # Django ORM models
├── calendar/              # Flask scheduling service
├── asyncticket/           # Flask support ticket service
├── seminar/               # Flask event management
├── sisyphus/              # Celery background tasks
├── mailmit/               # Celery email processing
├── framework/             # Shared Flask framework (msapp/)
└── contracts/             # Service interface definitions
```

### Key Patterns

**Repository Pattern** — data access in `logic/<domain>/repository.py`:
```python
class ReservationRepository:
    def find_by_user(self, user_id):
        return Reservation.objects.filter(user_id=user_id).select_related('store')

    def find_active(self):
        return Reservation.objects.filter(status='active')
```

**Service Layer** — business logic in `logic/<domain>/logic.py`:
```python
class ReservationLogic:
    def __init__(self, repository, notification_service):
        self._repo = repository
        self._notif = notification_service

    def cancel(self, reservation_id, reason):
        reservation = self._repo.find_by_id(reservation_id)
        reservation.cancel(reason)
        reservation.save()
        self._notif.send_cancellation(reservation)
```

**Domain Boundaries** — keep business logic per domain isolated. No cross-domain direct DB access — use service calls or RabbitMQ events.

**Flask Dependency Injection** — use Flask-Injector:
```python
class ReservationModule(Module):
    def configure(self, binder):
        binder.bind(ReservationRepository, to=ReservationRepository)
        binder.bind(ReservationLogic, to=ReservationLogic)
```

## Testing

### pytest Markers

```python
# unittest: no DB access needed
@pytest.mark.unittest
def test_logic():
    ...

# integrationtest: uses database
@pytest.mark.integrationtest
def test_repository():
    ...
```

### Factory Boy — always use factories, never raw model construction:

```python
import factory
from curama.apps.user.models import User

class UserFactory(factory.DjangoModelFactory):
    class Meta:
        model = User
    email = factory.Sequence(lambda n: f'user{n}@example.com')
    name = factory.Faker('name')
    status = 'active'
```

### Test structure:

```python
class TestReservationLogic:
    @pytest.fixture
    def user(self):
        return UserFactory()

    @pytest.fixture
    def reservation(self, user):
        return ReservationFactory(user=user)

    @pytest.mark.integrationtest
    def test_cancel_updates_status(self, reservation):
        logic = ReservationLogic(ReservationRepository(), NotificationService())
        logic.cancel(reservation.id, 'user_request')
        reservation.refresh_from_db()
        assert reservation.status == 'cancelled'
```

### Coverage targets:

- Logic layer (business operations): > 70%
- Repository layer: > 60%
- API endpoints: > 50%

## Database Patterns

### Django ORM — avoid N+1 queries:

```python
# BAD: N+1
reservations = Reservation.objects.all()
for r in reservations:
    print(r.user.name)  # N queries

# GOOD: eager load
reservations = Reservation.objects.select_related('user').all()
```

### Aldjemy — use SQLAlchemy queries when Django ORM is not enough:

```python
from aldjemy.core import get_engine
sa_model = User.sa  # SQLAlchemy model auto-generated by aldjemy
```

### Transactions — wrap multi-table writes:

```python
from django.db import transaction

@transaction.atomic
def create_reservation_with_billing(user, service, amount):
    reservation = Reservation.objects.create(user=user, service=service)
    Bill.objects.create(reservation=reservation, amount=amount)
    return reservation
```

### Alembic migrations (Flask services):

```python
# Always review generated migration before applying
alembic -c settings/alembic.ini revision --autogenerate -m "add_status_to_reservations"
# Edit the generated file, then:
alembic -c settings/alembic.ini upgrade head
```

## Celery / Async Patterns

### Task definition:

```python
from celery import shared_task

@shared_task(bind=True, max_retries=3)
def send_reservation_email(self, reservation_id):
    try:
        reservation = Reservation.objects.get(id=reservation_id)
        send_email(reservation)
    except Exception as exc:
        raise self.retry(exc=exc, countdown=60)
```

### Dispatch tasks — always use `.delay()` or `.apply_async()`:

```python
# After reservation saved
send_reservation_email.delay(reservation.id)

# With delay
send_reminder.apply_async(args=[user_id], countdown=3600)
```

### RabbitMQ events — publish domain events:

```python
from kombu import Connection, Exchange

def publish_reservation_created(reservation_id):
    with Connection(settings.BROKER_URL) as conn:
        exchange = Exchange('reservations', type='topic')
        producer = conn.Producer()
        producer.publish(
            {'reservation_id': reservation_id, 'event': 'created'},
            exchange=exchange,
            routing_key='reservation.created',
        )
```

## Redis Caching

### Use service-specific Redis instance:

```python
from curama.framework.cache import get_cache

cache = get_cache('cache')  # or 'auth', 'tracker'
cache.set('key', value, timeout=3600)
value = cache.get('key')
```

### Always invalidate after writes:

```python
@transaction.atomic
def update_store(store_id, data):
    store = Store.objects.get(id=store_id)
    store.update(**data)
    cache.delete(f'store:{store_id}')  # invalidate after write
    return store
```

## Code Review Checklist

| Area | Check |
| --- | --- |
| Structure | Repository pattern + Service layer separation |
| Queries | No N+1 — use `select_related` / `prefetch_related` |
| Transactions | Multi-table writes wrapped in `@transaction.atomic` |
| Celery | Tasks retry on failure, use `.delay()` not direct call |
| Cache | Invalidated after write operations |
| Testing | Factory Boy used, not raw model creation |
| Naming | snake_case (Python), kebab-case (files), snake_case (DB columns) |
| Security | No hardcoded secrets, parameterized queries, no raw SQL with f-strings |
| Migrations | Django: `makemigrations` reviewed before `migrate`; Alembic: generated file reviewed |
| Domain | No cross-domain direct DB access — use service layer or events |
| File size | Under 500 lines — split large files by domain |

## Debug Patterns

**Common root causes by symptom:**

| Symptom | Likely cause |
| --- | --- |
| Slow query | N+1 — missing `select_related` / `prefetch_related` |
| Stale data after write | Cache not invalidated |
| Task not executing | Celery worker not running or wrong queue routing |
| Migration conflict | Two migrations with same parent — run `makemigrations --merge` |
| Flask 500 on startup | DI binding missing in Module — check `configure()` |
| Import error | `PYTHONPATH` not set — prefix with `PYTHONPATH=$PWD` |
| IntegrityError in tests | Missing `@transaction.atomic` or wrong DB fixture cleanup |

**Investigation tools:**

```bash
# PostgreSQL — inspect record
psql -U $DB_USER -d $DB_NAME -c "SELECT * FROM reservations WHERE id = 123;"

# Redis — inspect cache
redis-cli -h $REDIS_HOST GET "cache:key"

# Celery — inspect active tasks
celery -A curama inspect active

# Django shell — debug logic
cd curama/microservice/
python manage.py shell
```
