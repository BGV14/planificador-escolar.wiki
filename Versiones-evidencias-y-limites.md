# Versiones, evidencias y límites

**La referencia de esta Wiki es la entrega académica v1.0.0**, no una instalación productiva. Consulte la [release publicada](https://github.com/BGV14/planificador-escolar/releases/tag/v1.0.0) y el [árbol inmutable del commit](https://github.com/BGV14/planificador-escolar/tree/4ac89e57bb247e6764c3518d4777f3a85d894a3b).

| Hecho | Alcance |
|---|---|
| Publicación | 22/10/2026; tag ligero `v1.0.0` |
| Commit | `4ac89e57bb247e6764c3518d4777f3a85d894a3b` |
| Integración | PR #13; unidades T1–T4 |
| Datos anuales | Avance anual usa catálogo cargado; Temas del año usa 17 temas sintéticos |
| Fuera de esta versión | Superadministración, multicolegio, tutorías y nuevas asignaciones de cursos |

El tag del producto es ligero, no anotado. El tag anotado local `practice-v0.1.0` pertenece a otro ejercicio y no acredita una publicación del producto. Los registros o capturas de PR del 18–19/10 describen estados históricos, no el estado posterior a la integración.

## Qué no certifica esta documentación

- Inicio de sesión, guardado y consulta por HTTPS en un despliegue de v1.0.0.
- Migraciones, sesiones y persistencia comprobadas en PostgreSQL real.
- Restauración operativa, carga, límites de frecuencia o preparación integral para producción.
- Resultados de pruebas de ramas locales posteriores como si pertenecieran a esta release.

Los comandos de pruebas de [instalación](Instalacion-y-configuracion) son instrucciones para el lector: no se ejecutaron al redactar la Wiki. Una compilación, un tag o una configuración no sustituyen comprobaciones completas con datos y entorno representativos.

## Antes de ampliar el uso

- [ ] Validar permisos y aislamiento con cuentas sintéticas.
- [ ] Verificar PostgreSQL, HTTPS y persistencia en un entorno autorizado.
- [ ] Probar copias de seguridad y restauración.
- [ ] Sustituir o identificar claramente las fuentes demostrativas.

No cargue datos de estudiantes o docentes reales mientras esos límites sigan pendientes. El [README fijado](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/README.md) detalla contratos y preparación del despliegue; sus referencias históricas no acreditan un servicio productivo.

[Volver al inicio](Home).
