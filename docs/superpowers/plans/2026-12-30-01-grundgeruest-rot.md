# Grundgerüst Rot (Django-Basis) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ein lokal per Docker Compose lauffähiges Django-Referenzprojekt („Rot“) mit PostgreSQL, Umgebungsmarkierung, Health-Endpunkt, Anmeldung inklusive MFA-Pflicht für Staff, Audit-Protokoll, Soft-Delete, Routing-Regeln für Blau/Grün und einer kleinen Demo-Domäne samt HTMX-Oberfläche, abgesichert durch pytest, Ruff, mypy und GitHub-Actions-CI.

**Architecture:** Django 5.2 LTS als Monolith im Projektverzeichnis `src/gbf` (Apps `core`, `accounts`, `audit`, `routing`, `demo`), PostgreSQL als einzige Datenbank, django-allauth für Anmeldung/MFA, HTMX + Bootstrap für die Oberfläche. Geschäftslogik liegt ausschließlich in Service-Funktionen, die Rechte prüfen und Audit-Einträge schreiben; Views sind dünne Adapter. Jede Datenbank trägt eine Umgebungsmarkierung (`red`/`test`/`prod`), die Schutzwerkzeuge später zwingend prüfen.

**Tech Stack:** Python 3.13, Django 5.2 LTS, PostgreSQL 18, django-allauth 65.x (`[socialaccount,mfa]`), HTMX 2.0.4, Bootstrap 5.3.3 (lokal eingebunden), pytest/pytest-django/factory_boy, Ruff, mypy + django-stubs, uv, Docker Compose.

**Spec:** `docs/superpowers/specs/2026-12-30-rahmenwerk-design.md`

## Global Constraints

- Python 3.13 (`requires-python = ">=3.13,<3.14"`); Django `>=5.2,<5.3`; django-allauth `>=65,<66` mit Extras `socialaccount,mfa`; PostgreSQL-Image `postgres:18-alpine`; HTMX `2.0.4`; Bootstrap `5.3.3` – alle Frontend-Dateien lokal unter `src/gbf/static/vendor/`, kein CDN.
- Projektverzeichnis ist `src/gbf` (Django-Projektwurzel); Settings-Module `config.settings.base|red|test` (später `prod`), Standardmodul in `manage.py` ist `config.settings.red`.
- Umgebungen exakt `red`, `test`, `prod` (`GBF_ENV`); Farben exakt `blue`, `green`; Health-Antwort enthält exakt die Schlüssel `status`, `database`, `environment`, `color`, `release`.
- Datenbank-Konfiguration nur über Umgebungsvariablen `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`; Standardwerte `gbf`, `gbf`, `gbf`, `localhost`, `5432`.
- Keine echten Kundendaten in Rot oder Tests – ausschließlich synthetische Daten. Keine Secrets im Repository.
- Oberflächentexte auf Deutsch; Code-Bezeichner auf Englisch. Zeitzone `Europe/Berlin`, Sprache `de`, `USE_TZ = True`.
- Geschäftslogik nur in Service-Funktionen (`services.py`); Rechteprüfung (`has_perm`) in der Service-Schicht; sichtbare Views sind dünne Adapter und liefern bei fehlender Berechtigung 403.
- Geschäftsobjekte werden nur soft-gelöscht (`deleted_at`/`deleted_by`), nie physisch gelöscht. Das Audit-Protokoll ist append-only.
- Tests zuerst (Rot → Grün), jede Aufgabe endet mit Commit. `ruff check .`, `ruff format --check .`, `mypy` (über `src/gbf`, ohne Migrationen) und `pytest` müssen grün sein.
- Admin-Anmeldung läuft über django-allauth (`admin.site.login` mit `login_required` umhüllt); Staff-Konten ohne eingerichtete MFA werden auf `/accounts/2fa/` umgeleitet, ausgenommen `/accounts/`, `/static/`, `/media/`, `/healthz`, `/admin/logout/`.
- Paketverwaltung mit `uv`; Paket ist nicht installierbar (`[tool.uv] package = false`), Tests finden den Code über `pythonpath = ["src/gbf"]`.

## Review Focus

Diese fünf Fehlerklassen sind wahrscheinlich und werden in den genannten Aufgaben durch Tests festgenagelt:

1. **XSS in Freitextfeldern:** Titel/Beschreibung mit `<script>…` müssen in Liste und Partials HTML-escaped erscheinen (Task 6).
2. **CSRF auf schreibenden Endpunkten:** POST auf Anlegen/Ändern/Löschen ohne Token muss mit 403 abgelehnt werden (Task 6).
3. **Soft-gelöschte Aufgaben:** Bearbeiten/Löschen per URL muss 404 liefern, `update_task` muss ablehnen, Listen dürfen sie nicht zeigen (Task 5, Task 6).
4. **Routing-Grenzfälle:** Keine Farbe bereit oder gewählte Farbe nicht bereit – `resolve_color` darf nie abstürzen, sondern fällt auf die andere bereite Farbe zurück oder liefert `None` (Task 4).
5. **Staff ohne MFA:** Direkter Aufruf von `/admin/` leitet auf `/accounts/2fa/` um; `/accounts/…` und `/healthz` bleiben erreichbar, damit keine Umleitungsschleife entsteht (Task 2).

---

### Task 1: Projektgerüst, Umgebungsmarkierung und Health-Endpunkt

**Files:**
- Create: `pyproject.toml`, `.python-version`
- Create: `deploy/compose.red.yml` (zunächst nur Dienst `db`)
- Create: `src/gbf/manage.py`, `src/gbf/config/__init__.py`, `src/gbf/config/env.py`, `src/gbf/config/settings/__init__.py`, `src/gbf/config/settings/base.py`, `src/gbf/config/settings/red.py`, `src/gbf/config/settings/test.py`, `src/gbf/config/urls.py`, `src/gbf/config/asgi.py`, `src/gbf/config/wsgi.py`
- Create: `src/gbf/core/__init__.py`, `src/gbf/core/apps.py`, `src/gbf/core/models.py`, `src/gbf/core/views.py`, `src/gbf/core/urls.py`, `src/gbf/core/migrations/__init__.py`, `src/gbf/core/management/__init__.py`, `src/gbf/core/management/commands/__init__.py`, `src/gbf/core/management/commands/ensure_environment.py`
- Test: `tests/conftest.py`, `tests/core/test_environment.py`, `tests/core/test_health.py`

**Interfaces:**
- Produces: `config.env.env_str(name: str, default: str | None = None) -> str`, `env_bool(name: str, default: bool = False) -> bool`, `env_list(name: str, default: Sequence[str] = ()) -> list[str]` (fehlender Wert ohne Default wirft `django.core.exceptions.ImproperlyConfigured`).
- Produces: `core.models.EnvironmentName` (`RED="red"`, `TEST="test"`, `PROD="prod"`), `EnvironmentMarker(id: SmallInt PK = 1, name)`, `get_environment() -> str`, `assert_environment(expected: str) -> None`, Ausnahmen `EnvironmentNotConfigured(RuntimeError)`, `EnvironmentMismatch(RuntimeError)`.
- Produces: Settings `GBF_ENV`, `GBF_COLOR` (Default `""`), `GBF_RELEASE` (Default `"dev"`).
- Produces: Management-Kommando `ensure_environment` (liest `settings.GBF_ENV`, legt Markierung an oder prüft sie; `CommandError` bei ungültigem Wert oder abweichender Markierung).
- Produces: Route `GET /healthz` (Name `healthz`), JSON wie in den Tests.

- [ ] **Step 1: Projektdateien und Konfiguration anlegen**

`pyproject.toml` mit diesen Festlegungen (Rest nach uv-Konvention):

```toml
[project]
name = "gbf"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = [
  "Django>=5.2,<5.3",
  "psycopg[binary]>=3.2,<4",
  "django-allauth[socialaccount,mfa]>=65,<66",
]

[dependency-groups]
dev = [
  "pytest>=8",
  "pytest-django>=4.9",
  "factory_boy>=3.3",
  "ruff>=0.9",
  "mypy>=1.14",
  "django-stubs[compatible-mypy]>=5.1",
]

[tool.uv]
package = false

[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings.test"
pythonpath = ["src/gbf"]
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py313"
extend-exclude = ["src/gbf/static/vendor", "src/gbf/**/migrations"]

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "DJ"]

[tool.ruff.lint.per-file-ignores]
"src/gbf/config/settings/*.py" = ["F403", "F405"]

[tool.mypy]
python_version = "3.13"
plugins = ["mypy_django_plugin.main"]
mypy_path = "src/gbf"
files = ["src/gbf"]
exclude = ["migrations/"]
disallow_untyped_defs = true
check_untyped_defs = true
ignore_missing_imports = true
warn_unused_ignores = true

[tool.django-stubs]
django_settings_module = "config.settings.test"
```

