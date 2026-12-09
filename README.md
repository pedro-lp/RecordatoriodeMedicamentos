# Recordatorio de Medicamentos (proyecto escolar, 2020–2021)

> **Archivado (9-dic-2026).** Esta es la app escolar de 2021 y ya no se mantiene.
> La nueva versión, reescrita desde cero en Kotlin + Jetpack Compose, vive en
> [pedro-lp/recordatorio-medicamentos](https://github.com/pedro-lp/recordatorio-medicamentos) (repo privado del equipo).

App Android para recordar la toma de medicamentos, con roles de Tutor y Paciente, hecha como proyecto escolar por `pedro-lp`, `Luis-Duque` y `Alexis-Catalan`.

**Estado:** sin mantenimiento desde enero de 2021. Apunta a Android 10 (API 29) y no compila con las herramientas actuales.

## Llaves
Desde el 8-dic-2026 las llaves ya no están en el repositorio:
- `app/google-services.json` (Firebase) está en `.gitignore`. La base de Firebase del proyecto está desactivada.
- `app/src/main/res/values/google_maps_api.xml` tiene `PON_AQUI_TU_LLAVE_DE_MAPS` en lugar de la llave.

Las llaves anteriores siguen en el historial de git: se deben dar de baja o restringir en Google Cloud.
