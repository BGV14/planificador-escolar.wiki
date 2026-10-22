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

## Preparar una contribución revisable

| Momento | Pregunta que debe quedar respondida |
|---|---|
| Issue | ¿Qué problema resuelve, quién responde y cómo se comprobará? |
| Rama | ¿Qué unidad aislada contiene y desde qué base parte? |
| Commit | ¿Qué intención explica el mensaje y qué comportamiento/documento cambia? |
| PR | ¿Qué se incluyó, qué se excluyó y qué comprobaciones se observaron realmente? |
| Revisión | ¿Qué comentario se resolvió y con qué evidencia? |
| Integración | ¿Qué commit reúne los cambios compatibles? |

Un PR de calidad permite leer intención, diferencia y prueba sin reconstruir conversaciones privadas. No use una aprobación como sustituto de las comprobaciones. Distinga pruebas ejecutadas, instrucciones pendientes y observaciones de otra fecha.

### Lista antes de solicitar revisión

- [ ] La rama contiene una unidad coherente y no archivos generados o secretos.
- [ ] El cambio y los límites están descritos en el PR.
- [ ] Las comprobaciones tienen comando, referencia y resultado observado, o limitación explícita.
- [ ] Las referencias a Issues y colaboradores corresponden al trabajo real.
- [ ] No se presenta una fuente sintética como dato escolar real.

## Resolver un conflicto sin perder intención

La práctica documentada partió de dos cambios incompatibles sobre la misma línea. La resolución `8b085b4` conservó ambas reglas y dos padres. Ese hecho sirve para explicar el método; no prueba que el equipo sufriera ese conflicto al integrar el producto.

Como procedimiento general: lea ambos cambios, acuerde el resultado, retire marcadores, compruebe contenido y comportamiento y solo entonces confirme la resolución. No basta borrar `<<<<<<<`, `=======` y `>>>>>>>` si se pierde una regla necesaria.

## Hitos, etiquetas y publicación

El milestone **Annual coverage dashboard** agrupó tareas de la mejora. Las etiquetas `enhancement`, `documentation` y prioridades high/medium describieron tipo y atención. Una captura histórica del tablero no acredita uso constante ni su estado actual.

La release académica fija una referencia reproducible; no certifica despliegue. La Wiki tiene su propio historial Git, independiente de los commits de la aplicación. Consulte la [matriz académica](Rubrica-y-evidencias) antes de atribuir cumplimiento a una herramienta solamente por existir.