`.python-version` enthält `3.13`.

`src/gbf/manage.py`: `os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.red")`, dann `execute_from_command_line(sys.argv)`.

`src/gbf/config/settings/base.py` (Auszug der Pflichtwerte):

```python
PROJECT_DIR = Path(__file__).resolve().parents[2]   # src/gbf
REPO_ROOT = PROJECT_DIR.parents[1]
SECRET_KEY = env_str("SECRET_KEY", "insecure-red-secret-key")
DEBUG = False
ALLOWED_HOSTS = env_list("ALLOWED_HOSTS", ["localhost", "127.0.0.1"])
GBF_ENV = env_str("GBF_ENV")            # rot/test/prod, von red.py/test.py gesetzt
GBF_COLOR = env_str("GBF_COLOR", "")
GBF_RELEASE = env_str("GBF_RELEASE", "dev")
INSTALLED_APPS = [
  "django.contrib.admin", "django.contrib.auth", "django.contrib.contenttypes",
  "django.contrib.sessions", "django.contrib.messages", "django.contrib.staticfiles",
  "core",
]
MIDDLEWARE = [
  "django.middleware.security.SecurityMiddleware",
  "django.contrib.sessions.middleware.SessionMiddleware",
  "django.middleware.common.CommonMiddleware",
  "django.middleware.csrf.CsrfViewMiddleware",
  "django.contrib.auth.middleware.AuthenticationMiddleware",
  "django.contrib.messages.middleware.MessageMiddleware",
  "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
ROOT_URLCONF = "config.urls"
TEMPLATES = [{
  "BACKEND": "django.template.backends.django.DjangoTemplates",
  "DIRS": [PROJECT_DIR / "templates"],
  "APP_DIRS": True,
  "OPTIONS": {"context_processors": [
    "django.template.context_processors.request",
    "django.contrib.auth.context_processors.auth",
    "django.contrib.messages.context_processors.messages",
  ]},
}]
WSGI_APPLICATION = "config.wsgi.application"
DATABASES = {"default": {
  "ENGINE": "django.db.backends.postgresql",
  "NAME": env_str("POSTGRES_DB", "gbf"),
  "USER": env_str("POSTGRES_USER", "gbf"),
  "PASSWORD": env_str("POSTGRES_PASSWORD", "gbf"),
  "HOST": env_str("POSTGRES_HOST", "localhost"),
  "PORT": env_str("POSTGRES_PORT", "5432"),
}}
AUTH_PASSWORD_VALIDATORS = [
  {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
  {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator"},
  {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
  {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]
LANGUAGE_CODE = "de"
TIME_ZONE = "Europe/Berlin"
USE_I18N = True
USE_TZ = True
STATIC_URL = "static/"
EMAIL_BACKEND = env_str("EMAIL_BACKEND", "django.core.mail.backends.console.EmailBackend")
DEFAULT_FROM_EMAIL = env_str("DEFAULT_FROM_EMAIL", "webmaster@localhost")
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

`red.py`: setzt vor dem Import von `base` `os.environ.setdefault("GBF_ENV", "red")`, danach `from .base import *`, dann `DEBUG = True`.

`test.py`: setzt vor dem Import von `base` `os.environ["GBF_ENV"] = "test"`, danach `from .base import *`, dann `DEBUG = False`, `PASSWORD_HASHERS = ["django.contrib.auth.hashers.MD5PasswordHasher"]`, `ALLOWED_HOSTS = ["testserver", "localhost", "127.0.0.1"]`.

`src/gbf/config/urls.py`: `path("admin/", admin.site.urls)`, `path("", include("core.urls"))`.
`core/urls.py`: `app_name = "core"`, `path("healthz", views.healthz, name="healthz")`.

`deploy/compose.red.yml` (wird in Task 7 um `web` erweitert):

```yaml
services:
  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: gbf
      POSTGRES_USER: gbf
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-gbf}
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pgdata_red:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U gbf -d gbf"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata_red:
```

- [ ] **Step 2: Fehlschlagende Tests schreiben**

`tests/conftest.py`:

```python
import pytest

from core.models import EnvironmentMarker


@pytest.fixture(autouse=True)
def environment_marker(db):
    EnvironmentMarker.objects.update_or_create(pk=1, defaults={"name": "test"})
```

`tests/core/test_environment.py`:

```python
import pytest
from django.core.management import call_command
from django.core.management.base import CommandError
from django.db import IntegrityError, transaction

from core.models import (
    EnvironmentMarker,
    EnvironmentMismatch,
    EnvironmentNotConfigured,
    assert_environment,
    get_environment,
)


def test_get_environment_reads_marker():
    assert get_environment() == "test"


def test_get_environment_without_marker_raises():
    EnvironmentMarker.objects.all().delete()
    with pytest.raises(EnvironmentNotConfigured):
        get_environment()


def test_assert_environment_accepts_match_and_rejects_other():
    assert_environment("test")
    with pytest.raises(EnvironmentMismatch):
        assert_environment("prod")


def test_marker_is_singleton():
    with pytest.raises(IntegrityError):
        with transaction.atomic():
            EnvironmentMarker.objects.create(id=2, name="red")


def test_ensure_environment_sets_marker_from_settings(settings):
    settings.GBF_ENV = "red"
    call_command("ensure_environment")
    assert get_environment() == "red"


def test_ensure_environment_refuses_mismatch(settings):
    settings.GBF_ENV = "prod"
    with pytest.raises(CommandError):
        call_command("ensure_environment")
    assert get_environment() == "test"
```

`tests/core/test_health.py`:

```python
from django.test import override_settings

from core.models import EnvironmentMarker


@override_settings(GBF_COLOR="blue", GBF_RELEASE="v1.2.3")
def test_healthz_ok(client):
    response = client.get("/healthz")
    assert response.status_code == 200
    assert response.json() == {
        "status": "ok",
        "database": "ok",
        "environment": "test",
        "color": "blue",
        "release": "v1.2.3",
    }


def test_healthz_returns_503_without_environment_marker(client):
    EnvironmentMarker.objects.all().delete()
    response = client.get("/healthz")
    assert response.status_code == 503
    assert response.json()["status"] == "error"
```

- [ ] **Step 3: Tests fehlschlagen lassen**

Run: `docker compose -f deploy/compose.red.yml up -d db`, dann `uv sync`, dann `uv run pytest tests/core -v`
Expected: FAIL (Importfehler `core.models` bzw. fehlende Tabellen/Views).

- [ ] **Step 4: Implementierung**

`core/models.py`: `EnvironmentName(TextChoices)`, Ausnahmen, `EnvironmentMarker` mit `id = PositiveSmallIntegerField(primary_key=True, default=1, editable=False)` und `CheckConstraint(condition=Q(id=1), name="core_environment_singleton")`; `get_environment()` liest `EnvironmentMarker.objects.filter(pk=1).first()` und wirft `EnvironmentNotConfigured("no environment marker")` wenn `None`, sonst `marker.name`; `assert_environment(expected)` wirft `EnvironmentMismatch(f"expected {expected}, database is {actual}")`.

`core/management/commands/ensure_environment.py`: `env = settings.GBF_ENV`; wenn `env` nicht in `{"red", "test", "prod"}` → `CommandError`; vorhandene Markierung: wenn Name abweicht → `CommandError`, sonst unverändert; sonst `EnvironmentMarker.objects.create(pk=1, name=env)`; Ausgabe `environment=<env>`.

`core/views.py::healthz(request: HttpRequest) -> JsonResponse`: führe `SELECT 1` über `django.db.connection.cursor()` aus und lese `get_environment()`; bei jeder Exception `JsonResponse({... "status": "error", "database": "error", "environment": None ...}, status=503)`; sonst 200 mit den fünf Schlüsseln aus dem Test.

Migration erzeugen: `uv run python src/gbf/manage.py makemigrations core` (Setting `config.settings.red` benötigt gesetztes `GBF_ENV` nicht, da `red.py` `red` setzt; Migration nutzt keine DB-Verbindung).

- [ ] **Step 5: Tests grün laufen lassen**

Run: `uv run pytest tests/core -v`
Expected: PASS (8 Tests).

- [ ] **Step 6: Commit**

```bash
git add pyproject.toml uv.lock .python-version deploy/compose.red.yml src/gbf tests
git commit -m "Grundgeruest: Django-Projekt, Umgebungsmarkierung und Health-Endpunkt"
```

---

### Task 2: Benutzer, Anmeldung und MFA-Pflicht für Staff

**Files:**
- Modify: `src/gbf/config/settings/base.py`, `src/gbf/config/urls.py`
- Create: `src/gbf/accounts/__init__.py`, `apps.py`, `models.py`, `mfa.py`, `middleware.py`, `admin.py`, `migrations/__init__.py`
- Test: `tests/accounts/test_models.py`, `tests/accounts/test_auth_pages.py`, `tests/accounts/test_staff_mfa.py`

**Interfaces:**
- Consumes: `config.settings.base`, `core` (nichts direkt).
- Produces: `accounts.models.User` (E-Mail-Login, `USERNAME_FIELD = "email"`, E-Mail eindeutig, `create_user(email, password=None, **extra_fields)`, `create_superuser(email, password=None, **extra_fields)`), `accounts.mfa.user_has_mfa(user) -> bool` (Hülle um `allauth.mfa.utils.user_has_mfa`), `accounts.middleware.StaffMFAEnforcementMiddleware`.
- Produces: allauth-Routen unter `/accounts/` (Login, Signup, MFA-Verwaltung `/accounts/2fa/`); Admin-Login umgeleitet auf allauth; Settings `ACCOUNT_*`, `MFA_*`, `SOCIALACCOUNT_PROVIDERS`, `AUTH_USER_MODEL = "accounts.User"`.

- [ ] **Step 1: Fehlschlagende Tests schreiben**

`tests/accounts/test_models.py`:

```python
import pytest
from django.contrib.auth import get_user_model
from django.db import IntegrityError, transaction


