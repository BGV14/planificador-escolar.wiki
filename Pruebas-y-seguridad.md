# Pruebas y seguridad

Esta página ofrece un **plan reproducible de comprobaciones de v1.0.0** y explica mecanismos presentes en su código. **No se ejecutaron pruebas, compilaciones ni operaciones de aplicación al redactar o ampliar la Wiki.** Los casos esperados no equivalen a resultados aprobados.

## Preparar una ejecución segura

1. Verifique el commit `4ac89e57bb247e6764c3518d4777f3a85d894a3b`.
2. Use JDK 21 y Node compatible con las dependencias bloqueadas.
3. Prepare una copia local con datos sintéticos; no use una base escolar real como fixture.
4. Consulte la configuración de caché del README antes del wrapper Maven.
5. Registre fecha, entorno, referencia, comando y resultado sin secretos.

## Comandos documentados

Desde la raíz, PowerShell:

```powershell
./backend/mvnw.cmd -f backend/pom.xml '-Dtest=LegacyPlanImporterTest' test
./backend/mvnw.cmd -f backend/pom.xml verify
```

Desde `frontend`:

```powershell
npm ci
npm test
npm run build
npm exec -- prettier --check 'src/**/*.{ts,tsx,css}' '*.json' '*.ts' index.html
```

`npm ci` instala dependencias del lockfile; no es una prueba. El wrapper puede descargar Maven y dependencias públicas. Las pruebas HTTP de integración necesitan sockets de bucle local. La configuración y limitaciones completas están en el [README fijado](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/README.md#verificación).

## Matriz de casos esperados

**Estado de ejecución de todas las filas: no ejecutado en esta tarea documental.** Los enlaces apuntan al código de pruebas de esta versión, no a una ejecución reciente.

| Caso | Resultado esperado | Fuente del test |
|---|---|---|
| Acceso anónimo y credenciales incorrectas | Rechazo; no lectura de planificación privada | [PlannerApiTest](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/test/java/pe/edu/planner/planning/PlannerApiTest.java) |
| Titularidad y escuela ajena | Edición sin permiso rechazada; datos ajenos no expuestos | PlannerApiTest |
| Versión antigua de sesión | Conflicto en vez de sobrescritura | PlannerApiTest |
| Fecha bloqueada e importación conflictiva | Fecha no desplazada y transacción rechazada sin actualización parcial | PlannerApiTest |
| Vista previa desactualizada | Confirmación rechazada; pedir nueva vista previa | PlannerApiTest |
| Contexto vacío, ajeno o referencias cruzadas | Rechazo; contextos y revisiones independientes | [AcademicContextApiTest](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/test/java/pe/edu/planner/planning/AcademicContextApiTest.java) |
| Exportación autenticada y área ajena | Formatos nativos; `no-store`; rechazo del área ajena | [ExportApiTest](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/test/java/pe/edu/planner/exports/ExportApiTest.java) |
| Consentimiento de importación | Confirmación deshabilitada sin vista previa/aceptación; mismo texto y revisión | [Imports.test.tsx](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/frontend/src/test/Imports.test.tsx) |
| Catálogo anual y filtros | Totales independientes del detalle; no porcentaje inventado si vacío | [AnnualCoverageIntegration.test.tsx](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/frontend/src/test/AnnualCoverageIntegration.test.tsx) |
| Respuesta tardía tras cambiar contexto o cerrar sesión | No restaurar catálogo obsoleto | AnnualCoverageIntegration.test.tsx |
| Descarga de selección anterior | No iniciar descarga cuando su selección ya no es vigente | [api.test.ts](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/frontend/src/test/api.test.ts) |

## Mecanismos presentes en el código

| Mecanismo | Contrato y límite |
|---|---|
| Autenticación | Sesión; `/api/**` protegida salvo endpoints de acceso/CSRF previstos |
| Contraseñas | BCrypt con coste 12; no se devuelven hashes en listados |
| CSRF | Token de sesión en modificaciones, incluido inicio y cierre de sesión |
| Cookies | HttpOnly y SameSite=Strict; Secure en producción; no implica que HTTPS real esté validado |
| Organización | Escuela obtenida del principal autenticado; permisos y referencias validados en backend |
| Escrituras | Versiones de sesión y revisión de vista previa previenen actualizaciones desactualizadas |
| Diagnósticos | Errores de importación por ruta/código; evitar publicar copias privadas y registros sensibles |

Fuentes: [SecurityConfig](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/java/pe/edu/planner/config/SecurityConfig.java), [application.yml](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/resources/application.yml) y [application-prod.yml](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/resources/application-prod.yml).

### Secuencia del cliente autenticado

1. Obtener `/api/csrf` y su `{token,headerName}`.
2. Enviar login con formulario y cabecera CSRF; obtener token nuevo tras autenticación.
3. Enviar token y cookies del mismo origen en cada modificación.
4. Cerrar sesión mediante POST con CSRF y renovar token después.

No desactive CSRF, validación TLS o restricciones de cookies para resolver un error. Consulte [Solución de problemas](Solucion-de-problemas) y preserve el fallo como evidencia si el entorno no cumple el contrato.

## Pruebas que todavía requieren entorno real

H2 y pruebas de componentes no acreditan PostgreSQL, TLS del proveedor, proxy, cookies HTTPS, persistencia tras reinicio, límites de carga, respaldo/restauración ni recuperación de contraseñas. Documente esos resultados por separado antes de datos reales. [Versiones y límites](Versiones-evidencias-y-limites).
