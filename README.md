# Crear una copia de la plantilla (tu marca)

La plantilla vive en: [`Maskeit/template-api-test-ai`](https://github.com/Maskeit/template-api-test-ai). Contiene solo `brand/` y el workflow que construye una imagen Docker privada a partir del core open source. Una copia nueva solo cambia la marca, el nombre del repo/imagen y las variables de entorno.

## 1. Crear el repo desde la plantilla

**Con la CLI de GitHub:**

```bash
gh repo create Maskeit/<nombre-tu-proyecto>-deploy \
  --template Maskeit/template-api-test-ai \
  --private --clone
cd <nombre-tu-proyecto>-deploy
```

**Desde la web:** abre el repo `template-api-test-ai` → botón verde **Use this template** → **Create a new repository**, elige tu perfil como propietario, ponle nombre y márcalo como **Private**.

> La plantilla copia los archivos, **no** el historial ni los secrets/variables de Actions. No hagas push hasta configurar el workflow, o el primer build fallará.

## 2. Cambiar la marca

- Edita `brand/` (logo, nombre, textos, colores).
- Actualiza el README del repo nuevo.

## 3. Configurar el workflow

- Revisa que el nombre de la imagen use el nombre del repo nuevo (idealmente `${{ github.repository }}`, en minúsculas) y no uno escrito a mano.
- Crea en el repo nuevo (Settings → Secrets and variables → Actions) lo que use el workflow, por ejemplo `NEXT_PUBLIC_SITE_URL` (build-arg, es público).
- Define qué versión del core se usa (`core_ref`). Recomendado: un **tag** del core (`v1.x`), no `main`.
- Nunca pongas secretos (API keys, `DATABASE_URL`) como build-args: van solo como variables de entorno en el servidor.

## 4. Construir la imagen

Haz push a `main`. El workflow clona el core, añade `brand/`, construye la imagen y la publica en GHCR (privada):

```
ghcr.io/<usuario>/<tu-proyecto>-deploy:latest
ghcr.io/<usuario>/<tu-proyecto>-deploy:<hash-del-commit>
```

> El workflow construye para `linux/amd64` (la arquitectura del VPS). Si usas un Mac con Apple Silicon, ver "Probar en local".

## 5. Producción (Coolify / VPS)

**No ejecutes `docker pull` ni uses `template-local/`.** Coolify descarga la imagen solo.

1. Nueva aplicación de tipo **Docker Image** con `ghcr.io/<usuario>/<tu-proyecto>-deploy`.
2. Tag: `latest`, o mejor un hash/versión fija para poder hacer rollback.
3. Credenciales del registro: usuario de GitHub + token classic con `read:packages` (el paquete es privado).
4. Variables de entorno, entre ellas `DATABASE_URL=postgresql://usuario:clave@host:5432/base` (PostgreSQL), y las claves de IA, autenticación, etc.
5. Despliega. La app aplica las migraciones de Prisma al arrancar.

Para actualizar: cambia el tag o redespliega con `latest`.

## 6. Probar en local (opcional)

Solo para verificar que la copia arranca con la marca nueva. Usa `template-local/docker-compose.yml`.

**a) Token de GitHub**

1. https://github.com/settings/tokens → Generate new token (**classic**).
2. Permiso solo **`read:packages`**. Copia el token al generarlo.
3. Inicia sesión en Docker:

```bash
echo TU_TOKEN | docker login ghcr.io -u <usuario> --password-stdin
```

**b) Variables** (`template-local/.env`, no lo subas al repo):

```env
IMAGE=ghcr.io/<usuario-en-minusculas>/<cliente>-deploy
# APP_TAG=latest            # o el hash de un build concreto
# PLATFORM=linux/amd64      # valor por defecto
# ...más las variables que tenga la app en producción (claves de IA, secretos de auth, etc.)
```

No pongas `DATABASE_URL` aquí: el compose ya la define apuntando a su propio PostgreSQL (`db`).

**c) Levantar**

```bash
cd template-local
docker compose pull app
docker compose up
```

Abre http://localhost:3000.

**d) Notas**

- **Mac con Apple Silicon:** la imagen es `amd64`; el compose la ejecuta con emulación (`platform: linux/amd64`). Es más lenta y Prisma puede dar errores raros bajo emulación. Si quieres imágenes nativas, el workflow debe construir también `linux/arm64`.
- **Actualizar:** con `latest`, ejecuta `docker compose pull app && docker compose up -d`. Sin el `pull`, Docker reutiliza la imagen descargada.
- **Base limpia:** `docker compose down -v` borra el volumen de PostgreSQL.
- **`NEXT_PUBLIC_*`** se incrustan al construir la imagen: no se cambian con `.env` en runtime. Si algo redirige al dominio de producción, es por eso.
- **Error P1013** (la URL debe empezar con `postgresql://`): indica que `DATABASE_URL` no es de PostgreSQL (por ejemplo `file:/data/app.db`). Esta imagen usa PostgreSQL.

## Resumen rápido

| Paso | Dónde | Qué haces |
|---|---|---|
| 1 | GitHub | Crear repo desde la plantilla |
| 2 | Repo | Editar `brand/` |
| 3 | GitHub Actions | Ajustar nombre de imagen, `core_ref`, secrets |
| 4 | GitHub | Push a `main` → imagen en GHCR |
| 5 | Coolify | App "Docker Image" + credenciales + variables (sin `pull` manual) |
| 6 | Local (opcional) | Token → `template-local/` → `docker compose pull && up` |