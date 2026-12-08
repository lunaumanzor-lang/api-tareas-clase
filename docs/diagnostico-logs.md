# Laboratorio de prácticas operativas DevOps

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-ops` | https://github.com/lunaumanzor-lang/api-tareas-clase/tree/lab-ops |
| Ejecución completa en verde, con el resumen y el artefacto de logs | https://github.com/lunaumanzor-lang/api-tareas-clase/actions/runs/47378961244 |
| Ejecución detenida por un quality gate | https://github.com/lunaumanzor-lang/api-tareas-clase/actions/runs/47418693630 |

## 2. Diagnóstico con logs (casos 1 a 3)

### Caso 1

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
salida_smoke.txt:
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server
SMOKE FALLO: /health no responde

logs_contenedor.txt:
ModuleNotFoundError: No module named 'app'
[2026-11-01 20:02:55 +0000] [1] [ERROR] Worker (pid:7) exited with code 3.
[2026-11-01 20:02:55 +0000] [1] [ERROR] Reason: Worker failed to boot.
```

**Causa probable:** Imagen. Gunicorn arranca, pero el worker no encuentra el paquete `app` (`ModuleNotFoundError`), se apaga y el contenedor se detiene; por eso no hay nada escuchando en el puerto 8080. En el `Dockerfile`, `COPY app/ .` copia el contenido de `app/` directo en el `WORKDIR` (`/app`) en lugar de la carpeta, así que no existe `/app/app/` y `app:create_app()` no se puede importar.

**Corrección:** En el `Dockerfile`, cambiar `COPY app/ .` por `COPY app/ app/`.

**Control:** El paso «Esperar health check del contenedor» lo habría detectado antes del smoke test: el contenedor nunca llega a `healthy` y el fallo queda señalado como un problema de arranque. Los logs del contenedor guardados como artefacto (`if: always()`) muestran el traceback sin entrar al servidor.

### Caso 2

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
salida_smoke.txt:
OK /version -> {"ambiente":"staging","version":"dev"}
SMOKE FALLO: se esperaba la version 3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e

logs_contenedor.txt:
2026-11-01 20:04:27,646 INFO api_tareas Iniciando API de tareas version=dev ambiente=staging token_configurado=si
```

**Causa probable:** Pipeline, en el paso de construcción de la imagen. La API arranca y responde, pero reporta `version=dev`, el valor por defecto de `ARG APP_VERSION=dev` del `Dockerfile`. Al «simplificar» el `docker build` se quitó `--build-arg APP_VERSION="$GITHUB_SHA"`, así que la imagen no lleva el SHA del commit y no se puede saber qué versión corre.

**Corrección:** Volver a pasar `--build-arg APP_VERSION="$GITHUB_SHA"` en el `docker build` del job `empaquetar`.

**Control:** El smoke test con `VERSION_ESPERADA: ${{ github.sha }}`, que es el que lo detectó: sin esa comprobación el despliegue habría terminado en verde sin trazabilidad. La etiqueta `org.opencontainers.image.revision` y el resumen del despliegue también permiten comparar la versión esperada con la desplegada.

### Caso 3

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
logs_contenedor.txt:
2026-11-01 20:04:35,502 INFO api_tareas Iniciando API de tareas version=3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e ambiente=produccion token_configurado=no
2026-11-01 20:04:41,010 INFO api_tareas POST /tareas -> 201

salida_smoke.txt:
Smoke test superado
```

**Causa probable:** Configuración del ambiente. La API de producción arrancó con `token_configurado=no`: el secreto `API_TOKEN` no existe en el environment `produccion` (o tiene otro nombre). Sin token configurado, `POST /tareas` no exige autorización, así que cualquiera puede crear tareas. El smoke test pasa porque solo comprueba que la API responde y su versión, no que esté protegida.

**Corrección:** Crear el secreto `API_TOKEN` en Settings → Environments → `produccion`, con ese nombre exacto, y volver a desplegar. Revisar las tareas creadas por terceros.

**Control:** Que el despliegue en producción falle si el log de arranque dice `token_configurado=no` (por ejemplo, `docker logs api | grep -q token_configurado=si`), o que el smoke test compruebe que `POST /tareas` sin token responde `401`.

## 3. Uso de IA

Se usó Claude (Anthropic) para guiar los pasos del laboratorio y revisar el análisis de los logs; el diagnóstico de cada caso se comprobó con los archivos del zip.