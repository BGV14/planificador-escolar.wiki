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

## Qué incluye

La aplicación organiza áreas, temas, horarios, sesiones con fechas exactas y bloqueos por contexto académico. Incorpora autenticación ADMIN/TEACHER, importaciones con vista previa y confirmación, exportaciones mensuales XLSX/PDF y la mejora anual T1–T4 integrada mediante [PR #13](https://github.com/BGV14/planificador-escolar/pull/13).

**Avance anual** calcula cobertura a partir del catálogo cargado del plan. La pantalla distinta **Temas del año** utiliza 17 temas sintéticos de demostración: no representa el currículo ni el avance real de una escuela.

## Antes de usar datos reales

Utilice únicamente datos académicos sintéticos hasta validar autenticación, permisos, PostgreSQL, persistencia, HTTPS y recuperación en el entorno autorizado. Esta Wiki no aporta esas pruebas. Las ampliaciones posteriores de superadministración, multicolegio, tutoría o asignación de cursos no pertenecen a esta versión.

[Consultar release v1.0.0](https://github.com/BGV14/planificador-escolar/releases/tag/v1.0.0) · [README de la versión](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/README.md)
