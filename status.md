# Estado de la auditoría de dependencias

Última actualización: 2026-05-08

## Resumen en una línea

**0 CVEs conocidas** (de 43 al inicio). Stack al día: Flask 3 / Werkzeug 3 / SQLAlchemy 2 / Python 3.12 sobre alpine 3.20. Build Docker y smoke test runtime verdes.

## Lo hecho — historial de merges en `master`

Los pasos están mergeados a `master`. Cada merge es revertible de forma aislada con `git revert -m 1 <sha>`.

| Paso | Merge SHA | Cierre | Notas |
|---|---|---|---|
| 1  — low-risk bumps     | `7df68d4` | 22 CVEs | certifi/cryptography(44)/jinja2/requests/setuptools/gunicorn/python-ldap/configobj/zipp/lxml(5)/jquery-validation |
| 2  — Authlib            | `913c116` | 8 CVEs  | 1.2.0 → 1.6.11 + limpieza de kwargs OAuth1 muertos |
| 1B — trailing CVEs      | `5c5fc9c` | 6 CVEs  | cryptography(46.0.7)/lxml(6)/pyasn1(0.6)/pytest(9)/requests(2.33) |
| 3  — base image         | `a1c5151` | EOL OS  | alpine 3.17 → 3.20, Python 3.10 → 3.12, cffi 2.0 |
| 4  — Flask 3 stack      | `2c681b8` | 7 CVEs  | Flask/Werkzeug/Flask-SQLAlchemy/SQLAlchemy/Flask-Migrate + drop Flask-SSLify + retirada de `distutils` |

## Validado vs. no validado

**Validado en el smoke test del paso 4** (dentro del contenedor `pda-step4-test`):

- `docker build -f docker/Dockerfile` limpio
- 16 migraciones de Alembic aplican
- gunicorn 22 arranca 4 workers
- `GET /ping` → 200
- `GET /login` → 200
- `GET /dashboard` → 308 (redirige a login, esperado para usuario no autenticado)
- `GET /static/generated/main.css` → 200 (Flask-Assets bundling vivo)

**NO validado** — necesita un entorno externo:

- Login OAuth real (Google, GitHub, Azure, OIDC). Riesgo principal del paso 2.
- Login SAML real. Riesgo del paso 4 (Flask-Session 0.8 reordenado).
- Login LDAP real. Riesgo del paso 1B (`pyasn1` 0.4 → 0.6 cambió módulos).
- Escritura contra PDNS API (zonas, registros). Riesgo bajo, no se tocó esa superficie.

Si alguno de estos rompe, el `git revert -m 1 <sha>` del paso correspondiente lo deshace sin tocar los demás.

## Pendientes ordenados por prioridad

1. **Probar los login flows** (OAuth/SAML/LDAP) en el entorno real cuando haya ventana. Esto es lo único que cierra de verdad la auditoría.
2. **Pin estricto de `dnspython` y `jsonschema`**. Hoy son `dnspython>=2.3.0` y `jsonschema[format]>=2.5.1,<4.0.0`. Pip-audit warns y la build no es reproducible 100%. Sustituir por pins exactos (jsonschema sigue atado a `<4` por bravado-core).
3. **`Model.query.get(id)` (16 sitios)** → `db.session.get(Model, id)`. SQLAlchemy 2 emite `LegacyAPIWarning`; sustituible mecánicamente. Bajo riesgo.
4. **Escapes inválidos `'\.'`** en `powerdnsadmin/models/domain.py:485,491,496,502` y `powerdnsadmin/lib/utils.py` (mismo patrón). Hoy `SyntaxWarning`, **error en Python 3.14**. Una pasada de `r'...'` lo arregla todo.
5. **Frontend obsoleto** (no bloquea pero envejece): AdminLTE 3 / Bootstrap 4 (EOL enero 2024) / `summernote` con XSS sin parche / `icheck` abandonado. Decisión grande: mantener parcheado o saltar a AdminLTE 4 + Bootstrap 5.
6. **`Model.query` (181 sitios) y `db.session.query` (24 sitios)** — refactor a `db.session.execute(select(Model))`. Trabajo grande, **0 valor de seguridad**, sólo silencia warnings. Sólo si se va a tocar esos archivos por otra razón.
7. **Migrar a `pip-tools`/`uv`** con hashes para builds reproducibles. Mejora higiene; no es urgente.

## Comandos útiles para retomar

```bash
# Re-correr la auditoría desde cero (debería decir "No known vulnerabilities")
sed -E -e 's/^--use-feature=[^ ]+ +//' \
       -e 's/^dnspython>=2\.3\.0/dnspython==2.3.0/' \
       -e 's|^jsonschema\[format\]>=2\.5\.1,<4\.0\.0.*|jsonschema[format]==2.5.1|' \
       requirements.txt > /tmp/req-audit.txt
~/.local/bin/pip-audit -r /tmp/req-audit.txt --disable-pip --no-deps

# Build Docker + smoke test (puerto 19191 libre)
docker build -f docker/Dockerfile -t pda-step4-test .
docker run -d --name pda-smoke -e SECRET_KEY=test -p 19191:80 pda-step4-test
sleep 6 && curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:19191/ping
docker rm -f pda-smoke

# Auditoría frontend
npx --yes -p yarn yarn audit --groups dependencies | tail -40

# Revertir un paso concreto (ejemplo: paso 4)
git revert -m 1 2c681b8
```

## Imágenes locales sobrantes

Quedaron imágenes Docker de prueba en local. Se pueden quitar:

```bash
docker rmi pda-step3-test pda-step4-test 2>/dev/null
```

## Cosas que descubrimos por el camino y conviene recordar

- El Dockerfile reescribe `powerdnsadmin/assets.py` durante la build (no esperes que el archivo del repo refleje lo que va en el contenedor).
- Tests de integración requieren `docker-compose -f docker-compose-test.yml up`; los unit tests pueden correr standalone con `pytest tests/unit`.
- La distinción entre `app.config` (estático, boot) y la tabla `Setting` (mutable en runtime, donde viven `pdns_api_url`/`pdns_api_key`) es crítica al leer el código — está documentada en `CLAUDE.md`.
