# Rúbrica y evidencias

Esta matriz relaciona la entrega académica con **S11_s1 CONSIGNA Y RUBRICA.pdf**, “Presentación del segundo avance del proyecto final: Integración de Control de Versiones y Colaboración con Git”, páginas 1–2. La rúbrica contiene **cinco criterios de hasta cuatro puntos: 20 en total**. No corresponde a la rúbrica final de ponderaciones distintas.

**No se asigna una nota ni se declara cumplimiento completo.** La evaluación corresponde al docente; una evidencia disponible puede ser insuficiente para acreditar frecuencia, calidad o colaboración constante.

## Matriz de criterios

| Criterio del segundo avance | Máximo | Evidencia que puede revisarse | Límite o brecha |
|---|---:|---|---|
| 1. Organización y uso del repositorio remoto | 4 | [Árbol de v1.0.0](https://github.com/BGV14/planificador-escolar/tree/4ac89e57bb247e6764c3518d4777f3a85d894a3b), README, estructura y commits de los PR | Un árbol organizado no demuestra por sí solo commits frecuentes o uso correcto de todas las ramas |
| 2. Trabajo con ramas y Pull Requests | 4 | PR individuales T1–T4 y [PR #13](https://github.com/BGV14/planificador-escolar/pull/13) de integración | Distinguir ramas de referencia iniciales y aportes alternativos; revisar contenido, no solo estado merged |
| 3. Resolución de conflictos de fusión | 4 | Ensayo local controlado `8b085b4`, dos padres y ambas reglas conservadas | No es un conflicto del equipo ni un commit del producto; el docente decide si acepta la práctica como evidencia |
| 4. Gestión de tareas y colaboración (Issues, Labels, Milestones, Kanban) | 4 | [Issues](https://github.com/BGV14/planificador-escolar/issues), [milestones](https://github.com/BGV14/planificador-escolar/milestones), [Projects](https://github.com/BGV14/planificador-escolar/projects) y conversaciones de PR | Capturas históricas o existencia de herramientas no acreditan uso completo y constante |
| 5. Uso de releases, tags y automatización | 4 | [Release v1.0.0](https://github.com/BGV14/planificador-escolar/releases/tag/v1.0.0) sobre `4ac89e5` | Tag ligero; no se acredita rama release del producto ni GitHub Actions implementado; automatización indicada como opcional en la consigna |

## Ruta de evidencia T1–T4

| Unidad | Responsable | Propuesta y referencia |
|---|---|---|
| T1: modelo anual | BGV14 | [PR #6](https://github.com/BGV14/planificador-escolar/pull/6); referencias iniciales [#7](https://github.com/BGV14/planificador-escolar/pull/7) y [#8](https://github.com/BGV14/planificador-escolar/pull/8) |
| T2: resumen por área | Braudev | [PR #11](https://github.com/BGV14/planificador-escolar/pull/11), `5244906` |
| T3: consulta anual | Denils31 | [PR #9](https://github.com/BGV14/planificador-escolar/pull/9), `fac3558`; conserva fuente sintética |
| T4: integración visual | suk033 | [PR #10](https://github.com/BGV14/planificador-escolar/pull/10), `de11399` |
| Integración de la entrega | suk033 | [PR #13](https://github.com/BGV14/planificador-escolar/pull/13), `4ac89e5`, 22/10/2026 |

Las revisiones registradas del 18–19/10 preceden a la integración. Una aprobación de PR #9 no convirtió sus datos sintéticos en currículo real. Las pruebas de código y el seguimiento académico deben analizarse sin borrar esa limitación.

## Preparar la exposición

1. Comience por objetivo, versión y alcance de la mejora.
2. Muestre una cadena concreta: Issue → rama/commit → PR → revisión → integración.
3. Explique una decisión técnica y una dificultad, con sus fuentes y fechas.
4. Separe el ensayo local de conflicto de lo que ocurrió en el producto.
5. Muestre el tag/release y cierre con límites y próximos pasos verificables.

No publique el PDF del curso, documentos privados o capturas con información personal sin autorización adicional. La referencia bibliográfica identifica la fuente; no implica que el material académico esté alojado públicamente en este repositorio.

## Diferencias que deben conservarse

- Release académica: `v1.0.0`, tag ligero publicado del producto.
- Práctica: `practice-v0.1.0`, tag anotado local de un ensayo diferente.
- Código de pruebas existente: casos verificables, no resultados de una ejecución hecha por esta Wiki.
- Configuración de despliegue: preparación técnica, no certificación de producción.
- Wiki: documentación del commit fijado, no publicación de funcionalidades locales posteriores.

[Git y trabajo en equipo](Git-y-trabajo-en-equipo) · [Versiones y límites](Versiones-evidencias-y-limites) · [Inicio](Home).