def test_create_user_uses_email_as_login():
    User = get_user_model()
    user = User.objects.create_user(email="a@example.com", password="pw")
    assert user.email == "a@example.com"
    assert user.check_password("pw")
    assert User.USERNAME_FIELD == "email"
    assert user.has_usable_password()


def test_create_superuser_sets_flags():
    User = get_user_model()
    admin = User.objects.create_superuser(email="admin@example.com", password="pw")
    assert admin.is_staff and admin.is_superuser


def test_email_must_be_unique():
    User = get_user_model()
    User.objects.create_user(email="a@example.com", password="pw")
    with pytest.raises(IntegrityError):
        with transaction.atomic():
            User.objects.create_user(email="a@example.com", password="pw")
```

`tests/accounts/test_auth_pages.py`:

```python
def test_login_and_signup_pages_render(client):
    assert client.get("/accounts/login/").status_code == 200
    assert client.get("/accounts/signup/").status_code == 200


def test_admin_requires_allauth_login(client):
    response = client.get("/admin/")
    assert response.status_code == 302
    assert response["Location"].startswith("/accounts/login/")
```

`tests/accounts/test_staff_mfa.py`:

```python
import accounts.middleware as mw


def _login(client, django_user_model, *, email, is_staff=False):
    user = django_user_model.objects.create_user(email=email, password="pw", is_staff=is_staff)
    client.force_login(user)
    return user


def test_staff_without_mfa_is_redirected_to_mfa_setup(client, django_user_model, monkeypatch):
    monkeypatch.setattr(mw, "user_has_mfa", lambda user: False)
    _login(client, django_user_model, email="staff@example.com", is_staff=True)
    response = client.get("/admin/")
    assert response.status_code == 302
    assert response["Location"].startswith("/accounts/2fa/")


def test_staff_with_mfa_can_open_admin(client, django_user_model, monkeypatch):
    monkeypatch.setattr(mw, "user_has_mfa", lambda user: True)
    _login(client, django_user_model, email="staff@example.com", is_staff=True)
    assert client.get("/admin/").status_code == 200


def test_non_staff_is_not_redirected(client, django_user_model, monkeypatch):
    monkeypatch.setattr(mw, "user_has_mfa", lambda user: False)
    _login(client, django_user_model, email="user@example.com")
    assert client.get("/healthz").status_code == 200


def test_accounts_and_health_stay_reachable_without_mfa(client, django_user_model, monkeypatch):
    monkeypatch.setattr(mw, "user_has_mfa", lambda user: False)
    _login(client, django_user_model, email="staff@example.com", is_staff=True)
    assert client.get("/accounts/login/").status_code == 200
    assert client.get("/healthz").status_code == 200
```

- [ ] **Step 2: Tests fehlschlagen lassen**

Run: `uv run pytest tests/accounts -v`
Expected: FAIL (`No module named 'accounts'` / Login-Seite 404).

- [ ] **Step 3: Implementierung**

`accounts/models.py`: `User(AbstractUser)` mit `username = None`, `email = models.EmailField(unique=True)`, `USERNAME_FIELD = "email"`, `REQUIRED_FIELDS: list[str] = []`, eigenem `UserManager(BaseUserManager[User])` mit `create_user(self, email: str, password: str | None = None, **extra_fields: Any) -> User` (E-Mail normalisieren via `self.normalize_email`, `set_password`, `save(using=self._db)`) und `create_superuser(...)` (setzt `is_staff=True`, `is_superuser=True`).

`accounts/mfa.py`:

```python
from django.contrib.auth.models import AbstractBaseUser
from allauth.mfa.utils import user_has_mfa as _allauth_user_has_mfa


def user_has_mfa(user: AbstractBaseUser) -> bool:
    return bool(user.is_authenticated and _allauth_user_has_mfa(user))
```

`accounts/middleware.py`: `from accounts.mfa import user_has_mfa` (damit Tests `mw.user_has_mfa` patchen können). `StaffMFAEnforcementMiddleware.__call__(self, request: HttpRequest) -> HttpResponse`:

- Wenn `not request.user.is_authenticated` oder `not request.user.is_staff` oder `user_has_mfa(request.user)`: weiter.
- Wenn `request.path.startswith(("/accounts/", "/static/", "/media/", "/admin/logout/"))` oder `request.path == "/healthz"`: weiter.
- Sonst `return redirect(reverse("mfa_index"))` (Name der allauth-MFA-Seite `/accounts/2fa/`; falls der Name in der installierten allauth-Version anders lautet, `reverse("mfa_index")` im Test prüfen und ggf. den tatsächlichen URL-Namen verwenden).

`config/settings/base.py` ergänzen:

```python
INSTALLED_APPS = [..., "django.contrib.sites", "allauth", "allauth.account",
                  "allauth.socialaccount", "allauth.mfa", "accounts", ...]
if env_str("GOOGLE_CLIENT_ID", ""):
    INSTALLED_APPS.append("allauth.socialaccount.providers.google")
SITE_ID = 1
AUTH_USER_MODEL = "accounts.User"
AUTHENTICATION_BACKENDS = [
    "django.contrib.auth.backends.ModelBackend",
    "allauth.account.auth_backends.AuthenticationBackend",
]
MIDDLEWARE = [..., "allauth.account.middleware.AccountMiddleware",
              "accounts.middleware.StaffMFAEnforcementMiddleware", ...]
ACCOUNT_LOGIN_METHODS = {"email"}
ACCOUNT_SIGNUP_FIELDS = ["email*", "password1*", "password2*"]
ACCOUNT_EMAIL_VERIFICATION = env_str("GBF_EMAIL_VERIFICATION", "none")
ACCOUNT_UNIQUE_EMAIL = True
LOGIN_REDIRECT_URL = "/"
ACCOUNT_LOGOUT_REDIRECT_URL = "/accounts/login/"
MFA_SUPPORTED_TYPES = ["totp", "recovery_codes", "webauthn"]
MFA_PASSKEY_LOGIN_ENABLED = True
MFA_PASSKEY_SIGNUP_ENABLED = False
if env_str("GOOGLE_CLIENT_ID", ""):
    SOCIALACCOUNT_PROVIDERS = {"google": {
        "APP": {"client_id": env_str("GOOGLE_CLIENT_ID"),
                "secret": env_str("GOOGLE_CLIENT_SECRET"),
                "key": ""},
        "SCOPE": ["profile", "email"],
    }}
else:
    SOCIALACCOUNT_PROVIDERS = {}
