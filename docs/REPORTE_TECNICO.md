# Reporte técnico - Pipeline CI/CD de la API de tareas

> Autor o autora: Melissa Umanzor · Repositorio: https://github.com/lunaumanzor-lang/api-tareas-clase · Tag entregado: [`proyecto-final`](https://github.com/lunaumanzor-lang/api-tareas-clase/releases/tag/proyecto-final)

## 1. Resumen

El pipeline lleva cada cambio de la API de tareas desde un pull request hasta producción. En el pull request solo corre CI: lint con ruff y pruebas con cobertura mínima de 80 %. Al integrar en `main`, construye una imagen etiquetada con el SHA del commit, la publica en GHCR, la despliega en staging, espera el health check y verifica con un smoke test que corre esa versión. Producción repite el despliegue después de la aprobación de un revisor. Cada despliegue deja sus logs como artefacto y un resumen con commit, imagen y resultado.

## 2. Flujo del pipeline

```mermaid
flowchart LR
    D["push a main, pull request<br/>o Run workflow"] --> CI["CI<br/>instalar, validar, lint (ruff),<br/>pruebas con cobertura mínima 80 %"]
    CI -->|"solo push o Run workflow"| E["Empaquetar imagen<br/>ghcr.io/...:SHA"]
    E --> S["Desplegar en staging<br/>environment staging<br/>health check, smoke test con versión,<br/>logs y resumen"]
    S --> A{{"Aprobación del revisor<br/>environment produccion<br/>solo la rama main"}}
    A --> P["Desplegar en producción<br/>smoke test con versión y logs"]
    RB["Rollback (workflow aparte)<br/>Run workflow con un SHA"] --> RS["Staging con la imagen de ese SHA<br/>smoke test con versión y logs"]
```

## 3. Etapas y decisiones

| Etapa o job | Qué hace | Qué lo dispara | Decisión técnica y alternativa descartada |
|---|---|---|---|
| CI | Instala dependencias con versiones fijas (`requirements-dev.txt`), valida que el código compile y la app se cree, corre `ruff check .` y las pruebas con `--cov-fail-under=80`, y publica el reporte JUnit. | Push a `main`, pull request hacia `main` y Run workflow. | El lint corre antes de las pruebas para detener el pipeline lo antes posible. Se descartó solo advertir (por ejemplo con `|| true`): un gate que no termina con error no detiene nada. |
| Empaquetar imagen | Construye la imagen con `APP_VERSION` = SHA y las etiquetas OCI `revision` y `source`, y la publica en GHCR con el SHA como tag. | Push a `main` o Run workflow, con CI en verde (`needs: ci`). En pull request no corre. | Imagen etiquetada con el SHA del commit. Se descartó `latest`: se pisa en cada build, no se sabe qué versión corre y no hay a cuál volver en un rollback. |
| Desplegar en staging | Arranca la imagen con la configuración del environment `staging`, espera que Docker la marque `healthy`, corre el smoke test exigiendo que `/version` sea el SHA, guarda los logs y escribe el resumen. | Empaquetar en verde. Sin aprobación. | Se espera el health check antes del smoke test, para separar «no arrancó» de «arrancó pero responde mal». Se descartó un `sleep` fijo, que espera de más o de menos. |
| Desplegar en producción | Igual que staging con la configuración de `produccion`: smoke test con versión y logs. | Staging en verde y aprobación del revisor en el environment `produccion`, que solo acepta la rama `main`. | Entrega continua: una persona aprueba el paso a producción. Se descartó el despliegue continuo (sin aprobación) porque los cambios llegan a producción sin una revisión final. |
| Rollback (`rollback.yml`) | Valida un SHA de 40 caracteres, despliega en staging la imagen de ese SHA y verifica con el smoke test que corre esa versión. | Manual, con Run workflow. | Se vuelve a una imagen que ya existe en GHCR, sin reconstruir. A producción se vuelve corrigiendo hacia adelante (`git revert`, pull request y aprobación). Se descartó `git push --force` sobre `main`, que reescribe la historia y se salta la revisión. |

## 4. Configuración, variables y secretos

Solo nombres, nunca valores.

| Nombre | Tipo (variable o secreto) | Environment | Para qué sirve |
|---|---|---|---|
| `APP_ENV` | Variable | `staging` | Nombre del ambiente que reporta la API (`/version` y log de arranque). |
| `API_TOKEN` | Secreto | `staging` | Token que exige la API para crear y modificar tareas en staging. |
| `APP_ENV` | Variable | `produccion` | Nombre del ambiente que reporta la API en producción. |
| `API_TOKEN` | Secreto | `produccion` | Token que exige la API para crear y modificar tareas en producción. Distinto del de staging. |
| `GITHUB_TOKEN` | Secreto automático | (todos) | Iniciar sesión en GHCR para publicar y descargar la imagen. |

