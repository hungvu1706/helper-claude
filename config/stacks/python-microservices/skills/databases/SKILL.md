---
name: ck:databases-python
description: PostgreSQL, Django ORM, SQLAlchemy/Aldjemy, Alembic migrations, Redis caching, and Celery task patterns for Python microservices.
license: MIT
version: 1.0.0
argument-hint: "[task]"
---

# Databases Skill (Python Microservices)

## When to Use

- Writing or reviewing database queries (Django ORM, SQLAlchemy)
- Creating Django or Alembic migrations
- Designing schemas for new domain objects
- Redis caching strategy
- Debugging slow queries or data inconsistencies

## PostgreSQL Setup

Master-replica config — reads can go to replica, writes always to master:

```python
# settings: DATABASE_ROUTERS configured to route reads to replica
# Always use explicit .using('default') for writes if needed
Store.objects.using('default').create(...)  # force master
Store.objects.all()  # may use replica
```

## Django ORM Patterns

### Avoid N+1 — always eager load:

```python
# BAD: 1 query for reservations + N queries for users
reservations = Reservation.objects.all()
for r in reservations:
    print(r.user.name)

# GOOD: 2 queries total
reservations = Reservation.objects.select_related('user', 'store').all()

# GOOD: many-to-many or reverse FK
reservations = Reservation.objects.prefetch_related('tags', 'bills').all()
```

### QuerySet chaining — build queries incrementally:

```python
def find_active_for_user(self, user_id, status=None):
    qs = Reservation.objects.filter(user_id=user_id, deleted=False)
    if status:
        qs = qs.filter(status=status)
    return qs.select_related('store').order_by('-created_at')
```

### Bulk operations — avoid loops with individual saves:

```python
# BAD: N queries
for item in items:
    item.status = 'processed'
    item.save()

# GOOD: 1 query
Reservation.objects.filter(id__in=ids).update(status='processed')

# GOOD: bulk create
Reservation.objects.bulk_create([
    Reservation(user=u, store=s) for u, s in pairs
])
```

### Transactions — always wrap multi-table writes:

```python
from django.db import transaction

@transaction.atomic
def confirm_reservation(reservation_id):
    reservation = Reservation.objects.select_for_update().get(id=reservation_id)
    reservation.status = 'confirmed'
    reservation.save()
    Bill.objects.create(reservation=reservation, amount=reservation.price)
    publish_event('reservation.confirmed', reservation_id)
```

## Django Migrations

```bash
# Create migration
cd curama/microservice/
python manage.py makemigrations <app_name> --name=add_status_to_reservations

# Review the generated file in apps/<app>/migrations/ before applying!

# Apply
python manage.py migrate

# Check pending
python manage.py showmigrations
```

**Migration review checklist:**
- Column types match model field definitions
- `null=True` / `default` set for existing rows on new columns
- Indexes created for FK and frequently filtered columns
- No data migrations mixed with schema migrations (split them)

## Alembic (Flask services: calendar, asyncticket, seminar)

```bash
# Generate migration
cd curama/calendar/
alembic -c settings/alembic.ini revision --autogenerate -m "add_available_slots"

# Always review the generated file in alembic/versions/ before applying

# Apply
alembic -c settings/alembic.ini upgrade head

# Rollback one version
alembic -c settings/alembic.ini downgrade -1

# Check current version
alembic -c settings/alembic.ini current
```

### Alembic model example (Flask + SQLAlchemy):

```python
from sqlalchemy import Column, Integer, String, DateTime, ForeignKey
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class Slot(Base):
    __tablename__ = 'slots'
    id = Column(Integer, primary_key=True)
    store_id = Column(Integer, ForeignKey('stores.id'), nullable=False, index=True)
    start_at = Column(DateTime, nullable=False)
    status = Column(String(20), nullable=False, default='available')
```

## Aldjemy — SQLAlchemy on top of Django ORM

```python
# Access SQLAlchemy model from Django model
from curama.microservice.apps.user.models import User

sa_user = User.sa  # SQLAlchemy mapped class
session = get_session()

# Use for complex analytical queries
result = session.query(sa_user).filter(
    sa_user.c.created_at > cutoff_date
).count()
```

## Redis Caching

### Pattern — cache-aside (read-through):

```python
def get_store(store_id):
    key = f'store:{store_id}'
    cached = cache.get(key)
    if cached is not None:
        return cached
    store = Store.objects.get(id=store_id)
    cache.set(key, serialize(store), timeout=3600)
    return store

def update_store(store_id, data):
    store = Store.objects.get(id=store_id)
    store.update(**data)
    cache.delete(f'store:{store_id}')  # always invalidate on write
    return store
```

### Redis instance selection:

| Instance | Purpose | Use for |
|----------|---------|---------|
| `auth` | Sessions / authentication | User session tokens |
| `cache` | Application data | Domain object caching |
| `tracker` | Analytics | Event counting, tracking |

```python
from curama.framework.cache import get_cache

auth_cache = get_cache('auth')
app_cache = get_cache('cache')
tracker_cache = get_cache('tracker')
```

## Debugging Queries

```bash
# Slow query analysis
psql -U $DB_USER -d $DB_NAME -c "EXPLAIN ANALYZE SELECT * FROM reservations WHERE user_id = 123;"

# Check missing indexes
psql -U $DB_USER -d $DB_NAME -c "
  SELECT schemaname, tablename, attname, n_distinct, correlation
  FROM pg_stats WHERE tablename = 'reservations';
"

# Django: print all queries in shell
from django.db import connection
# ... run code ...
print(connection.queries)  # list of all SQL executed

# Redis: inspect key
redis-cli -h $REDIS_HOST GET "cache:store:123"
redis-cli -h $REDIS_HOST TTL "cache:store:123"
```

## Schema Design Rules

- All tables have `id` (auto-increment PK), `created_at`, `updated_at`
- Soft delete: add `deleted_at` column instead of hard delete when history matters
- FK columns named `<table>_id` with an index
- Status columns: use string (`VARCHAR`) with a fixed set of values — not integers
- No cross-service FKs — reference by ID only, fetch via service call
