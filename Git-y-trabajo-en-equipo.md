# Git y trabajo en equipo

La mejora anual T1–T4 se integró mediante [PR #13](https://github.com/BGV14/planificador-escolar/pull/13), fusionado por **suk033 el 22/10/2026**. La aplicación base era trabajo previo de BGV14; no se atribuye su creación completa al equipo.

## Responsabilidades trazables

| Unidad | Cuenta | Evidencia |
|---|---|---|
| T1: modelo anual y coordinación | BGV14 | [PR #6](https://github.com/BGV14/planificador-escolar/pull/6); referencias [#7](https://github.com/BGV14/planificador-escolar/pull/7) y [#8](https://github.com/BGV14/planificador-escolar/pull/8) |
| T2: resumen por área | Braudev | [PR #11](https://github.com/BGV14/planificador-escolar/pull/11), commit `5244906` |
| T3: consulta anual | Denils31 | [PR #9](https://github.com/BGV14/planificador-escolar/pull/9), commit `fac3558` |
| T4: integración | suk033 | [PR #10](https://github.com/BGV14/planificador-escolar/pull/10), commit `de11399` |

Issues, comentarios de PR, etiquetas, milestone y GitHub Projects conservan planificación y revisión. Cerrar una tarjeta no demuestra por sí solo una implementación correcta. Una aprobación tampoco corrige automáticamente la fuente sintética de T3.

## Flujo de contribución

1. Consulte el Issue y acuerde una unidad de cambio.
2. Cree una rama de trabajo y revise `git status`/`git diff`.
3. Use mensajes que expliquen intención, por ejemplo `feat: ...` o `docs: ...`, y ejecute las comprobaciones aplicables.
4. Publique la rama, abra un PR y solicite revisión; atienda comentarios antes de integrar.

Estos pasos son una guía, no ejecuciones nuevas realizadas por esta Wiki. No publique credenciales, bases locales, exportaciones privadas o dependencias generadas. Consulte el [`.gitignore` de la versión](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/.gitignore).

## Contexto de las evidencias

Las revisiones históricas del 18–19/10 preceden a la integración del 22/10. El conflicto `8b085b4` fue un **ensayo local controlado**, no un incidente del equipo. Su tag anotado `practice-v0.1.0` no es la release del producto. No se acredita una automatización GitHub Actions implementada.

[Versión y límites](Versiones-evidencias-y-limites) · [Documentación Git](https://git-scm.com/doc) · [Documentación GitHub](https://docs.github.com)