Los valores llegan al contenedor con `-e APP_ENV -e API_TOKEN` desde el entorno del paso, así que no quedan escritos en el YAML ni dentro de la imagen. El log de arranque muestra `token_configurado=si` o `no`, nunca el valor. El environment `produccion` tiene revisor obligatorio y la regla de que solo `main` despliega.

Permisos del `GITHUB_TOKEN` por job y por qué:

| Job | Permisos | Por qué |
|---|---|---|
| (por defecto, todo el workflow) | `contents: read` | Mínimo privilegio: si un job no declara nada, solo lee el código. |
| `ci` | `contents: read` | Solo lee el código para validarlo y probarlo. |
| `empaquetar` | `contents: read`, `packages: write` | Publica la imagen en GHCR. |
| `staging`, `produccion`, `rollback` | `contents: read`, `packages: read` | Solo descargan la imagen. |

## 5. Evidencia

| Evidencia | Enlace |
|---|---|
| Ejecución completa en verde (con aprobación de producción) | https://github.com/lunaumanzor-lang/api-tareas-clase/actions/runs/48216267738 |
| Imagen en GHCR con el tag del SHA | https://github.com/lunaumanzor-lang/api-tareas-clase/pkgs/container/api-tareas-clase |
| Ejecución con un fallo detenido por el pipeline | https://github.com/lunaumanzor-lang/api-tareas-clase/actions/runs/47418693630 |
| Ejecución del rollback | https://github.com/lunaumanzor-lang/api-tareas-clase/actions/runs/48217433195 |
| Pull request de un cambio que recorrió todo el flujo | https://github.com/lunaumanzor-lang/api-tareas-clase/pull/26 |

## 6. Fallos diagnosticados

### Import sin usar detenido por el lint

**Síntoma** (paso Lint del job CI, ejecución 47418693630):

```text
F401 [*] `os` imported but unused
 --> app/tareas.py:6:8
Found 1 error.
```

**Causa:** se agregó a propósito `import os` sin usar en `app/tareas.py`. `ruff check .` terminó con código distinto de 0, el paso Lint falló, las pruebas no corrieron y el check CI quedó en rojo. El paso «Publicar reporte de pruebas» también falló (`No files were found`), como consecuencia: sin pruebas no hay reporte.

**Corrección:** quitar el import. El pull request se cerró sin integrar.

**Control que lo evita ahora:** el paso Lint en CI. Con CI en rojo el pull request no se integra, y como `empaquetar` depende de CI (`needs: ci`), no se construye imagen ni se despliega nada.

### Imagen sin el paquete `app` (laboratorio de diagnóstico, caso 1)

**Síntoma:**

```text
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server
SMOKE FALLO: /health no responde
ModuleNotFoundError: No module named 'app'
[ERROR] Reason: Worker failed to boot.
```

**Causa:** en el `Dockerfile`, `COPY app/ .` copiaba el contenido de `app/` en el `WORKDIR` y no la carpeta, así que gunicorn no podía importar `app:create_app()` y el contenedor se detenía.

**Corrección:** `COPY app/ app/`.

**Control que lo evita ahora:** el paso «Esperar health check del contenedor» lo detecta antes del smoke test, y los logs del contenedor quedan como artefacto con `if: always()`.

## 7. Mejoras pendientes

- **Validar el token en producción:** hacer fallar el despliegue si el log de arranque dice `token_configurado=no`, o comprobar en el smoke test que `POST /tareas` sin token responde 401. Riesgo que atiende: si falta el secreto, la API queda abierta y cualquiera crea tareas, y hoy el smoke test igual pasa.
- **Rollback automático en producción:** un job después de `produccion`, con `if: failure() && needs.produccion.result == 'failure'`, que vuelva a desplegar la última versión en verde. Riesgo que atiende: producción caída mientras alguien lanza el rollback a mano.
- **Escaneo de vulnerabilidades de la imagen** (por ejemplo con Trivy) antes de publicarla. Riesgo que atiende: desplegar una imagen con vulnerabilidades conocidas.

## 8. Uso de herramientas de IA

- No se iso IA excepto para la explicación de comandos y errores, para lo cual se uso Claude (Anthropic).