```

`config/urls.py`: vor `path("admin/", admin.site.urls)` die Zeile `admin.site.login = login_required(admin.site.login)` (Import `from django.contrib.auth.decorators import login_required`); `path("accounts/", include("allauth.urls"))` ergänzen.

Migration erzeugen: `uv run python src/gbf/manage.py makemigrations accounts`.

- [ ] **Step 4: Tests grün laufen lassen**

Run: `uv run pytest tests/accounts tests/core -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/gbf/config src/gbf/accounts tests/accounts
git commit -m "Anmeldung mit django-allauth, E-Mail-Login und MFA-Pflicht fuer Staff"
```

---

### Task 3: Audit-Protokoll, Anfragekontext und Serialisierung

**Files:**
- Modify: `src/gbf/config/settings/base.py` (App `audit`, Middleware `audit.middleware.AuditContextMiddleware` nach `AuthenticationMiddleware`)
- Create: `src/gbf/audit/__init__.py`, `apps.py`, `models.py`, `context.py`, `middleware.py`, `services.py`, `migrations/__init__.py`
- Test: `tests/audit/test_audit_log.py`, `tests/audit/test_context.py`

**Interfaces:**
- Consumes: `settings.AUTH_USER_MODEL` (`accounts.User`).
- Produces: `audit.models.AuditAction` (`CREATE`, `UPDATE`, `DELETE`, `RESTORE`), `AuditLog`, `AuditLogImmutable(RuntimeError)`; `audit.services.serialize_instance(instance, *, exclude: Iterable[str] = ()) -> dict[str, Any]`, `audit.services.record(*, actor, action, instance, before=None, after=None) -> AuditLog`; `audit.context.audit_scope(*, request_id: str | None = None, source: str = "system")`, `get_request_id() -> str | None`, `get_source() -> str`; `audit.middleware.AuditContextMiddleware` (setzt Request-ID als UUID-String, Quelle `"mcp"` bei Pfaden mit Präfix `/mcp`, sonst `"web"`, Antwort-Header `X-Request-ID`, Kontext wird danach zurückgesetzt).

- [ ] **Step 1: Fehlschlagende Tests schreiben**

`tests/audit/test_audit_log.py`:

```python
import json

import pytest
from django.contrib.auth import get_user_model

from audit.models import AuditAction, AuditLog, AuditLogImmutable
from audit.services import record, serialize_instance
from core.models import EnvironmentMarker


def test_serialize_instance_is_json_safe():
    user = get_user_model().objects.create_user(email="a@example.com", password="pw")
    data = serialize_instance(user, exclude={"password"})
    assert "password" not in data
    assert isinstance(data["date_joined"], str)
    json.dumps(data)


def test_record_creates_entry_with_context():
    actor = get_user_model().objects.create_user(email="a@example.com", password="pw")
    marker = EnvironmentMarker.objects.get(pk=1)
    from audit.context import audit_scope

    with audit_scope(source="web"):
        entry = record(
            actor=actor,
            action=AuditAction.UPDATE,
            instance=marker,
            before={"name": "test"},
            after={"name": "test"},
        )
    assert entry.entity_type == "core.environmentmarker"
    assert entry.entity_id == "1"
    assert entry.actor == actor
    assert entry.source == "web"
    assert entry.request_id is not None
    assert entry.before == {"name": "test"}
    assert entry.action == AuditAction.UPDATE


def test_record_outside_scope_uses_system_source():
    marker = EnvironmentMarker.objects.get(pk=1)
    entry = record(actor=None, action=AuditAction.UPDATE, instance=marker, after={"name": "test"})
    assert entry.source == "system"
    assert entry.request_id is None
    assert entry.actor is None


def test_audit_log_is_immutable():
    marker = EnvironmentMarker.objects.get(pk=1)
    entry = record(actor=None, action=AuditAction.UPDATE, instance=marker, after={"name": "test"})
    entry.after = {"name": "changed"}
    with pytest.raises(AuditLogImmutable):
        entry.save()
    with pytest.raises(AuditLogImmutable):
        entry.delete()
    assert AuditLog.objects.filter(pk=entry.pk).count() == 1
```

`tests/audit/test_context.py`:

```python
from django.http import HttpResponse
from django.test import RequestFactory

from audit.context import audit_scope, get_request_id, get_source
from audit.middleware import AuditContextMiddleware


def test_audit_scope_sets_and_resets():
    assert get_request_id() is None
    assert get_source() == "system"
    with audit_scope(source="mcp"):
        assert get_request_id() is not None
        assert get_source() == "mcp"
    assert get_request_id() is None
    assert get_source() == "system"


def test_middleware_sets_request_id_header_and_source():
    seen = {}

    def view(request):
        seen["request_id"] = get_request_id()
        seen["source"] = get_source()
        assert request.request_id == seen["request_id"]
        return HttpResponse("ok")

    middleware = AuditContextMiddleware(view)
    response = middleware(RequestFactory().get("/tasks/"))
    assert response.status_code == 200
    assert response["X-Request-ID"] == seen["request_id"]
    assert seen["source"] == "web"
    assert get_request_id() is None


def test_middleware_marks_mcp_source():
    seen = {}

    def view(request):
        seen["source"] = get_source()
        return HttpResponse("ok")

    AuditContextMiddleware(view)(RequestFactory().post("/mcp"))
    assert seen["source"] == "mcp"
```

- [ ] **Step 2: Tests fehlschlagen lassen**

Run: `uv run pytest tests/audit -v`
Expected: FAIL (`No module named 'audit'`).

- [ ] **Step 3: Implementierung**

`audit/models.py`: `AuditAction(TextChoices)` mit `CREATE="create"`, `UPDATE="update"`, `DELETE="delete"`, `RESTORE="restore"`; `AuditLogImmutable(RuntimeError)`; `AuditLog` mit Feldern `created_at = DateTimeField(auto_now_add=True, db_index=True)`, `actor = ForeignKey(settings.AUTH_USER_MODEL, null=True, blank=True, on_delete=SET_NULL, related_name="audit_entries")`, `action = CharField(max_length=16, choices=AuditAction.choices)`, `entity_type = CharField(max_length=64)`, `entity_id = CharField(max_length=64)`, `before = JSONField(null=True, blank=True)`, `after = JSONField(null=True, blank=True)`, `request_id = UUIDField(null=True, blank=True, db_index=True)`, `source = CharField(max_length=16, default="system")`; `Meta.ordering = ["-created_at", "-id"]`, `default_permissions = ("view",)`. `save()` wirft `AuditLogImmutable`, wenn `not self._state.adding`; `delete()` wirft immer `AuditLogImmutable`.

`audit/context.py`: ContextVars `_request_id: ContextVar[str | None]` (Default `None`) und `_source: ContextVar[str]` (Default `"system"`); `get_request_id()`, `get_source()`; `audit_scope` als `@contextmanager`: setzt Request-ID auf `request_id` oder `str(uuid.uuid4())`, Quelle auf `source`, setzt beide Tokens im `finally` zurück.

`audit/middleware.py`: `AuditContextMiddleware(get_response)`; in `__call__` Request-ID `str(uuid.uuid4())`, Quelle `"mcp"` wenn `request.path.startswith("/mcp")` sonst `"web"`; `request.request_id = request_id` **vor** dem Aufruf setzen; `with audit_scope(request_id=request_id, source=source): response = self.get_response(request)`; danach `response["X-Request-ID"] = request_id` und return response.

`audit/services.py`: `serialize_instance` iteriert `instance._meta.concrete_fields`, überspringt Namen aus `exclude`, wandelt Werte JSON-sicher (`Decimal`→`str`, `datetime/date/time`→`.isoformat()`, `UUID`→`str`, Listen/Tupes/Dicts rekursiv, sonst `str(value)` falls nicht `str/int/float/bool/None`). `record` legt `AuditLog` an mit `entity_type=f"{instance._meta.app_label}.{instance._meta.model_name}"`, `entity_id=str(instance.pk)`, `request_id=get_request_id()`, `source=get_source()`, `actor=actor` wenn `getattr(actor, "is_authenticated", False)` sonst `None`.

- [ ] **Step 4: Tests grün laufen lassen**

Run: `uv run pytest tests/audit tests/core -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/gbf/config src/gbf/audit tests/audit
git commit -m "Audit-Protokoll mit Request-Kontext und JSON-Serialisierung"
```

---

### Task 4: Routing-Regeln für Blau und Grün

**Files:**
- Modify: `src/gbf/config/settings/base.py` (INSTALLED_APPS + `"routing"`)
- Create: `src/gbf/routing/__init__.py`, `apps.py`, `models.py`, `services.py`, `admin.py`, `migrations/__init__.py`
- Test: `tests/routing/test_resolve.py`, `tests/routing/test_models.py`

**Interfaces:**
- Consumes: `settings.AUTH_USER_MODEL`.
- Produces: `routing.models.Color(TextChoices)` (`BLUE="blue"`, `GREEN="green"`), `RoutingState` (Singleton `id=1`: `default_color` Default `blue`, `blue_ready=False`, `green_ready=False`, `allow_user_switch=False`, `updated_at`, `updated_by`; Klassenmethode `get_state() -> RoutingState`), `RoutingOverride(user OneToOne, color, created_at, created_by)`, `UserColorPreference(user OneToOne, color, updated_at)`.
- Produces: `routing.services.color_ready(state: RoutingState, color: str) -> bool`, `resolve_color(*, state: RoutingState, override: str | None = None, preference: str | None = None) -> str | None`, `effective_color_for_user(user) -> str | None`.
- Admin: `RoutingState` als Schaltpult registriert (Anlegen/Löschen im Admin deaktiviert), `RoutingOverride` und `UserColorPreference` registriert.

- [ ] **Step 1: Fehlschlagende Tests schreiben**

`tests/routing/test_resolve.py`:

```python
import pytest

