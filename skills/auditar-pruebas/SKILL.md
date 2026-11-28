---
name: auditar-pruebas
description: Revisa cómo una app evita romper lo que ya funcionaba al lanzar cambios — si tiene pruebas, si hay pruebas end-to-end de los flujos críticos, si se ejecutan antes de publicar y si existe una versión de prueba antes de producción. Propone los primeros flujos a probar. Úsala cuando pregunten "¿cómo evito romper mi app?", "¿necesito tests?", "¿qué debería probar primero?", "cada vez que cambio algo se rompe otra cosa" o al correr /auditar-app.
---

# Auditar pruebas: ¿lanzas sin romper?

Pregunta que respondes: **¿cómo sé que lo nuevo no rompió lo que ya funcionaba?**

Una **regresión** es algo que funcionaba y deja de funcionar después de un cambio. Las
**pruebas end-to-end** la detectan: un robot usa la app como lo haría un usuario (hace clic,
navega, pide cosas, revisa el resultado) antes de cada lanzamiento.

## Reglas

- Solo lectura. No instales herramientas ni escribas pruebas sin que el usuario lo pida.
- Puedes ejecutar las pruebas existentes solo si el usuario lo autoriza y no tocan datos reales.
- Cada hallazgo con `ruta:línea`.
- Sé proporcional a la etapa: con menos de 10 usuarios, cero pruebas no es una emergencia;
  con 100 o más, sí conviene cubrir los flujos críticos.

## Qué revisar

1. **Qué pruebas existen.** Busca archivos de prueba (`*.test.*`, `*.spec.*`, carpetas `tests/`,
   `e2e/`) y herramientas configuradas (Playwright, Cypress, Vitest, Jest). ¿Cuántas hay y qué
   cubren? ¿Son reales o son los ejemplos que trajo la plantilla?
2. **Flujos críticos.** Identifica, leyendo la app, las 3 acciones sin las cuales el producto
   no sirve (por ejemplo: registrarse, generar el documento principal, pagar). ¿Alguna prueba
   recorre cada una de punta a punta?
3. **Cuándo se ejecutan.** ¿Hay un flujo automático (`.github/workflows/`, configuración de CI)
   que corra las pruebas antes de publicar? ¿O dependen de que alguien se acuerde?
4. **Dónde se prueba un cambio antes de que lo vean los usuarios.** ¿Hay versiones de prueba
   por cada cambio (preview deployments), un ambiente de staging, o todo va directo a producción?
5. **Datos de prueba.** ¿Las pruebas usan una base de datos separada, o correrían contra los
   datos reales?
6. **Conexión con los specs.** Si hay specs con escenarios de aceptación, ¿existe una prueba
   por cada escenario? Cada escenario escrito es una prueba que no hay que inventar.

## Resultado

```
## Lanzar sin romper: Listo / A medias / Falta

| Qué | Estado | Evidencia |
|---|---|---|
| Pruebas de los flujos críticos | ... | ... |
| Se ejecutan antes de publicar | ... | ... |
| Versión de prueba antes de producción | ... | ... |
| Datos de prueba separados | ... | ... |

### Los 3 flujos que probaría primero
1. <flujo> — qué haría el robot paso a paso
2. ...
3. ...

Siguiente paso: <una sola acción>
```

No recomiendes "cobertura del 80%" ni pruebas unitarias de todo. Para una app que viene de un
prototipo, tres flujos end-to-end que se ejecutan antes de cada lanzamiento dan más seguridad
que cien pruebas pequeñas. Ofrece escribir la primera a partir de un escenario que describa el
usuario.
