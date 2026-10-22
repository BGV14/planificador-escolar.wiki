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

## Cómo leer una evidencia

| Evidencia | Permite afirmar | No permite afirmar |
|---|---|---|
| Archivo de configuración del commit | Tecnología, perfil y variables declaradas | Que el servicio arrancó correctamente |
| Test con aserciones en el tag | Caso que el código de pruebas pretende comprobar | Que se ejecutó y pasó en el entorno actual |
| PR y revisión histórica | Propuesta, conversación y revisión registrada | Que todos los problemas quedaron corregidos |
| Commit integrado y tag | Identidad de la entrega publicada | Que funciona con datos reales en producción |
| Tablero e Issue | Organización y seguimiento documentados | Que una tarjeta terminada equivale a prueba funcional |
| Exportación v4 | Instantánea de datos admitida por el formato | Recuperación automática o restauración operativa probada |

## Registro recomendado al ejecutar comprobaciones

Conserve fecha, sistema, referencia exacta, comando, resultado y alcance. Registre también errores o comprobaciones omitidas. Use datos sintéticos y redacte registros antes de compartirlos: un diagnóstico puede contener identificadores o contenido privado.

No copie números de pruebas de ramas posteriores al tag. Tampoco una declaración histórica del autor se convierte en una comprobación independiente realizada por esta Wiki. La página [Pruebas y seguridad](Pruebas-y-seguridad) separa los casos esperados de su ejecución pendiente.

## Preparación para un entorno público

Antes de confiar datos reales, debe existir evidencia del perímetro HTTPS, acceso privado a base de datos, TLS validado, permisos de aplicación, gestión de secretos, límites de solicitudes y exportaciones, capacidad y recuperación. El README identifica además tareas pendientes de respaldo/restauración y recuperación de contraseñas.

Un sitio con recursos estáticos accesibles no prueba que la base esté lista ni que las operaciones autenticadas funcionen. Una configuración de cookies tampoco demuestra que el proxy real esté dentro del límite de confianza previsto.

## Cambios posteriores

Esta Wiki no apunta a una aplicación desplegada de otra referencia como si fuera v1.0.0. Para documentar otra entrega se debe fijar su propia referencia y volver a revisar fuentes, comportamiento y evidencias; no basta cambiar el encabezado de versión.
