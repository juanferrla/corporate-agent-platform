# Corporate Agent Platform

Despliegue local unificado de Langflow, LangGraph/LangChain, LiteLLM y Langfuse. No requiere clonar Langfuse ni combinar archivos Compose.

## Instalación nueva

```bash
cp .env.example .env
```

Completa todos los secretos obligatorios de .env con valores únicos (por ejemplo, `openssl rand -hex 32`). ENCRYPTION_KEY debe tener 64 caracteres hexadecimales. Usa secretos hexadecimales para evitar problemas con URLs de conexión. LITELLM_API_KEY debe ser una clave válida del gateway; para una prueba inicial puede coincidir con LITELLM_MASTER_KEY, pero en producción usa una clave virtual restringida. Adapta litellm/config.yaml al proveedor de modelos.

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

| Servicio | URL local |
|---|---|
| Langflow | http://localhost:7860 |
| LangGraph | http://localhost:2024/docs |
| LiteLLM | http://localhost:4000 |
| Langfuse | http://localhost:3000 |
| MinIO | http://localhost:9091 |

Desde Langflow usa un componente compatible con OpenAI: URL http://litellm:4000/v1, modelo corporate-default y una clave virtual autorizada. Crea un proyecto en Langfuse y configura LANGFUSE_PUBLIC_KEY y LANGFUSE_SECRET_KEY en .env; después ejecuta `docker compose up -d --force-recreate agent-api`. El tracing de Langflow requiere configuración adicional.

## Actualizar un despliegue existente

Antes de sustituir el Compose antiguo, realiza copias de seguridad y revisa `docker compose ls`, `docker volume ls`, las versiones de las imágenes y los nombres reales de volúmenes del proyecto anterior. Se conservan los nombres lógicos de servicios y volúmenes de LiteLLM, Langflow y del Compose oficial de Langfuse; esto no garantiza reutilización si el nombre del proyecto o los volúmenes anteriores difieren.

Conserva las credenciales, SALT, ENCRYPTION_KEY y versiones exactas que ya utilizas; no regeneres secretos de una instalación existente. Si PostgreSQL usa una versión mayor diferente, no arranques la imagen nueva sobre el volumen antiguo. Revisa también la compatibilidad de ClickHouse y Langfuse antes de actualizar versiones. Completa las variables nuevas en tu .env. Detén el stack anterior sin -v, usando sus archivos originales, y arranca con el Compose unificado cuando hayas verificado los volúmenes.

## Operación

```bash
docker compose logs -f langfuse-worker
docker compose restart langflow
docker compose down
```

No uses down -v salvo que quieras eliminar los datos. Los modelos locales se mantienen externos, accesibles desde LiteLLM mediante host.docker.internal si están configurados. Los puertos de interfaz se limitan a localhost; para acceso remoto usa SSH o un proxy seguro. Las tres instancias PostgreSQL se mantienen separadas para evitar una migración. LiteLLM sigue siendo el único gateway; se omite el gateway opcional de Langfuse. LangGraph dev no es un servidor productivo. Fija versiones validadas para producción. La imagen MinIO es configurable si el registro presenta problemas de TLS.

Fuente de la configuración de Langfuse: https://github.com/langfuse/langfuse/blob/main/docker-compose.yml (adaptada al stack corporativo). Validación de ejecución pendiente.
