---
name: auditar-specs
description: Revisa si la intención del producto está escrita en el proyecto o solo vive en la cabeza del equipo y en chats pasados — specs, reglas de negocio, decisiones técnicas e instrucciones para la IA (AGENTS.md, CLAUDE.md). Propone el primer spec a escribir. Úsala cuando pregunten "¿cómo documento mi app?", "¿por dónde empiezo con specs?", "¿qué es spec-driven development para mi proyecto?", "la IA se inventa cosas en mi proyecto" o al correr /auditar-app.
---

# Auditar specs: ¿está escrito o solo está en tu cabeza?

Pregunta que respondes: **¿lo que quiero construir está escrito en algún lugar que la IA y mi equipo puedan leer?**

La IA empieza de cero en cada conversación. Lo que tu producto es, sus reglas y sus decisiones
tienen que estar escritos en el proyecto. Los specs son la memoria de tu producto.

## Reglas

- Solo lectura. No crees documentos sin que el usuario lo pida.
- Cada hallazgo con `ruta:línea`.
- No pidas documentación por pedirla: para una app chica, tres documentos buenos valen más que
  veinte plantillas vacías.

## Qué revisar

1. **Instrucciones para la IA.** ¿Existe `AGENTS.md` o `CLAUDE.md`? ¿Dice cómo levantar el
   proyecto, cómo probarlo, cómo está organizado y qué no se debe tocar? ¿O es una plantilla
   genérica?
2. **Qué hace el producto.** ¿El `README` u otro documento explica para quién es la app y qué
   resuelve? ¿Alguien nuevo (persona o IA) lo entendería sin que se lo expliquen?
3. **Specs de funcionalidades.** Busca carpetas como `specs/`, `docs/`, `.specify/`. Para cada
   funcionalidad principal: ¿hay un documento que diga qué debe pasar cuando el usuario hace
   algo (escenarios de aceptación) y cómo se sabe que salió bien (criterios de éxito)?
4. **Reglas de negocio.** Las reglas que no deberían cambiar con ninguna implementación (por
   ejemplo: "un usuario gratuito genera hasta 5 documentos al mes"). ¿Están escritas, o solo
   se deducen leyendo el código? Lista las que encuentres solo en el código, con su ubicación.
5. **Decisiones técnicas.** ¿Hay registro de por qué se eligió algo (ADRs, notas)? No es
   obligatorio al inicio; anótalo como "puede esperar" si la app es chica.

## Resultado

```
## Intención escrita: Listo / A medias / Falta

| Qué | Estado | Evidencia |
|---|---|---|
| Instrucciones para la IA | ... | ... |
| Qué hace el producto y para quién | ... | ... |
| Specs de las funcionalidades principales | ... | ... |
| Reglas de negocio escritas | ... | ... |

### Reglas de negocio que hoy solo viven en el código
- <regla en lenguaje simple> — ruta:línea

### El primer spec que escribiría
<nombre de la funcionalidad más importante de la app y por qué empezar por ella>

Siguiente paso: <una sola acción>
```

Un spec mínimo tiene cuatro partes: qué se quiere construir y para quién, las reglas de
negocio, los escenarios de aceptación (dado / cuando / entonces) y los criterios de éxito.
Producto define el qué; ingeniería define el cómo. Si el usuario quiere un flujo completo,
menciona Spec Kit (proyecto abierto de GitHub) como punto de partida.

Ofrece redactar ese primer spec junto con el usuario, haciéndole preguntas, en vez de
inventarlo a partir del código.