from routing.models import Color, RoutingOverride, RoutingState, UserColorPreference
from routing.services import color_ready, effective_color_for_user, resolve_color


@pytest.mark.parametrize(
    ("default", "blue_ready", "green_ready", "override", "preference", "allow", "expected"),
    [
        ("blue", True, False, None, None, False, "blue"),
        ("green", True, True, None, None, False, "green"),
        ("green", True, True, "blue", None, False, "blue"),
        ("green", True, True, None, "blue", False, "green"),
        ("green", True, True, None, "blue", True, "blue"),
        ("blue", True, False, "green", None, False, "blue"),
        ("blue", True, False, None, "green", True, "blue"),
        ("blue", True, False, None, "green", False, "blue"),
        ("blue", False, False, None, None, False, None),
        ("blue", False, True, None, None, False, "green"),
        ("green", True, False, "green", None, False, "blue"),
    ],
)
def test_resolve_color(default, blue_ready, green_ready, override, preference, allow, expected):
    state = RoutingState(
        default_color=default,
        blue_ready=blue_ready,
        green_ready=green_ready,
        allow_user_switch=allow,
    )
    assert resolve_color(state=state, override=override, preference=preference) == expected


def test_color_ready_handles_unknown_color():
    state = RoutingState(blue_ready=True, green_ready=False)
    assert color_ready(state, Color.BLUE) is True
    assert color_ready(state, "purple") is False


def test_effective_color_for_user_without_override_or_preference(django_user_model):
    state = RoutingState.get_state()
    state.default_color = Color.GREEN
    state.green_ready = True
    state.save()
    user = django_user_model.objects.create_user(email="a@example.com", password="pw")
    assert effective_color_for_user(user) == Color.GREEN


def test_effective_color_for_user_uses_override(django_user_model):
    state = RoutingState.get_state()
    state.default_color = Color.GREEN
    state.blue_ready = True
    state.green_ready = True
    state.allow_user_switch = True
    state.save()
    user = django_user_model.objects.create_user(email="a@example.com", password="pw")
    RoutingOverride.objects.create(user=user, color=Color.BLUE)
    UserColorPreference.objects.create(user=user, color=Color.GREEN)
    assert effective_color_for_user(user) == Color.BLUE


def test_effective_color_for_user_preference_requires_allow_user_switch(django_user_model):
    state = RoutingState.get_state()
    state.default_color = Color.GREEN
    state.blue_ready = True
    state.green_ready = True
    state.allow_user_switch = False
    state.save()
    user = django_user_model.objects.create_user(email="a@example.com", password="pw")
    UserColorPreference.objects.create(user=user, color=Color.BLUE)
    assert effective_color_for_user(user) == Color.GREEN
    state.allow_user_switch = True
    state.save()
    assert effective_color_for_user(user) == Color.BLUE
```

`tests/routing/test_models.py`:

```python
import pytest
from django.db import IntegrityError, transaction

from routing.models import Color, RoutingState


def test_routing_state_is_singleton_and_has_defaults():
    state = RoutingState.get_state()
    assert state.default_color == Color.BLUE
    assert state.blue_ready is False and state.green_ready is False
    assert state.allow_user_switch is False
    assert RoutingState.get_state().pk == state.pk
    with pytest.raises(IntegrityError):
        with transaction.atomic():
            RoutingState.objects.create(id=2)
```

- [ ] **Step 2: Tests fehlschlagen lassen**

Run: `uv run pytest tests/routing -v`
Expected: FAIL (`No module named 'routing'`).

- [ ] **Step 3: Implementierung**

Modelle wie unter Interfaces; `RoutingState.id = PositiveSmallIntegerField(primary_key=True, default=1, editable=False)` mit `CheckConstraint(condition=Q(id=1), name="routing_state_singleton")`; `get_state()` = `RoutingState.objects.get_or_create(pk=1)[0]`. `RoutingOverride.user` und `UserColorPreference.user` als `OneToOneField(settings.AUTH_USER_MODEL, on_delete=CASCADE, related_name="color_override" | "color_preference")`.

`routing/services.py`: `resolve_color` arbeitet rein auf dem übergebenen `state`-Objekt (keine DB-Abfrage): Kandidat `override`, sonst `preference` nur wenn `state.allow_user_switch`, sonst `state.default_color`; ist der Kandidat bereit (`color_ready`) zurückgeben; sonst die jeweils andere Farbe zurückgeben, wenn sie bereit ist; sonst `None`. `effective_color_for_user(user)` lädt `RoutingState.get_state()`, für angemeldete Nutzer zusätzlich Override und Präferenz (`values_list("color", flat=True).first()`), und ruft `resolve_color` auf; nicht angemeldete Nutzer erhalten `resolve_color(state=state)`.

`routing/admin.py`: Registrierungen inkl. `RoutingStateAdmin` mit `has_add_permission`/`has_delete_permission` → `False`; `RoutingOverrideAdmin` mit `list_display = ("user", "color", "created_at")`.

Migration erzeugen: `uv run python src/gbf/manage.py makemigrations routing`.

- [ ] **Step 4: Tests grün laufen lassen**

Run: `uv run pytest tests/routing -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/gbf/config src/gbf/routing tests/routing
git commit -m "Routing-Regeln fuer Blau und Gruen mit Overrides und Nutzerpraeferenzen"
```

---

### Task 5: Demo-Domäne mit Service-Schicht, Soft-Delete und Audit

**Files:**
- Modify: `src/gbf/config/settings/base.py` (INSTALLED_APPS + `"demo"`)
- Create: `src/gbf/audit/softdelete.py`
- Create: `src/gbf/demo/__init__.py`, `apps.py`, `models.py`, `services.py`, `admin.py`, `management/__init__.py`, `management/commands/__init__.py`, `management/commands/seed_demo.py`, `migrations/__init__.py`
- Test: `tests/demo/test_services.py`, `tests/demo/test_seed.py`

**Interfaces:**
- Consumes: `audit.models.AuditAction`, `audit.services.record`, `audit.services.serialize_instance`, `accounts.models.User`.
- Produces: `audit.softdelete.SoftDeleteModel` (abstrakt; Felder `deleted_at`, `deleted_by`; Manager `objects` ohne gelöschte, `all_objects` alle; Property `is_deleted`; `soft_delete(*, actor=None)` schreibt Audit `DELETE`; `restore(*, actor=None)` schreibt Audit `RESTORE`).
- Produces: `demo.models.TaskStatus` (`OPEN="open"`, `IN_PROGRESS="in_progress"`, `DONE="done"`), `demo.models.Task(SoftDeleteModel)` mit `title` (max. 200), `description` (blank), `status` (Default `open`), `due_date` (nullable), `created_at`, `updated_at`, `created_by` (FK User, null, SET_NULL), `assigned_to` (FK User, null, blank, SET_NULL, related_name `demo_tasks`), `Meta.ordering = ["-created_at", "-id"]`.
- Produces: `demo.services.create_task(*, actor: User, title: str, description: str = "", status: str = TaskStatus.OPEN, due_date: date | None = None, assigned_to: User | None = None) -> Task`, `update_task(*, actor: User, task: Task, title: str, description: str, status: str, due_date: date | None = None, assigned_to: User | None = None) -> Task`, `delete_task(*, actor: User, task: Task) -> None`; Rechte `demo.add_task`, `demo.change_task`, `demo.delete_task`; Validierungsfehler als `django.core.exceptions.ValidationError`; fehlende Rechte als `django.core.exceptions.PermissionDenied`.
- Produces: Management-Kommando `seed_demo [--with-users] [--password <pw>]`, verweigert in Umgebung `prod` mit `CommandError`, idempotent; Demo-Konten `demo@example.com` (normaler Benutzer) und `demo-admin@example.com` (Superuser), Standardpasswort `demo-password` (überschreibbar per `--password` oder `GBF_DEMO_PASSWORD`).

- [ ] **Step 1: Fehlschlagende Tests schreiben**

`tests/demo/test_services.py`:

```python
import pytest
from django.contrib.auth.models import Permission
from django.core.exceptions import PermissionDenied, ValidationError

