# Viral Video Factory

Skill en español para Claude: estrategia, ideas, guiones y producción de vídeos verticales para TikTok, YouTube Shorts e Instagram Reels.

## Qué incluye

- `viral-video-factory/SKILL.md`: instrucciones principales del Skill.
- `viral-video-factory/references/`: criterios de retención, experimentación y métricas.
- `viral-video-factory/templates/`: plantilla de briefing y ficha de vídeo.

## Qué hace

Convierte una idea o tema en un paquete de producción: conceptos, gancho, guion, storyboard, voz en off, instrucciones de edición, título, descripción, hashtags y plan de pruebas.

**Importante:** no garantiza viralidad. Ayuda a producir piezas mejor enfocadas y a experimentar con métricas reales.

## Instalar en Claude.ai

1. Descarga el ZIP de la carpeta `viral-video-factory` (no el repositorio completo).
2. En Claude, abre **Settings → Capabilities → Skills**.
3. Activa Skills si está disponible y carga el ZIP del Skill.
4. Inicia un chat y pide, por ejemplo: `VIDEO COMPLETO: dame un Short sobre ...`.

La disponibilidad y los nombres exactos de los menús pueden variar según el plan y la versión de Claude.

## Instalar en Claude Code

Copia la carpeta `viral-video-factory` dentro de:

- Personal: `~/.claude/skills/viral-video-factory/`
- Proyecto: `.claude/skills/viral-video-factory/`

## Ejemplos de uso

- `IDEAS: dame 10 ideas de vídeos sobre curiosidades históricas para público español.`
- `GUION: convierte esta idea en un vídeo de 30 segundos, sin mostrar mi cara.`
- `VIDEO COMPLETO: crea un Reel sobre 5 errores al comprar un coche usado.`
- `AUDITORÍA: analiza estas métricas y dime qué probar en el siguiente vídeo.`

## Estructura

```text
viral-video-factory/
├── README.md
└── viral-video-factory/
    ├── SKILL.md
    ├── references/
    │   ├── retention-and-storytelling.md
    │   └── metrics-and-testing.md
    └── templates/
        ├── video-brief.md
        └── production-sheet.md
```

## Publicarlo en GitHub

Crea un repositorio público o privado llamado `viral-video-factory` y sube el contenido de este proyecto. Para distribuir el Skill en Claude.ai, comprime únicamente la carpeta `viral-video-factory/` que contiene `SKILL.md`.

## Fuentes de formato

El formato de Skills sigue la documentación oficial de Anthropic:
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills

## Licencia

MIT. Consulta `LICENSE`.
