# django-robust-template-oracle-polish
Prosty szablon projektów django, który jest dobrym punktem startowyn dla projektów z ambicjami
na nieduże narzędzie wewnętrzne (np. stronę do rezerwacji salek).

Ten szablon zawiera:
 - typowy kod implementujący wbudowaną w django autoryzację
 - typowy kod konfigurujący strony z handlerami błędów http
 - konfigurację [django-jazzmin](https://django-jazzmin.readthedocs.io/)
 - [Github Actions](https://docs.github.com/en/actions) wywołujące [pytest](https://docs.pytest.org/en/stable/), [mypy](https://www.mypy-lang.org/), [ruff](https://docs.astral.sh/ruff/) i sprawdzania czy wersja aplikacji została podbita. 
 - przejrzyste UI z potencjałem do "upiększenia"
 - obraz Dockera odpaljący aplikację przy pomocy [bjoern](https://github.com/jonashaag/bjoern)
 - większość [ustawień django](https://docs.djangoproject.com/en/{{ docs_version }}/ref/settings/) ładowanych z zmiennych środowiskowych 
 - konfiguracja [Whitenoise](https://whitenoise.readthedocs.io/en/latest/) pod django
 - połączenie do sqlite (w przypadku nie podania parametrów połączenia do bazy Oracle) skonfigurowane w taki sposób,
 żeby datetime były trzymane w odpowiedniej strefie czasowej
 - sqlite configured such that the datestimes are stored in the correct timezone
 - przydatne [django system checks](#lista-nowych-django-system-checków)

# Usage
Uważam, że najlepszym sposobem użytkowania tego szablonu jest zforkowanie tego repozytorium i 
modyfikacja go pod swoje preferencje. Jeżeli szablon jest odpowiedni w stanie tutaj, można załadować
przy pomocy poniższej komendy:

```bash
PROJECT_NAME="<WPISZ TUTAJ NAZWĘ PROJEKTU>"
PROJECT_DESCRIPTION="<WPISZ TUTAJ KRÓTKI OPIS PROJEKTU>"
MAINTAINER_EMAIL="<WPISZ TUTAJ EMAIL OSOBY ODPOWIEDZIALNEJ ZA UTRZYMYWANIE PROJEKTU>"
COMPANY_DOMAIN="<WPISZ TUTAJ DOMENĘ MAILOWĄ SWOJEJ FIRMY>"
COMPANY_NAME="<WPISZ TUTAJ NAZWĘ SWOJEJ FIRMY>"

python -m venv venv \
    && source venv/bin/activate \
    && pip install django django-jazzmin whitenoise pytest pytest-django pytest-xdist coverage mypy django-stubs ruff bjoern \
    && pip freeze > requirements.txt

django-admin startproject --template "https://github.com/jacadzaca/django-robust-template-oracle-polish/archive/refs/heads/master.zip" --name "Dockerfile" --name "pyproject.toml"  --name "CHANGELOG.md" --exclude ".git" --name "README.md" "${PROJECT_NAME}" .

sed -ie "s/{{ project_name }}/$PROJECT_NAME/g" .github/workflows/check_version_bumped.yml
sed -ie "s/{{ project_name }}/$PROJECT_NAME/g" .github/workflows/check_enviroment_variables_included_in_readme.yml
sed -ie "s/Your application's description/$PROJECT_DESCRIPTION/g" Dockerfile
sed -ie "s/Your company/$COMPANY_NAME/g" Dockerfile
sed -ie "s/your.email@example.com/$MAINTAINER_EMAIL/g" Dockerfile
sed -ie "s/project_name/$PROJECT_NAME/g" templates/base.html
sed -ie "s/your.name@example.com/MAINTAINER_EMAIL/g" $PROJECT_NAME/settings.py
sed -ie "s/example.com/COMPANY_DOMAIN/g" $PROJECT_NAME/settings.py
```

albo przy użyciu skryptu Powershell:

```pwershell
$PROJECT_NAME = "<INSERT YOUR PROJECT NAME HERE>"
$PROJECT_DESCRIPTION = "<INSERT A SHORT PROJECT DESCRIPTION HERE>"
$MAINTAINER_EMAIL = "<INSERT THE PROJECT'S MAINTAINER EMAIL HERE>"
$COMPANY_DOMAIN = "<INSERT THE EMAIL DOMAIN OF YOUR COMPANY HERE>"
$COMPANY_NAME = "<INSERT YOUR COMPANY NAME HERE>"

python -m venv venv
& "venv/Scripts/Activate.ps1"

pip install django django-jazzmin whitenoise pytest pytest-django pytest-xdist coverage mypy django-stubs ruff bjoern

pip freeze > requirements.txt

django-admin startproject --template "https://github.com/jacadzaca/django-robust-template/archive/refs/heads/master.zip" `
    --name "Dockerfile" `
    --name "pyproject.toml" `
    --name "CHANGELOG.md" `
    --name "README.md" `
    --exclude ".git" `
    $PROJECT_NAME .

(gc ".github/workflows/check_version_bumped.yml") -replace "{{ project_name }}", $PROJECT_NAME | Set-Content ".github/workflows/check_version_bumped.yml"
(gc "Dockerfile") -replace "Your application's description", $PROJECT_DESCRIPTION `
                 -replace "Your company", $COMPANY_NAME `
                 -replace "your.email@example.com", $MAINTAINER_EMAIL | Set-Content "Dockerfile"
(gc "templates/base.html") -replace "project_name", $PROJECT_NAME | Set-Content "templates/base.html"
(gc "$PROJECT_NAME/settings.py") -replace "your.name@example.com", $MAINTAINER_EMAIL `
                                  -replace "example.com", $COMPANY_DOMAIN | Set-Content "$PROJECT_NAME/settings.py"
```


# Wyjaśnienie zmiennych środowiskowych
| Nazwa zmiennej          | Cel zmiennej                                                                              | Co się dzieje jeżeli zmienna nie jest zdefiniowana?         | Domyślna wartość                                                 |
|-------------------------|-------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------|
| SECRET_KEY              | określenie klucza do podpisywania sesji, ciasteczke etc.                                  | aplikacja włączy się w trybie DEBUG z domyślnym kluczem     | `openssl rand -base64 30`                                        |
| PORT                    | określa port na którym będzie nasłuchiwać aplikacja                                       | domyślna wartość                                            | `8080`                                                           |
| DOMAIN                  | proste załączenie obrazków, linków itp. w mailach                                         | domyślna wartość                                            | `127.0.0.1:{PORT}`                                               |
| TZ                      | określa strefę czasową używaną przez aplikację                                            | domyślna wartość                                            | `Europe/Warsaw`                                                  |
| EMAIL_USE_TLS           | określa czy aplikacja łącząć sie do serwera SMTP powinna używać TLS                       | domyślna wartość                                            | `False`                                                          |
| EMAIL_HOST              | określa host serwera SMTP, którego aplikacja ma używać do wysyłania maili                 | maile są zrzucane do plików zamiast wysyłane                | N/A                                                              |
| EMAIL_PORT              | określa port serwera SMTP, którego aplikacja ma używać do wysyłania maili                 | domyślna wartość                                            | `26`                                                             |
| EMAIL_HOST_USER         | określa nazwę użytkownika na serwerze SMTP, którego aplikacja ma używać do wysyłania maili| domyślna wartość                                            | N/A                                                              |
| EMAIL_HOST_PASSWORD     | określa hasło użytkownika serwera SMTP, którego aplikacja ma używać do wysyłania maili    | domyślna wartość                                            | N/A                                                              |
| DEFAULT_FROM_EMAIL      | określa domyślny email, z którego aplikacja będzie wysyłać maile do użytkowników          | domyślna wartość                                            | `{{ project_name\|title }}Bot <{{ project_name }}@domain.com`    |
| SERVER_EMAIL            | określa email, z którego aplikacja będzie wysyłać maile z błędami do administratorów      | domyślna wartość                                            | `{{ project_name\|title }}Errors <{{ project_name }}@domain.com` |
| DJANGO_LOCALE           | określa tłumaczenie aplikacji                                                             | domyślna wartość                                            | `pl`                                                             |
| USE_THOUSAND_SEPARATOR  | określa czy używać separatora dzisiętnego, czy nie                                        | domyślna wartość                                            | `True`                                                           |
| STATIC_ROOT             | określa katalog z plikami, gdy aplikacja nie dziala w trybie DEBUG                        | domyślna wartość                                            | `/var/www/{{ project_name }}/static`                             |
| ORACLE_HOST             | określa host bazy Oracle do której aplikacja ma się łączyć                                | aplikacja łączy się do bazy SQLite                          | ``                                                               |
| ORACLE_SERVICE_NAME     | określa service nam bazy Oracle do której aplikacja ma się łączyć                         | apliakcja łączy się do bazy SQLite                          | ``                                                               |
| ORACLE_USER             | określa nazwę użytkownika na bazie Oracle, do której aplikacja ma się połączyć            | aplikacja łączy się do bazy SQLite                          | ``                                                               |
| ORACLE_PASSWORD         | określa hasło użytkownika na bazie Oracle, do której aplikacja ma się połączyć            | aplikacja łączy się do bazy SQLite                          | ``                                                               |
| ORACLE_PORT             | określa port na którym baza nasłuchuje baza Oracle, do której aplikacja ma sie połączyć   | domyślna wartość                                            | `1521`                                                           |

# Lista nowych django system checków
 - `django_robust_template.J001` - wyświetla błąd jeżeli model z aplikacji nie określa `verbose_name`. Nie zdefiniowanie `verbose_name`
 sprawia, że pole jest integruje się z django w mniej oczekiwany sposób
 - `django_robust_template.J002` - wyświetla błąd jeżeli model z aplikacji nie określa `db_comment`. Zdefiniowanie `db_comment`
 sprawia, że każde pole jest jako tako zdokumentowane.
 - `django_robust_template.J003` - wyświetla błąd jeżeli model z aplikacji nie określa `null` jawnie, w myśl zasady
 [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J004` - wyświetla błąd jeżeli model z aplikacji nie określa `blank` jawnie, w myśl zasady
 [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J005` - wyświetla ostrzeżenie jeżeli model z aplikacji posiadający CharField nie określa
 jawnie `max_length`, w myśl zasady [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J006` - wyświetla ostrzeżenie jeżeli model z aplikacji posiada pole z `db_comment`, które
 ma znaki specjalne, w myśl zasady, że bazy danych mogą źle trawić komentarze z takimi znakami.
 - `django_robust_template.J007` - wyświetla ostrzeżenie jeżeli model z aplikacji posiada BooleanField, które nie
 określa jawnie `default`. Domyślnie, `BooleanField` [zezwala na wartości NULL, co prawdopodobnie nie jest pożądane](https://docs.djangoproject.com/en/{{ docs_version }}/ref/models/fields/#booleanfield).
 Ponadto, [explicit is better than implicit](https://peps.python.org/pep-0020/).
 - `django_robust_template.J008` - wyświetla ostrzeżenie jeżeli pole w modelu z aplikacji definiuje `default`, ale nie
 [`db_default`](https://docs.djangoproject.com/en/{{ docs_version }}/ref/models/fields/#db-default). Jeżeli
 dane są ładowane poza kontekstem django, to oczekiwalibyśmy, że domyślne wartości będą honorowane.
 - `django_robust_template.J009` - wyświetla błąd jeżeli model z aplikacji z polem ForeingKey albo ManyToManyField
 jawnie nie określa `related_name`, w myśl zasady, że [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J010` - wyświetla błąd jeżeli model z aplikacji z polem ForeingKey albo ManyToManyField
 jawnie nie określa `related_query_name`, w myśl zasady, że [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J011` - wyświetla błąd jeżeli model z aplikacji nie określa jawnie `Meta`, w myśl zasady
 że [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J012` - wyświetla ostrzeżenie jeżeli model z aplikacji ma pole, które nie określa `help_text`.
 - `django_robust_template.J013` - wyświetla błąd jeżeli model z aplikacji ma pole, które nie określa jawnie `editable`,
 w myśl zasady, że [explicit is better than implicit](https://peps.python.org/pep-0020/).
 - `django_robust_template.J014` - wyświetla błąd jeżeli model z aplikacji ma pole, które nie określa `verbose_name` w
 swoim `Meta`.
 - `django_robust_template.J015` - wyświetla błąd jeżeli model z aplikacji nie określa jawnie
 `verbose_name_plural` w swoim `Meta`.
 - `django_robust_template.J016` - wyświetla błąd jeżeli model z aplikacji nie określa `db_table_comment` w swoim
 Meta.
 - `django_robust_template.J017` - wyświetla ostrzeżenie jeżeli model z aplikacji `db_table_comment` ma znaki specjalne
 - `django_robust_template.J018` - wyświetla błąd jeżeli model z aplikacji nie określa jawnie `db_table` w swoim `Meta`.
 - `django_robust_template.J019` - wyświetla błąð jeżeli model z aplikacji z polem ManyToManyField nie określa jawnie `db_table`,
 w myśl zasady że [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J020` - wyświetla błąd jeżeli model z aplikacji nie określa jawnie `default_permissions` w swoim `Meta`,
 w myśl zasady, że [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J021` - wyświetla ostrzeżenie jeżeli model z aplikacji nie zawiera pola o naziwe
 `last_modified_at`.
 - `django_robust_template.J022` - wyświetla ostrzeżenie jeżeli model z aplikacji nie definiuje jawnie metody `__str__`,
 w myśl zasady, że [explicit is better than implicit](https://peps.python.org/pep-0020/)
 - `django_robust_template.J023` - wyświetla ostrzeżenie jeżeli model z aplikacji niedefiniuje jawnie metody `__repr__`,
 która jest użyteczna przy np. debuggowania albo czytaniu logów.
 - `django_robust_template.J024` - wyświetla ostrzeżenie jeżeli model z aplikacji nie definiuje metody `get_absoulte_url`.
 Metoda `get_absoulte_url` sprawia, że aplikacja lepiej współgra z django.

Powyższa lista zawiera sprawdzania, które ja *osobiście* uważam za przydatne/poprawiające jakość kodu.
Jeżeli uważasz dane sprawdzenie za niepotrzebne/zbyt rygrystyczne możesz usunąc je bezpośrednio w `checks.py`
albo wyłączyć w `settings.py` w poniższy sposób:

```python
SILENCED_SYSTEM_CHECKS = [
    'models.J019',
]
```


# Domyślny design UI

![Podgląd domyślnego designu UI](preview.png)