from audit.models import AuditAction, AuditLog
from demo.models import Task, TaskStatus
from demo.services import create_task, delete_task, update_task


@pytest.fixture
def actor(django_user_model):
    user = django_user_model.objects.create_user(email="worker@example.com", password="pw")
    perms = Permission.objects.filter(
        content_type__app_label="demo",
        codename__in=["add_task", "change_task", "delete_task"],
    )
    user.user_permissions.add(*perms)
    return django_user_model.objects.get(pk=user.pk)


@pytest.fixture
def other_user(django_user_model):
    return django_user_model.objects.create_user(email="other@example.com", password="pw")


def test_create_task_persists_and_audits(actor):
    task = create_task(actor=actor, title="  Angebot schreiben  ", description="Kunde A")
    task.refresh_from_db()
    assert task.title == "Angebot schreiben"
    assert task.status == TaskStatus.OPEN
    assert task.created_by == actor
    entry = AuditLog.objects.get(action=AuditAction.CREATE, entity_type="demo.task", entity_id=str(task.pk))
    assert entry.actor == actor
    assert entry.after["title"] == "Angebot schreiben"
    assert entry.source == "system"


def test_create_task_rejects_blank_title_without_side_effects(actor):
    with pytest.raises(ValidationError):
        create_task(actor=actor, title="   ")
    assert Task.all_objects.count() == 0
    assert AuditLog.objects.count() == 0


def test_create_task_rejects_invalid_status(actor):
    with pytest.raises(ValidationError):
        create_task(actor=actor, title="X", status="bogus")
    assert Task.all_objects.count() == 0


def test_create_task_requires_permission(other_user):
    with pytest.raises(PermissionDenied):
        create_task(actor=other_user, title="X")


def test_update_task_audits_before_and_after(actor):
    task = create_task(actor=actor, title="Alt", description="d")
    updated = update_task(
        actor=actor, task=task, title="Neu", description="d2", status=TaskStatus.DONE
    )
    assert updated.title == "Neu" and updated.status == TaskStatus.DONE
    entry = AuditLog.objects.filter(action=AuditAction.UPDATE, entity_id=str(task.pk)).get()
    assert entry.before["title"] == "Alt"
    assert entry.after["title"] == "Neu"
    assert entry.after["status"] == "done"


def test_update_task_requires_permission(actor, other_user):
    task = create_task(actor=actor, title="Alt")
    with pytest.raises(PermissionDenied):
        update_task(actor=other_user, task=task, title="Neu", description="", status="open")


def test_delete_task_is_soft_and_audited(actor):
    task = create_task(actor=actor, title="Weg damit")
    delete_task(actor=actor, task=task)
    task.refresh_from_db()
    assert task.deleted_at is not None
    assert task.deleted_by == actor
    assert Task.objects.filter(pk=task.pk).exists() is False
    assert Task.all_objects.filter(pk=task.pk).exists() is True
    assert AuditLog.objects.filter(action=AuditAction.DELETE, entity_id=str(task.pk)).exists()
    with pytest.raises(ValidationError):
        update_task(actor=actor, task=task, title="Neu", description="", status="open")
    with pytest.raises(ValidationError):
        delete_task(actor=actor, task=task)


def test_delete_task_requires_permission(actor, other_user):
    task = create_task(actor=actor, title="Alt")
    with pytest.raises(PermissionDenied):
        delete_task(actor=other_user, task=task)


def test_restore_clears_deletion_and_audits(actor):
    task = create_task(actor=actor, title="Zurueck")
    delete_task(actor=actor, task=task)
    task.restore(actor=actor)
    task.refresh_from_db()
    assert task.deleted_at is None and task.deleted_by is None
    assert Task.objects.filter(pk=task.pk).exists() is True
    assert AuditLog.objects.filter(action=AuditAction.RESTORE, entity_id=str(task.pk)).exists()
```

`tests/demo/test_seed.py`:

```python
import pytest
from django.contrib.auth import get_user_model
from django.core.management import call_command
from django.core.management.base import CommandError

from core.models import EnvironmentMarker
from demo.models import Task


def test_seed_demo_creates_users_and_tasks_idempotently():
    call_command("seed_demo", "--with-users")
    User = get_user_model()
    admin = User.objects.get(email="demo-admin@example.com")
    demo_user = User.objects.get(email="demo@example.com")
    assert admin.is_superuser and admin.is_staff
    assert not demo_user.is_staff
    assert admin.check_password("demo-password")
    count = Task.objects.count()
    assert count >= 3
    call_command("seed_demo", "--with-users")
    assert Task.objects.count() == count
    assert User.objects.filter(email="demo-admin@example.com").count() == 1


def test_seed_demo_refuses_in_prod():
    EnvironmentMarker.objects.filter(pk=1).update(name="prod")
    with pytest.raises(CommandError):
        call_command("seed_demo")
```

- [ ] **Step 2: Tests fehlschlagen lassen**

Run: `uv run pytest tests/demo -v`
Expected: FAIL (`No module named 'demo'`).

- [ ] **Step 3: Implementierung**

`audit/softdelete.py`: `SoftDeleteManager` (Standard-QuerySet gefiltert auf `deleted_at__isnull=True`), `SoftDeleteModel` (abstrakt) mit Feldern, Managern (`objects = SoftDeleteManager()`, `all_objects = models.Manager()`), Property `is_deleted`, `soft_delete(*, actor=None)` (setzt `deleted_at=timezone.now()`, `deleted_by` nur bei angemeldetem Akteur, `save(update_fields=[...])`, dann `record(actor=actor, action=AuditAction.DELETE, instance=self, after=serialize_instance(self))`), `restore(*, actor=None)` (nur wenn gelöscht; Felder leeren, speichern, `record(..., action=AuditAction.RESTORE, ...)`).

`demo/models.py`: `Task` wie unter Interfaces (erbt `SoftDeleteModel`). `demo/services.py`: Hilfsfunktionen `_require_perm(actor, perm)`, `_validate_title(title) -> str` (strip; leer oder >200 → `ValidationError({"title": ...})`), `_validate_status(status)` (nicht in `TaskStatus.values` → `ValidationError`). Die drei Service-Funktionen sind mit `@transaction.atomic` dekoriert, prüfen zuerst die Berechtigung, validieren, schreiben und rufen `record(...)` mit `serialize_instance(...)` auf; `delete_task` prüft `demo.delete_task` und ruft `task.soft_delete(actor=actor)`.

`demo/admin.py`: `Task` mit `list_display = ("title", "status", "due_date", "assigned_to", "deleted_at")` und `get_queryset` über `all_objects` registrieren.

`demo/management/commands/seed_demo.py`: liest Markierung; `get_environment() == "prod"` → `CommandError`; legt bei `--with-users` die beiden Konten nur an, wenn sie fehlen (vorhandene Passwörter bleiben unverändert); legt drei Beispielaufgaben an, wenn insgesamt weniger als drei Aufgaben existieren (Titel z. B. „Angebot schreiben“, „Rechnung prüfen“, „Team-Meeting vorbereiten“, `created_by` = Admin falls vorhanden); gibt eine Zusammenfassung aus.

Migration erzeugen: `uv run python src/gbf/manage.py makemigrations demo`.

- [ ] **Step 4: Tests grün laufen lassen**

Run: `uv run pytest tests/demo tests/audit -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/gbf/config src/gbf/audit src/gbf/demo tests/demo
git commit -m "Demo-Domaene mit Service-Schicht, Soft-Delete, Audit und Seed-Kommando"
```

---

### Task 6: Web-Oberfläche mit Django-Templates, HTMX und Bootstrap

**Files:**
- Modify: `src/gbf/config/settings/base.py` (`STATICFILES_DIRS = [PROJECT_DIR / "static"]`), `src/gbf/config/urls.py` (`path("", include("demo.urls"))`)
- Create: `src/gbf/templates/base.html`, `src/gbf/templates/demo/task_list.html`, `src/gbf/templates/demo/task_form.html`, `src/gbf/templates/demo/partials/task_rows.html`
- Create: `src/gbf/static/css/app.css`, `src/gbf/static/vendor/bootstrap.min.css`, `src/gbf/static/vendor/bootstrap.bundle.min.js`, `src/gbf/static/vendor/htmx.min.js`
- Create: `src/gbf/demo/forms.py`, `src/gbf/demo/views.py`, `src/gbf/demo/urls.py`
- Test: `tests/demo/test_views.py`, `tests/demo/test_assets.py`

**Interfaces:**
- Consumes: `demo.services.create_task/update_task/delete_task`, `demo.models.Task/TaskStatus`, `accounts.models.User`, `allauth`-URLs (`account_login`, `account_logout`).
- Produces: Routen `GET /` (Liste, Login nötig), `POST /tasks/new/` (Name `demo:task_create`), `GET|POST /tasks/<int:pk>/edit/` (`demo:task_edit`), `POST /tasks/<int:pk>/delete/` (`demo:task_delete`, HTMX-Partial bei Header `HX-Request: true`, sonst Redirect auf Liste).
- Produces: `demo.forms.TaskForm` (Felder `title`, `description`, `status` mit `TaskStatus.choices`, `due_date`, `assigned_to` mit aktiven Benutzern, `required=False` für die letzten drei).

- [ ] **Step 1: Vendor-Dateien und Basis-Assets anlegen**

Dateien herunterladen und ablegen (kein CDN im Template):

```bash
mkdir -p src/gbf/static/vendor src/gbf/static/css
curl -L -o src/gbf/static/vendor/bootstrap.min.css https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css
curl -L -o src/gbf/static/vendor/bootstrap.bundle.min.js https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js
curl -L -o src/gbf/static/vendor/htmx.min.js https://cdn.jsdelivr.net/npm/htmx.org@2.0.4/dist/htmx.min.js
```

`app.css` enthält nur wenige eigene Regeln (z. B. `body { padding-top: 1rem; }`).

- [ ] **Step 2: Fehlschlagende Tests schreiben**

`tests/demo/test_assets.py`:

```python
import pytest
from django.contrib.staticfiles import finders


