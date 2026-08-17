# reel-ease

*[Read in English](README.md)*

Un stack de agentes de Claude Code para producir y publicar reels educativos de principio a fin: guion → video con avatar IA → b-roll → ads pagados → publicación programada.

Construido y probado en producción con el pipeline de contenido semanal real de un negocio, luego despojado de todo detalle específico de esa marca para que cualquiera lo pueda usar en su propio setup de Claude Code.

## Stack

| Etapa | Herramienta | Agente |
|---|---|---|
| Guion + caption | Claude Code | [`reel-copy`](agents/reel-copy.md) |
| Video con avatar hablando | [HeyGen](https://heygen.com) | [`heygen-video`](agents/heygen-video.md) |
| B-roll (generado por IA) | [Veo 3 / 3.1](https://ai.google.dev/gemini-api/docs/veo) (solo prompts, sin API) | [`broll-veo-prompts`](agents/broll-veo-prompts.md) |
| B-roll (foto de stock, alternativa) | Búsqueda de assets de HeyGen | [`broll-images`](agents/broll-images.md) |
| Promoción pagada | Meta Marketing API (MCP) | [`ad-manager`](agents/ad-manager.md) |
| Verificación de compliance del copy de ads | — (check de contexto limpio contra `BRAND.md`) | [`ad-copy-verifier`](agents/ad-copy-verifier.md) |
| Programación / publicación | [Metricool](https://metricool.com) (MCP) | [`social-publisher`](agents/social-publisher.md) |
| Orquestación | — | [`reel-ease`](agents/reel-ease.md) |

La edición de video (ensamblar el clip del avatar + el b-roll en un corte final) **no está automatizada** — este stack produce la materia prima y la entrega a una persona para CapCut/Premiere/el editor que uses. Es un límite deliberado, no un hueco: el criterio creativo de edición se queda en manos humanas.

## Por qué existe

Cada pieza de este repo empezó como un script puntual para un solo cliente y se generalizó después de que suficientes semanas de uso real expusieran los detalles no obvios — un bug de rutas mangled en WSL, un creativo de Meta Ads que necesita un campo que la herramienta no expone con claridad, un "confirmado" que resultó ser un reclamo relayado en vez de las palabras del usuario. Esas lecciones son la razón por la que esto es un repo y no un gist. Ver [`docs/lessons-learned.md`](docs/lessons-learned.md) (en inglés) — probablemente el archivo más útil de todo el repo.

## Inicio rápido

1. Copia `agents/*.md` al directorio `.claude/agents/` de tu proyecto (o a tu `~/.claude/agents/` global).
2. Copia `config/brand-voice.example.md` a tu propio proyecto como `BRAND.md` (o donde tus agentes lean el contexto de marca) y llénalo — todos los agentes aquí leen de un archivo de voz de marca en vez de tener el tono/reglas hardcodeados, así que este es el único archivo que de verdad tienes que escribir tú.
3. Conecta los MCP que necesites: CLI de HeyGen (ver `docs/setup.md`), un MCP de Meta Marketing API, un MCP de Metricool. Omite las etapas que no necesites (ej. sin ads pagados, sin Metricool — solo guion y video).
4. Lee `docs/setup.md` para las notas de configuración específicas de plataforma (Windows/WSL en particular tiene detalles delicados).
5. Empieza con `reel-copy` para tu primer guion, y sigue el pipeline.

## Estructura del repo

```
agents/           las definiciones de subagentes de Claude Code, genéricas y listas para instalar
config/           plantilla de voz de marca — lo único que personalizas por proyecto
docs/
  setup.md              configuración de entorno/MCP por etapa (en inglés)
  lessons-learned.md    los detalles no obvios, documentados para que no los redescubras (en inglés)
```

## Licencia

MIT — ver [LICENSE](LICENSE).
