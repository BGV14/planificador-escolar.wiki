# Solución de problemas

Use esta guía con **v1.0.0**. Primero identifique si el fallo corresponde al arranque, la sesión, los permisos o los datos. No cambie credenciales, borre bases o desactive controles como primer intento.

## Arranque y configuración

| Síntoma | Revisar | Acción segura |
|---|---|---|
| Error de versión Java | `java -version` y `JAVA_HOME` | Seleccionar JDK 21 para el proceso; volver a iniciar |
| Se solicitan variables PostgreSQL al iniciar localmente | Perfil activo; `prod` es predeterminado | Usar explícitamente `dev` solo si se pretende H2 local |
| Error de descarga Maven o npm | Red, requisitos y configuración de caché | Conservar error y consultar README; no publicar configuración privada |
| Error de Flyway | Migración, checksum y referencia de código | Preservar base y diagnóstico redactado; no editar migraciones para ocultarlo |
| Página no corresponde a la ejecución actual | URL indicada por Vite y puertos | Abrir la URL real y comprobar backend separado |
| `/api` no llega al servidor local | Backend en 8080 y proxy de Vite | Revisar configuración; no habilitar CORS comodín como sustituto |

No elimine H2 para “reiniciar” sin decidir qué datos debe conservar. La base local persiste entre arranques.

## Acceso y permisos

| Respuesta o situación | Interpretación | Siguiente paso |
|---|---|---|
| 401 en recurso protegido | Falta sesión o expiró | Iniciar sesión otra vez; no publicar cookies ni credenciales |
| 401 en login | Credenciales no aceptadas | Verificar cuenta aprovisionada; reiniciar no cambia su contraseña |
| 403 en modificación | CSRF ausente o permiso insuficiente | Renovar sesión/token según flujo y comprobar rol/titularidad |
| 404 con contexto o recurso ajeno | No es accesible desde la identidad/contexto | Volver a seleccionar un recurso permitido; no probar IDs ajenos |
| Base vacía sin cuenta | No hubo inicialización válida | Revisar variables de aprovisionamiento en entorno privado |

La cuenta ADMIN administra usuarios y responsables de la escuela; TEACHER no obtiene ese permiso por cambiar la interfaz. Esta versión no tiene superadministración.

## Planificación y concurrencia

| Código o aviso | Significado | Resolución |
|---|---|---|
| `STALE_SESSION` | La versión de edición quedó antigua | Recargar, revisar el cambio actual y editar de nuevo |
| `BLOCKED_DATE` | Un bloqueo aplica a la fecha elegida | Elegir fecha permitida o revisar el bloqueo con autoridad; no hay desplazamiento automático |
| `RESOURCE_CONFLICT` | Duplicado o recurso con dependencias | Revisar referencias y retirar dependencias deliberadamente antes de eliminar |
| Diferencia mes/fecha | Asignación mensual distinta de fecha exacta | Revisar ambos valores; la fecha no cambia sola |
| Plan nuevo vacío | Contexto creado sin currículo automático | ADMIN crea áreas y después temas personalizados |
| Inicial “Menores de 1 año” | Edad cero válida | No convertirla en grado cero |

## Importaciones y descargas

- `STALE_PREVIEW`: el plan cambió; vuelva a previsualizar y revise el consentimiento.
- `INVALID_IMPORT`: revise las rutas/códigos de infracción; no edite datos a ciegas ni publique la copia original.
- Importación no disponible: compruebe que sea PRIMARY grado 6 y formato heredado compatible.
- Una instantánea v4 no se restaura con el importador v2: la restauración automática no está implementada.
- Si faltan temas personalizados en v2, no es una copia completa: elija v4 para conservar toda la estructura.
- Si una cuadrícula mensual parece incompleta, revise anexos de fines de semana, notas, sesiones sin fecha y conflictos.
- Si “Temas del año” muestra un catálogo inesperado, recuerde que sus 17 temas son sintéticos; use “Avance anual” para el catálogo cargado.

## Reportar sin filtrar información privada

Incluya referencia de versión, pasos sintéticos, resultado esperado, resultado observado y código de error. Oculte nombres de personas, contraseñas, cookies, cabeceras CSRF, cadenas de conexión y contenido de copias escolares. No adjunte una base local.

Si no puede reproducir sin datos privados, describa el caso y coordine un canal autorizado; no suponga que un Issue público admite esos archivos.

Fuentes: [contratos del README](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/README.md), [configuración de seguridad](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/java/pe/edu/planner/config/SecurityConfig.java) y [Pruebas y seguridad](Pruebas-y-seguridad). Las acciones son recomendaciones, no correcciones ejecutadas por esta Wiki.