@pytest.mark.parametrize(
    "path",
    ["vendor/bootstrap.min.css", "vendor/bootstrap.bundle.min.js", "vendor/htmx.min.js", "css/app.css"],
)
def test_vendor_assets_exist(path):
    assert finders.find(path) is not None
```

`tests/demo/test_views.py`:

```python
import pytest
from django.contrib.auth.models import Permission
from django.test import Client

from audit.models import AuditLog
from demo.models import Task
from demo.services import create_task


@pytest.fixture
def worker(django_user_model):
    user = django_user_model.objects.create_user(email="worker@example.com", password="pw")
    perms = Permission.objects.filter(
        content_type__app_label="demo",
        codename__in=["add_task", "change_task", "delete_task"],
    )
    user.user_permissions.add(*perms)
    return django_user_model.objects.get(pk=user.pk)


@pytest.fixture
def reader(django_user_model):
    return django_user_model.objects.create_user(email="reader@example.com", password="pw")


def test_task_list_requires_login(client):
    response = client.get("/")
    assert response.status_code == 302
    assert response["Location"].startswith("/accounts/login/")


def test_logged_in_user_sees_tasks(client, worker):
    create_task(actor=worker, title="Sichtbare Aufgabe")
    client.force_login(worker)
    response = client.get("/")
    assert response.status_code == 200
    assert "Sichtbare Aufgabe" in response.content.decode()


def test_create_task_success_redirects_and_audits(client, worker):
    client.force_login(worker)
    response = client.post("/tasks/new/", {"title": "Neue Aufgabe", "status": "open"})
    assert response.status_code == 302
    assert response["Location"] == "/"
    task = Task.objects.get(title="Neue Aufgabe")
    assert task.created_by == worker
    assert AuditLog.objects.filter(entity_type="demo.task", entity_id=str(task.pk)).exists()


def test_create_task_invalid_rerenders_with_errors_and_no_task(client, worker):
    client.force_login(worker)
    response = client.post("/tasks/new/", {"title": "   ", "status": "open"})
    assert response.status_code == 200
    assert "errorlist" in response.content.decode()
    assert Task.all_objects.count() == 0


def test_create_task_requires_permission(client, reader):
    client.force_login(reader)
    response = client.post("/tasks/new/", {"title": "X", "status": "open"})
    assert response.status_code == 403
    assert Task.all_objects.count() == 0


def test_create_task_requires_csrf_token(worker):
    client = Client(enforce_csrf_checks=True)
    client.force_login(worker)
    response = client.post("/tasks/new/", {"title": "X", "status": "open"})
    assert response.status_code == 403
    assert Task.all_objects.count() == 0


def test_edit_task_updates_and_redirects(client, worker):
    task = create_task(actor=worker, title="Alt")
    client.force_login(worker)
    response = client.post(
        f"/tasks/{task.pk}/edit/",
        {"title": "Neu", "description": "Beschreibung", "status": "done"},
    )
    assert response.status_code == 302
    task.refresh_from_db()
    assert task.title == "Neu" and task.status == "done"


def test_edit_task_requires_permission(client, worker, reader):
    task = create_task(actor=worker, title="Alt")
    client.force_login(reader)
    assert client.get(f"/tasks/{task.pk}/edit/").status_code == 403


def test_delete_task_htmx_returns_partial_without_task(client, worker):
    task = create_task(actor=worker, title="HTMX weg")
    client.force_login(worker)
    response = client.post(f"/tasks/{task.pk}/delete/", HTTP_HX_REQUEST="true")
    assert response.status_code == 200
    body = response.content.decode()
    assert '<tbody id="task-rows"' in body
    assert "HTMX weg" not in body
    assert Task.objects.filter(pk=task.pk).exists() is False


def test_delete_task_without_htmx_redirects(client, worker):
    task = create_task(actor=worker, title="Normal weg")
    client.force_login(worker)
    response = client.post(f"/tasks/{task.pk}/delete/")
    assert response.status_code == 302
    assert response["Location"] == "/"


def test_deleted_task_urls_return_404(client, worker):
    task = create_task(actor=worker, title="Geloescht")
    client.force_login(worker)
    client.post(f"/tasks/{task.pk}/delete/")
    assert client.get(f"/tasks/{task.pk}/edit/").status_code == 404
    assert client.post(f"/tasks/{task.pk}/delete/").status_code == 404


def test_post_delete_requires_csrf_token(worker):
    task = create_task(actor=worker, title="CSRF")
    client = Client(enforce_csrf_checks=True)
    client.force_login(worker)
    response = client.post(f"/tasks/{task.pk}/delete/")
    assert response.status_code == 403
    assert Task.objects.filter(pk=task.pk).exists() is True


def test_task_title_is_html_escaped(client, worker):
    create_task(actor=worker, title="<script>alert(1)</script>")
    client.force_login(worker)
    body = client.get("/").content.decode()
    assert "<script>alert(1)</script>" not in body
    assert "&lt;script&gt;alert(1)&lt;/script&gt;" in body
