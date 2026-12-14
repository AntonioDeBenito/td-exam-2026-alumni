# Examen Tecnologías de Digitalización: convocatoria de abril 2026

Examen de la asignatura **Tecnologías de Digitalización (Cloud Computing)**. Consta de un cuestionario teórico y de una parte práctica en la que se despliegan en **Google Kubernetes Engine (GKE)** tres microservicios: `api-gw`, `router` y `backend-storage`.

## Instrucciones Generales

* **Modalidad:** Individual.
* **Duración:** 2 horas.
* **Puntuación:** Teoría 4 puntos, práctica 6 puntos (reparto orientativo).
* **Entrega:** El repositorio con todos los cambios y capturas de pantalla de la consola web de Google Cloud, de GitHub Actions y del terminal.
* **Seguridad:** No subir al repositorio claves de service account ni ficheros de estado.
* **Al terminar:** Eliminar el balanceador y los volúmenes, y destruir la infraestructura.

## Requisitos Previos

1.  Proyecto de Google Cloud `imat-td-2026-<TU_ID>`.
2.  Trabajar en la rama `simulacro` del **fork** del repositorio. El workflow debe lanzarse al hacer push a esa rama.
3.  No consultar otras ramas del repositorio.
4.  Las APIs, las service accounts y sus permisos forman parte del examen.
5.  Desplegar en el namespace `default`. No modificar el código de los microservicios.

---

## Parte teórica (4 puntos)

Responder al cuestionario `examen_td_2026_abril.md`. Cada pregunta puntúa solo si se marcan todas las opciones correctas.

---

## Parte práctica: Retos (Challenges)

### Challenge 1: Los cimientos (1 punto)
**Objetivo:** Crear el clúster con Terraform.
* **Tarea:** Completar `terraform/` y aplicarlo.
* **Ubicación:** región `us-central1`, zona `us-central1-a`, red `default`.
* **Clúster:** zonal, llamado `<tu-nombre>-td2026`.
* **Node pool:** 2 nodos `e2-small`.
* **IMPORTANTE:** no añadir ningún `default` en `variables.tf`; los valores van en `terraform.tfvars`.

### Challenge 2: La puerta de entrada (1 punto)
**Objetivo:** Desplegar el API gateway y exponerlo al mundo exterior.
* **Tarea 1:** Completar el Deployment `deploy-api`, con **2 réplicas**.
* **Tarea 2:** Completar el Service `svc-api`, accesible desde Internet en el **puerto 80**.dd

### Challenge 3: Para toda la vida… (1,5 puntos)
**Objetivo:** Desplegar los servicios con estado.
* **Tarea 1:** Completar el StatefulSet `sts-router`, con 1 réplica.
* **Tarea 2:** Completar el StatefulSet `sts-storage`, con 1 réplica.
* **Volúmenes:** cada réplica tiene su propio disco de **1Gi**, aprovisionado dinámicamente, de modo `ReadWriteOnce` y montado en `/data`.

### Challenge 4: Que se encuentren (1 punto)
**Objetivo:** Comunicar los microservicios entre sí.
* **Tarea:** Completar los Services `svc-router` y `svc-storage`, accesibles solo desde dentro del clúster.

### Challenge 5: Sin tocar la consola (1 punto)
**Objetivo:** Automatizar el despliegue con GitHub Actions.
* **Variables:** `GCP_PROJECT_ID`, `GKE_CLUSTER` y `GKE_ZONE`.
* **Secreto:** `GCP_SA_KEY`.
* **Tarea 1:** Construir y subir las tres imágenes a `gcr.io`, con las etiquetas `$GITHUB_SHA` y `latest`.
* **Tarea 2:** Añadir todas las líneas necesarias para desplegar la aplicación.

### Challenge 6: La prueba del algodón (0,5 puntos)
**Objetivo:** Demostrar que la aplicación funciona.
* **Tarea:** Crear 6 usuarios y consultarlos.
    `curl -X POST http://<IP>/user/1 -H "Content-Type: application/json" -d '{"name":"Ana","age":22}'`
* **Prueba de validación:** escalar `sts-storage` a 3 réplicas, crear 6 usuarios más y explicar cómo se reparten. Borrar un Pod de storage y comprobar que sus usuarios siguen disponibles.

---

## Estructura de entrega
- `/terraform`: Ficheros de infraestructura.
- `/k8s`: Manifiestos de Kubernetes.
- `/.github/workflows`: Workflow de despliegue.
- `/screenshots`: Capturas numeradas.
