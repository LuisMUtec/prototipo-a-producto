# De prototipo a producto: skills de auditoría

Skills para Claude Code que revisan el estado de tu app antes de abrirla a usuarios reales o
hacerla crecer. Acompañan la charla **"De prototipo a producto: prepara tu app para crecer con
Claude"** (Build with Claude Lima, Parte 3).

Están pensadas para apps que nacieron como prototipo: hechas con Lovable, Replit, Bolt, v0 o
programando con IA.

## Qué revisan

| Skill | Pregunta que responde |
|---|---|
| `auditar-app` | Corre todas las demás y entrega un informe con lo que toca hacer primero |
| `auditar-control` | ¿Tengo acceso directo a mis datos y a mi código? |
| `auditar-mapa` | ¿Sé dónde vive cada parte de mi app? |
| `auditar-permisos` | ¿Quién puede ver y cambiar qué datos? |
| `auditar-specs` | ¿Lo que quiero construir está escrito, o solo está en mi cabeza? |
| `auditar-pruebas` | ¿Pruebo lo que ya funcionaba antes de lanzar algo nuevo? |
| `auditar-observabilidad` | ¿Me entero cuando algo falla antes que mis usuarios? |

Todas son de **solo lectura**: no cambian tu código, tu base de datos ni tu infraestructura, y
nunca muestran el valor de tus llaves.

## Cómo usarlas

Desde la carpeta de tu proyecto:

```bash
git clone https://github.com/LuisMUtec/prototipo-a-producto /tmp/prototipo-a-producto
mkdir -p .claude/skills
cp -r /tmp/prototipo-a-producto/skills/* .claude/skills/
```

Abre Claude Code en tu proyecto y escribe:

```
/auditar-app
```

Claude te hará dos preguntas (para quién es la app y cuántas personas la usan) y con eso ajusta
qué tan exigente es. También puedes correr una sola, por ejemplo `/auditar-permisos`.

## Qué obtienes

Un informe con el estado de cada pregunta, la evidencia en tu código, un máximo de tres
acciones para hacer primero y una lista de lo que puede esperar. No todo te toca ahora: si hoy
tienes diez usuarios, las pruebas de carga todavía no son tu problema.

## Límites

- Una auditoría hecha por una IA no reemplaza una revisión de seguridad profesional. Si tu app
  maneja pagos o datos sensibles, úsala como punto de partida.
- Lo que solo se ve en el panel de tu proveedor (backups, reglas de acceso no versionadas,
  alertas) no se puede verificar desde el código. Claude te lo va a preguntar.