```

- [ ] **Step 3: Tests fehlschlagen lassen**

Run: `uv run pytest tests/demo/test_views.py tests/demo/test_assets.py -v`
Expected: FAIL (404/500, Assets fehlen, Views fehlen).

- [ ] **Step 4: Implementierung**

`demo/forms.py`: `TaskForm(forms.Form)` mit `title = forms.CharField(max_length=200, label="Titel")`, `description = forms.CharField(required=False, label="Beschreibung", widget=forms.Textarea(attrs={"rows": 3}))`, `status = forms.ChoiceField(choices=TaskStatus.choices, label="Status")`, `due_date = forms.DateField(required=False, label="Fällig am", widget=forms.DateInput(attrs={"type": "date"}))`, `assigned_to = forms.ModelChoiceField(queryset=User.objects.filter(is_active=True), required=False, label="Zugewiesen an")`.

`demo/views.py` (alle mit `@login_required`):

- `task_list(request)`: rendert `demo/task_list.html` mit `tasks` (`Task.objects.select_related("assigned_to", "created_by")`), `form` (ungebunden) und `can_manage` (`request.user.has_perm("demo.add_task")`).
- `task_create(request)` mit `@require_POST`: ohne `demo.add_task` → `raise PermissionDenied`; `form = TaskForm(request.POST)`; bei gültig `create_task(actor=request.user, title=..., description=..., status=..., due_date=..., assigned_to=...)` in `try/except DjangoValidationError as exc` → `form.add_error(None, str(exc))` und Liste mit Status 200 rendern; bei Erfolg `redirect("demo:task_list")`.
- `task_edit(request, pk: int)`: `task = get_object_or_404(Task, pk=pk)` (Manager `objects` blendet gelöschte aus); ohne `demo.change_task` → `PermissionDenied`; GET zeigt `demo/task_form.html` mit gebundenem/ungebundenem Formular (Initialwerte aus Task); POST validiert und ruft `update_task(actor=request.user, task=task, title=..., description=..., status=..., due_date=..., assigned_to=...)`; Erfolg → Redirect Liste; `ValidationError` → Fehler ans Formular, Status 200.
- `task_delete(request, pk: int)` mit `@require_POST`: `task = get_object_or_404(Task, pk=pk)`; ohne `demo.delete_task` → `PermissionDenied`; `delete_task(actor=request.user, task=task)`; wenn `request.headers.get("HX-Request") == "true"` → `render(request, "demo/partials/task_rows.html", {"tasks": Task.objects.select_related("assigned_to")})`, sonst `redirect("demo:task_list")`.

`demo/urls.py`: `app_name = "demo"`; `path("", views.task_list, name="task_list")`, `path("tasks/new/", views.task_create, name="task_create")`, `path("tasks/<int:pk>/edit/", views.task_edit, name="task_edit")`, `path("tasks/<int:pk>/delete/", views.task_delete, name="task_delete")`.

Templates (deutsch, Bootstrap-Klassen):

- `base.html`: lädt `{% load static %}`, verlinkt `vendor/bootstrap.min.css` und `css/app.css`, bindet `vendor/bootstrap.bundle.min.js` und `vendor/htmx.min.js` ein; Navigation mit App-Name, bei angemeldetem Benutzer E-Mail und Abmelde-Formular (`method="post" action="{% url 'account_logout' %}"` mit `{% csrf_token %}`), sonst Link auf `{% url 'account_login' %}`; `{% block content %}`; `{% block scripts %}`.
- `demo/task_list.html`: erbt `base.html`; zeigt Fehlermeldungen; wenn `can_manage`, Formular `method="post" action="{% url 'demo:task_create' %}"` mit `{% csrf_token %}` und `{{ form.as_p }}`; Tabelle mit `<thead>` und `{% include "demo/partials/task_rows.html" %}`.
- `demo/partials/task_rows.html`: Wurzel `<tbody id="task-rows">`; je Aufgabe Zeile mit `{{ task.title }}`, Status, Fälligkeitsdatum, zugewiesenem Benutzer, Link „Bearbeiten“ auf `demo:task_edit` und Lösch-Formular mit `hx-post="{% url 'demo:task_delete' task.pk %}" hx-target="#task-rows" hx-swap="outerHTML"`, `{% csrf_token %}` und Button „Löschen“; leere Liste zeigt eine Zeile „Keine Aufgaben vorhanden.“ (Spaltenanzahl beachten).
- `demo/task_form.html`: erbt `base.html`; Formular `method="post"` mit `{% csrf_token %}` und `{{ form.as_p }}`, Link zurück zur Liste.

- [ ] **Step 5: Tests grün laufen lassen**

Run: `uv run pytest tests/demo -v`
Expected: PASS (alle Demo-Tests inkl. Assets, Services, Seed, Views).

- [ ] **Step 6: Commit**

```bash
git add src/gbf/config src/gbf/templates src/gbf/static src/gbf/demo tests/demo
git commit -m "Demo-Oberflaeche mit Django-Templates, HTMX und lokalem Bootstrap"
```

---

### Task 7: Docker-Compose Rot, Entrypoint und README

**Files:**
- Create: `Dockerfile`, `.dockerignore`, `deploy/scripts/entrypoint-red.sh`, `.env.example`
- Modify: `deploy/compose.red.yml`, `README.md`
- Test: Compose-Konfiguration und Container-Lauf (Verifikation, kein pytest)

**Interfaces:**
- Consumes: alle bisherigen Kommandos (`ensure_environment`, `migrate`, `seed_demo`), `pyproject.toml`/`uv.lock`.
- Produces: `docker compose -f deploy/compose.red.yml up --build` startet `db` und `web` (Port `127.0.0.1:8000`), Entrypoint setzt Umgebung und Migrationen; README-Schnellstart.

- [ ] **Step 1: Dateien anlegen**

`Dockerfile`:

```dockerfile
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN pip install --no-cache-dir uv
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-install-project
COPY . .
ENV PATH="/app/.venv/bin:$PATH"
ENTRYPOINT ["sh", "deploy/scripts/entrypoint-red.sh"]
CMD ["uv", "run", "python", "src/gbf/manage.py", "runserver", "0.0.0.0:8000"]
```

`.dockerignore`: `.git`, `.venv`, `__pycache__`, `*.pyc`, `.env`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `docs` (Tests bleiben im Image, damit `pytest` im Container laufen kann).

`deploy/scripts/entrypoint-red.sh`:

```sh
#!/bin/sh
set -eu
cd /app
export GBF_ENV="${GBF_ENV:-red}"
uv run python src/gbf/manage.py ensure_environment
uv run python src/gbf/manage.py migrate --noinput
exec "$@"
```

`deploy/compose.red.yml` um Dienst `web` ergänzen (db bleibt wie in Task 1):

```yaml
  web:
    build:
      context: ..
      dockerfile: Dockerfile
    environment:
      GBF_ENV: red
      POSTGRES_HOST: db
      POSTGRES_DB: gbf
      POSTGRES_USER: gbf
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-gbf}
      SECRET_KEY: ${SECRET_KEY:-insecure-red-secret-key}
      GBF_RELEASE: ${GBF_RELEASE:-dev}
      GBF_EMAIL_VERIFICATION: ${GBF_EMAIL_VERIFICATION:-none}
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID:-}
      GOOGLE_CLIENT_SECRET: ${GOOGLE_CLIENT_SECRET:-}
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:8000:8000"
```

`.env.example`: `SECRET_KEY=change-me`, `POSTGRES_PASSWORD=gbf`, `GBF_RELEASE=dev`, `GBF_EMAIL_VERIFICATION=none`, `GOOGLE_CLIENT_ID=`, `GOOGLE_CLIENT_SECRET=`, `GBF_DEMO_PASSWORD=demo-password`.

`README.md` (ersetzt den bisherigen Platzhalter) mit: Projektbeschreibung in zwei Sätzen, Voraussetzungen (Docker, uv, Python 3.13), Schnellstart Rot (Docker-Variante und lokale Variante), Test-Konten `demo-admin@example.com` / `demo@example.com` mit Passwort `demo-password` (nur Rot), Testbefehl `uv run pytest`, Verweis auf Design-Dokument und Roadmap.

- [ ] **Step 2: Konfiguration prüfen**

Run: `docker compose -f deploy/compose.red.yml config --quiet`
Expected: Exit-Code 0.

- [ ] **Step 3: Container-Lauf verifizieren**

Run: `docker compose -f deploy/compose.red.yml up -d --build`, warten bis gesund, dann `curl.exe -fsS http://localhost:8000/healthz` (bzw. `curl`), dann `docker compose -f deploy/compose.red.yml exec web uv run python src/gbf/manage.py seed_demo --with-users`, dann `docker compose -f deploy/compose.red.yml run --rm web uv run pytest` und `docker compose -f deploy/compose.red.yml down`.
Expected: Health-JSON mit `"environment":"red"`, Seed-Ausgabe ohne Fehler, pytest grün, Container gestoppt.

- [ ] **Step 4: Commit**

```bash
git add Dockerfile .dockerignore deploy .env.example README.md
git commit -m "Docker-Compose Rot, Entrypoint und README-Schnellstart"
```

---

### Task 8: GitHub-Actions-CI

**Files:**
- Create: `.github/workflows/ci.yml`

**Interfaces:**
- Consumes: `pyproject.toml`, `uv.lock`, `.python-version`, pytest/mypy/ruff-Konfiguration, PostgreSQL-Service.
- Produces: CI-Workflow „CI“ bei Push und Pull Request: Ruff, mypy, pytest gegen PostgreSQL.

- [ ] **Step 1: Workflow schreiben**

`.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
  pull_request:

jobs:
  checks:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:18-alpine
        env:
          POSTGRES_DB: gbf
          POSTGRES_USER: gbf
          POSTGRES_PASSWORD: gbf
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U gbf -d gbf"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10
    env:
      POSTGRES_HOST: localhost
      POSTGRES_PORT: "5432"
      POSTGRES_DB: gbf
      POSTGRES_USER: gbf
      POSTGRES_PASSWORD: gbf
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync --frozen
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run mypy
      - run: uv run pytest
```

- [ ] **Step 2: Lokal dieselben Prüfungen ausführen**

Run: `uv run ruff check . && uv run ruff format --check . && uv run mypy && uv run pytest`
Expected: alle Befehle Exit-Code 0 (PostgreSQL aus `deploy/compose.red.yml` muss laufen).

- [ ] **Step 3: Commit und Push**

```bash
git add .github/workflows/ci.yml
git commit -m "CI-Workflow mit Ruff, mypy und pytest"
git push
```

Danach auf GitHub prüfen, dass der Workflow „CI“ grün ist. Falls `astral-sh/setup-uv@v4` nicht mehr verfügbar ist, die aktuelle stabile Major-Version des Actions verwenden und den Commit aktualisieren.
