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
