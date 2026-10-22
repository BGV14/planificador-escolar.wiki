# Planificador escolar · Wiki académica

Esta Wiki documenta **v1.0.0**, publicada el **22 de octubre de 2026** sobre el commit [`4ac89e5`](https://github.com/BGV14/planificador-escolar/tree/4ac89e57bb247e6764c3518d4777f3a85d894a3b). Es una referencia de la entrega académica, no una certificación de producción ni documentación de cambios posteriores.

## Comenzar

| Necesidad | Página |
|---|---|
| Preparar el entorno local | [Instalación y configuración](Instalacion-y-configuracion) |
| Comprender componentes y datos | [Arquitectura y datos](Arquitectura-y-datos) |
| Planificar, importar y exportar | [Guía de uso](Guia-de-uso) |
| Contribuir y revisar cambios | [Git y trabajo en equipo](Git-y-trabajo-en-equipo) |
| Consultar evidencias y límites | [Versiones, evidencias y límites](Versiones-evidencias-y-limites) |
| Preparar comprobaciones sin confundirlas con resultados | [Pruebas y seguridad](Pruebas-y-seguridad) |
| Diagnosticar problemas frecuentes | [Solución de problemas](Solucion-de-problemas) |
| Relacionar entrega y evaluación académica | [Rúbrica y evidencias](Rubrica-y-evidencias) |

## Qué incluye

La aplicación organiza áreas, temas, horarios, sesiones con fechas exactas y bloqueos por contexto académico. Incorpora autenticación ADMIN/TEACHER, importaciones con vista previa y confirmación, exportaciones mensuales XLSX/PDF y la mejora anual T1–T4 integrada mediante [PR #13](https://github.com/BGV14/planificador-escolar/pull/13).

**Avance anual** calcula cobertura a partir del catálogo cargado del plan. La pantalla distinta **Temas del año** utiliza 17 temas sintéticos de demostración: no representa el currículo ni el avance real de una escuela.

## Antes de usar datos reales

Utilice únicamente datos académicos sintéticos hasta validar autenticación, permisos, PostgreSQL, persistencia, HTTPS y recuperación en el entorno autorizado. Esta Wiki no aporta esas pruebas. Las ampliaciones posteriores de superadministración, multicolegio, tutoría o asignación de cursos no pertenecen a esta versión.

[Consultar release v1.0.0](https://github.com/BGV14/planificador-escolar/releases/tag/v1.0.0) · [README de la versión](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/README.md)

## Elegir un recorrido

### Para una demostración local

1. Prepare el entorno y aprovisione una base vacía con datos sintéticos.
2. Abra el contexto académico correcto y configure un área, tema y sesión.
3. Consulte **Avance anual**, pruebe sus filtros y vuelva al calendario.
4. Revise una importación antes de confirmarla; descargue una exportación representativa.
5. Registre lo observado y sus límites, sin presentar este recorrido como prueba ya ejecutada.

### Para revisar la entrega académica

1. Abra el árbol del commit fijado y la release, no una rama que pueda avanzar.
2. Siga la relación T1–T4 → PR → integración en **Git y trabajo en equipo**.
3. Consulte la matriz de **Rúbrica y evidencias** para separar evidencia disponible y brechas.
4. Use **Pruebas y seguridad** como plan reproducible, no como certificado de aprobación.

## Convenciones de esta Wiki

| Expresión | Significado |
|---|---|
| Configurado | Existe configuración o código en la versión; no implica ejecución verificada |
| Esperado | Resultado que debe comprobar quien ejecuta el caso |
| Histórico | Evidencia de una fecha anterior; no auditoría del estado actual |
| Ensayo local | Práctica controlada distinta del producto publicado |

Los ejemplos emplean identificadores genéricos. No incluya contraseñas, archivos de importación privados ni información de estudiantes en comentarios, Issues o capturas públicas.
