---
name: auditar-observabilidad
description: Revisa si el equipo se entera de lo que pasa en su app — si mide qué hacen los usuarios (analítica de producto como PostHog), si registra errores del frontend y del backend, y si conoce su disponibilidad (de cada 100 pedidos, cuántos salen bien). Úsala cuando pregunten "¿cómo sé si mi app está fallando?", "¿cómo veo qué hacen mis usuarios?", "me entero de los errores porque me escriben", "¿qué métricas debería mirar?" o al correr /auditar-app.
---

# Auditar observabilidad: ¿te enteras antes que tus usuarios?

Pregunta que respondes: **¿mis usuarios están logrando lo que vinieron a hacer, y cómo lo sé?**

Hay dos lados:

- **Frontend, qué hace el usuario:** dónde hace clic, cuánto se queda, dónde se traba.
- **Backend, qué tan bien responde la app:** la **disponibilidad** es el porcentaje de pedidos
  que salen bien. Si de cada 100 pedidos falla 1, la disponibilidad es 99%.

## Reglas

- Solo lectura.
- Nunca muestres el valor de una llave.
- Cada hallazgo con `ruta:línea`. Los paneles y alertas viven fuera del código: pregunta por ellos.
- Cuida la privacidad: si la app graba sesiones o captura lo que escriben los usuarios, dilo y
  verifica que los campos sensibles estén ocultos.

## Qué revisar

### 1. Uso (frontend)

- ¿Hay una herramienta de analítica instalada (PostHog, Plausible, Google Analytics, Mixpanel)?
  Busca la dependencia y dónde se inicializa.
- ¿Se registran eventos de las acciones que importan, o solo visitas a páginas? Identifica la
  acción principal de la app y verifica si hay un evento cuando el usuario la completa y otro
  cuando falla.
- ¿Se identifica al usuario que inició sesión, para poder seguir su recorrido?

### 2. Errores

- ¿Los errores del frontend se envían a algún lugar (Sentry, PostHog, otro), o solo aparecen
  en la consola del navegador del usuario?
- ¿El backend registra los errores con contexto suficiente (qué pedido, qué usuario, qué
  falló)? Busca bloques que capturan un error y no hacen nada con él.
- ¿El usuario ve un mensaje útil cuando algo falla, o la pantalla se queda en blanco?

### 3. Disponibilidad (backend)

- ¿Se puede saber cuántos pedidos fallan? Revisa si el proveedor ya lo mide (los paneles de
  Supabase, Vercel y similares lo muestran) y **pregunta al usuario** si alguien los mira.
- **Pregunta al usuario:** ¿tienen una meta (por ejemplo 99%) y algún aviso cuando baja? ¿Cómo
  se enteraron del último problema: por una alerta o porque un usuario escribió?

### 4. Lo que cuesta

- Para apps que llaman a modelos de IA u otros servicios pagados: ¿se registra cuántas
  llamadas se hacen y cuánto cuestan? ¿Hay un límite o una alerta de gasto?

## Resultado

```
## Observabilidad: Listo / A medias / Falta

| Qué | Estado | Evidencia |
|---|---|---|
| Analítica de uso | ... | ... |
| Evento de la acción principal (éxito y fallo) | ... | ... |
| Registro de errores del frontend | ... | ... |
| Registro de errores del backend | ... | ... |
| Disponibilidad medida y con meta | ... | ... |

### Los 3 eventos que mediría primero
1. <evento> — qué pregunta responde

Siguiente paso: <una sola acción>
```

Sé proporcional: con pocos usuarios basta con analítica básica, un registro de errores y mirar
el panel del proveedor una vez por semana. Una meta de disponibilidad con alertas tiene sentido
cuando la app ya tiene uso diario.
