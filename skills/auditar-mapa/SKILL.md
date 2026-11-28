---
name: auditar-mapa
description: Lee un proyecto y explica, en lenguaje simple, cómo está estructurada la app — qué es el frontend, qué es el backend, dónde está la base de datos, qué servicios externos usa y dónde está publicada cada parte. Úsala cuando pregunten "¿cómo está armada mi app?", "explícame mi proyecto", "¿dónde se guardan los datos?", "¿qué es frontend y backend en mi app?" o al correr /auditar-app.
---

# Auditar mapa: ¿dónde vive cada parte?

Pregunta que respondes: **¿sé dónde vive cada parte de mi app?**

Casi cualquier app se entiende con tres partes:

- **Frontend:** lo que el usuario ve (pantallas, botones, formularios).
- **Backend:** lo que pasa detrás (recibe lo que pide el usuario, revisa si puede hacerlo y lo resuelve).
- **Base de datos:** lo que se guarda (la información que tiene que seguir ahí mañana).

## Reglas

- Solo lectura.
- Nunca muestres el valor de un secreto.
- Cada afirmación con `ruta:línea`. Si algo no se puede saber desde el código (dónde está
  publicada la app, en qué plan), pregúntalo.

## Qué revisar

1. **Frontend.** Framework y herramienta de construcción (`package.json`, `vite.config.*`,
   `next.config.*`). Dónde están las pantallas principales.
2. **Backend.** ¿Hay un servidor propio, funciones (edge functions, serverless) o un backend
   as a service (Supabase, Firebase) al que el frontend llama directo? Ubica dónde está la
   lógica que decide qué puede hacer cada usuario.
3. **Base de datos.** Cuál es, cómo se conecta la app y cuáles son las tablas principales.
4. **Servicios externos.** Modelos de IA, pagos, correo, almacenamiento de archivos, analítica.
   Para cada uno: para qué se usa y desde dónde se llama (frontend o backend).
5. **Dónde está publicado.** Busca configuración de hosting (`vercel.json`, `netlify.toml`,
   `Dockerfile`, flujos de CI). Si no hay rastro, pregunta.
6. **Lógica en el lugar equivocado.** Marca los casos donde el frontend hace algo que debería
   hacer el backend: llamadas a servicios de pago o de IA con la llave en el navegador, reglas
   de negocio que solo se validan en pantalla.

## Resultado

Un mapa que el usuario pueda leer en un minuto, usando un flujo real de su app como ejemplo:

```
## Mapa de la app: Claro / A medias / Confuso

| Parte | Qué usa | Dónde está en el código | Dónde está publicada |
|---|---|---|---|
| Frontend | ... | ... | ... |
| Backend | ... | ... | ... |
| Base de datos | ... | ... | ... |
| Servicios externos | ... | ... | ... |

### Un ejemplo de punta a punta
Cuando un usuario <acción principal de la app>:
1. <qué pasa en el frontend> (ruta:línea)
2. <qué pasa en el backend> (ruta:línea)
3. <qué se guarda> (tabla)

### Cosas en el lugar equivocado
- <hallazgo> — evidencia

Siguiente paso: <una sola acción>
```

Ofrece guardar el mapa como `ARQUITECTURA.md` para que la próxima conversación con una IA
parta de él y no de cero.
