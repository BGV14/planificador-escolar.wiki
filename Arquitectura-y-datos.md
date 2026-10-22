# Arquitectura y datos

**v1.0.0** separa interfaz, API y persistencia. La organización autenticada determina el acceso; un identificador enviado por el cliente no permite elegir otra escuela.

| Capa | Responsabilidad y tecnología declarada |
|---|---|
| Interfaz | React 19.2, TypeScript 5.9, Vite 7.1 y Tailwind CSS 4 |
| API | Java 21 y Spring Boot 4.1.1; rutas bajo `/api` |
| Persistencia | H2 en desarrollo/pruebas; PostgreSQL configurado para producción |
| Esquema | Flyway, migraciones V1–V3 de esta versión |
| Exportación | Apache POI para XLSX y PDFBox para PDF |

Las versiones de frontend son rangos declarados; `npm ci` utiliza el archivo de bloqueo. Fuentes: [package.json](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/frontend/package.json), [pom.xml](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/pom.xml) y [configuración](https://github.com/BGV14/planificador-escolar/tree/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/resources).

## Modelo académico

Una escuela contiene usuarios y contextos de año/nivel/edad o grado. Cada contexto conserva sus áreas, temas, sesiones, horarios y bloqueos. INITIAL utiliza edades 0–5; cero significa **Menores de 1 año**, no grado cero. PRIMARY admite grados 1–6 y SECONDARY 1–5.

Durante la primera inicialización, solo PRIMARY de grado 6 recibe el catálogo público de cuatro áreas. Otros contextos empiezan vacíos; no se copia currículo entre planes. ADMIN gestiona usuarios y responsables; TEACHER edita áreas propias o compartidas según permisos. No hay superadministración en esta release.

## Dos fuentes anuales diferentes

- **Avance anual:** transformación de áreas, temas y sesiones cargados del contexto; conserva temas sin sesión en el denominador.
- **Temas del año:** [`AnnualProgressService`](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/java/pe/edu/planner/progress/AnnualProgressService.java) genera **17 temas sintéticos**. Sus porcentajes son demostrativos.

La configuración y el código no demuestran operación productiva. Continúe con la [guía de uso](Guia-de-uso).

## Flujo de una operación

```text
Interfaz React: cuenta + contexto seleccionado
          |
          | /api, cookie de sesión; CSRF en modificaciones
          v
Spring Security -> controlador -> servicio transaccional
          |                       |
          | identidad de escuela  | validación y permisos
          v                       v
                 JDBC -> base de datos
                         |
                         +-> respuesta guardada / error de contrato
```

En desarrollo, Vite sirve la interfaz y reenvía `/api` al backend. En la construcción Docker descrita en el README, los recursos compilados se incorporan al JAR durante la construcción; interfaz y API comparten origen. Es una descripción del diseño, no evidencia de una imagen ejecutada en esta tarea.

## Entidades y relaciones

| Entidad | Relación y regla relevante |
|---|---|
| Escuela | Organización de los usuarios; no equivale a un año académico |
| Usuario | Pertenece a una escuela; rol ADMIN o TEACHER |
| Contexto académico | Escuela + año + nivel + etapa; tiene revisión propia |
| Área | Pertenece al contexto; responsable y edición compartida configurables |
| Tema | Pertenece a un área; puede ser personalizado o vinculado al catálogo heredado |
| Sesión | Tema, asignación mensual, fecha exacta, estado, notas y versión de edición |
| Horario | Área, día ISO de semana e intervalo horario |
| Bloqueo | Intervalo inclusivo; puede afectar un área o todo el contexto |
| Historial de importación | Usuario, momento, temas afectados y revisión; no conserva la copia privada sin procesar |

Las referencias entre contextos se rechazan incluso cuando pertenecen a la misma escuela. Los recursos no se trasladan cambiando un identificador. Los temas referenciados no pueden eliminarse antes de retirar dependencias.

## Contrato de lectura y escritura

- La interfaz envía `contextId` explícito en recursos de planificación, importaciones y exportaciones.
- Una edición de sesión envía su `version`; una versión antigua devuelve conflicto en vez de sobrescribir silenciosamente.
- `PUT` reemplaza los campos de la sesión; los clientes deben enviar los valores actuales completos.
- La importación confirma el mismo texto y la revisión de la vista previa dentro de la operación validada.
- El servidor obtiene la escuela de la identidad autenticada, no de un campo escogido por el cliente.

V3 migra los recursos históricos al contexto predeterminado conservando sus identificadores y titulares. La compatibilidad de clientes antiguos que omiten contexto no selecciona el año más reciente. Un contexto explícito vacío o ajeno no habilita esa alternativa.

Fuentes: [PlannerController](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/java/pe/edu/planner/api/PlannerController.java), [migraciones](https://github.com/BGV14/planificador-escolar/tree/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/resources/db/migration) y contratos del README fijado. [Pruebas relacionadas](Pruebas-y-seguridad).
