## Flujo del pipeline `ci-cd.yml`

El pipeline se ejecuta con cada push a `main` y lleva el código hasta producción en seis jobs encadenados. `build` va primero; `test` y `security` corren en paralelo cuando termina; si ambos pasan, `build-push` crea y publica la imagen; después se despliega en staging y en producción.

Si un job falla, los siguientes no se ejecutan. Un nuevo push cancela la ejecución anterior de la misma rama (`concurrency`), y los permisos por defecto son de solo lectura.

## Etapas del pipeline

| Job | Depende de | Qué hace |
| --- | --- | --- |
| `build` | — | Compila y empaqueta el jar con `./mvnw package` y lo sube como artifact (`app-jar`). |
| `test` | `build` | Ejecuta los tests con `./mvnw test`. |
| `security` | `build` | Busca secretos filtrados (Gitleaks), vulnerabilidades y malas configuraciones (Trivy) y analiza el código (CodeQL). |
| `build-push` | `build`, `test`, `security` | Descarga el jar, construye la imagen con buildpacks, la escanea con Trivy y la sube a ECR con el SHA del commit como etiqueta. |
| `deploy-staging` | `build-push` | Despliega la imagen en ECS (staging) y marca el commit con el tag `staging`. |
| `deploy-prod` | `build-push`, `deploy-staging` | Hace lo mismo en producción, tras la aprobación manual del environment `production`. |

Los despliegues reutilizan `deploy.yml`, y los pasos de Java y AWS están en acciones compuestas (`.github/actions`), por lo que no se repite código.
