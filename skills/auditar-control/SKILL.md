---
name: auditar-control
description: Revisa si el equipo realmente controla su app — si el código está en un repositorio propio, si la base de datos vive en una cuenta a la que pueden entrar, si el esquema está versionado y si hay backups. Pensada para prototipos hechos en Lovable, Replit, Bolt, v0 u otras herramientas no-code. Úsala cuando pregunten "¿mi app es realmente mía?", "¿puedo salir de Lovable?", "¿dónde están mis datos?" o al correr /auditar-app.
---

# Auditar control: ¿la app es tuya?

Pregunta que respondes: **¿tengo acceso directo a mis datos y a mi código?**

Si no puedes entrar a tu base de datos ni descargar tu código, todavía no tienes un producto.
Esto va antes que cualquier mejora.

## Reglas

- Solo lectura: no cambies archivos, remotos de git ni configuración.
- Nunca muestres el valor de un secreto; indica archivo y nombre de variable.
- Cada hallazgo con `ruta:línea`. Lo que no se ve desde el código, pregúntalo.

## Qué revisar

### 1. Código

- ¿Hay repositorio git? (`git rev-parse --is-inside-work-tree`)
- ¿Tiene un remoto? (`git remote -v`) ¿Apunta a una cuenta u organización del equipo, o a una
  de la herramienta que generó la app?
- ¿Hay cambios sin guardar o sin subir? (`git status --short`, `git log origin/HEAD..HEAD --oneline`)
- ¿El proyecto se puede levantar fuera de la plataforma de origen? Busca dependencias o
  archivos propios de esa plataforma (por ejemplo `lovable-tagger`, `.replit`, `.bolt/`) y di
  si son un bloqueo o solo un rastro.

### 2. Datos

- ¿Qué base de datos usa y cómo se conecta? Busca la URL o el identificador del proyecto en
  los archivos de configuración y de entorno (`.env*`, `supabase/config.toml`, clientes de
  base de datos).
- **Pregunta al usuario:** ¿puedes entrar al panel de esa base de datos con una cuenta tuya?
  ¿El proyecto está a tu nombre o lo administra la herramienta con la que hiciste el prototipo?
- ¿El esquema (la forma en que se organizan los datos) está versionado en el repositorio?
  Busca carpetas de migraciones (`supabase/migrations/`, `prisma/`, `drizzle/`, `migrations/`).
  Si no existen, el esquema solo vive en el panel del proveedor.

### 3. Respaldo

- **Pregunta al usuario:** ¿hay backups automáticos activados? ¿Alguna vez probaron restaurar uno?
- ¿Hay archivos subidos por usuarios (imágenes, documentos)? ¿Dónde se guardan y quién
  controla ese almacenamiento?

### 4. Accesos del equipo

- **Pregunta al usuario:** ¿cuántas personas tienen acceso de administrador al repositorio, a
  la base de datos y al hosting? Si es una sola, ese es un riesgo: nómbralo.

## Resultado

```
## Control de datos y código: Listo / A medias / Falta

| Qué | Estado | Evidencia |
|---|---|---|
| Código en repositorio propio | ... | ... |
| Base de datos en cuenta propia | ... | ... |
| Esquema versionado | ... | ... |
| Backups | ... | ... |
| Más de una persona con acceso | ... | ... |

Siguiente paso: <una sola acción, la más urgente>
```

Si la base de datos está dentro de la plataforma de origen y el equipo no tiene acceso, el
siguiente paso es siempre el mismo: crear un proyecto propio y llevar ahí el esquema y los
datos. Explica el orden (esquema primero, datos después, cambiar la conexión al final) sin
ejecutarlo.
