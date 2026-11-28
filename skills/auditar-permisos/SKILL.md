---
name: auditar-permisos
description: Revisa quién puede ver y cambiar los datos de una app — llaves y secretos expuestos en el código o en el navegador, reglas de acceso a la base de datos (por ejemplo Row Level Security en Supabase), autenticación y acciones que solo se validan en el frontend. Es la revisión más urgente para una app abierta a internet. Úsala cuando pregunten "¿mi app es segura?", "¿mis datos están protegidos?", "revisa mis permisos", "¿tengo llaves expuestas?" o al correr /auditar-app.
---

# Auditar permisos: ¿quién puede ver y cambiar qué?

Pregunta que respondes: **si un desconocido abre mi app, ¿puede ver o cambiar datos que no son suyos?**

Las herramientas que generan apps priorizan que algo funcione y se vea bien. Los permisos son
la parte que el usuario no ve, y por eso es donde más huecos quedan.

## Reglas

- Solo lectura. No pruebes los huecos contra un sistema real: describe el riesgo a partir del
  código y la configuración.
- **Nunca muestres el valor de una llave, token o contraseña.** Indica archivo, línea y nombre
  de la variable.
- Cada hallazgo con `ruta:línea`. Lo que solo se ve en el panel del proveedor, pregúntalo.

## Qué revisar

### 1. Secretos expuestos

- Llaves escritas directamente en el código, en vez de en variables de entorno.
- Archivos `.env*` que estén versionados (`git ls-files | grep -i '\.env'`) o que hayan estado
  en el historial.
- **Llaves privadas que llegan al navegador.** En el frontend, toda variable con prefijo
  público (`VITE_`, `NEXT_PUBLIC_`, `PUBLIC_`) queda visible para cualquiera. Verifica que ahí
  solo haya llaves pensadas para ser públicas. Una llave de administrador de la base de datos
  (en Supabase, la `service_role`), de un proveedor de IA o de pagos en el frontend es un
  hallazgo crítico.

### 2. Reglas de acceso a la base de datos

- Si el frontend habla directo con la base de datos (Supabase, Firebase), las reglas de acceso
  son la única protección. Revisa las migraciones o reglas versionadas:
  - ¿Cada tabla con datos de usuarios tiene las reglas activadas (Row Level Security)?
  - ¿Las reglas limitan cada fila a su dueño, o permiten leer o escribir todo a cualquiera?
- Si las reglas no están en el repositorio, dilo: no se pueden auditar, y ese es el hallazgo.
  Pide al usuario que las revise en el panel o las exporte.

### 3. Autenticación y autorización

- ¿Qué rutas o funciones del backend se pueden llamar sin haber iniciado sesión?
- ¿El backend verifica quién hace el pedido, o confía en un identificador de usuario que envía
  el frontend?
- ¿Hay roles (administrador, usuario)? ¿Dónde se comprueban: en el backend o solo ocultando
  botones en pantalla?

### 4. Lo que cuesta dinero

- Funciones que llaman a un modelo de IA, envían correos o cobran: ¿se pueden invocar sin
  sesión o sin límite? Eso es una factura abierta.

## Resultado

```
## Permisos y datos: Listo / A medias / Falta

### Crítico (arreglar antes de sumar un usuario más)
- <hallazgo> — qué podría hacer un desconocido — evidencia: ruta:línea

### Importante
- ...

### No pude verificar desde el código
- <qué revisar en el panel del proveedor y cómo>

Siguiente paso: <una sola acción>
```

Si encuentras una llave privada expuesta, el siguiente paso es siempre rotarla (generar una
nueva y anular la anterior), no solo borrarla del código: una llave que estuvo en el
repositorio o en el navegador debe darse por comprometida.
