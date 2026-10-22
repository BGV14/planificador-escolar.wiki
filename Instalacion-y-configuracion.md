# Instalación y configuración

Trabaje con el código de **v1.0.0**, no con una rama posterior. Necesita JDK 21, el wrapper Maven incluido y Node.js compatible con las dependencias Vite del archivo de bloqueo. Consulte el [README fijado](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/README.md) para la caché local de Maven.

## Preparar el primer inicio

Defina las variables en el entorno del proceso mediante su mecanismo local de secretos; no publique valores ni los incorpore al repositorio. No se presupone carga automática de archivos `.env`.

| Variable | Uso |
|---|---|
| `PLANNER_ADMIN_USERNAME` | Usuario administrador de inicialización |
| `PLANNER_ADMIN_PASSWORD` | Contraseña: mínimo 12 caracteres y máximo 72 bytes UTF-8 |
| `PLANNER_SCHOOL_NAME` | Nombre de la escuela |
| `PLANNER_SCHOOL_YEAR` | Opcional; predeterminado 2026 |
| `PLANNER_LEVEL` | Opcional; predeterminado PRIMARY |
| `PLANNER_GRADE` | Opcional; predeterminado 6; edad en INITIAL, grado en otros niveles |

Una base vacía sin inicialización no permite acceso. El primer inicio aprovisiona escuela, administrador y contexto; los siguientes no restablecen credenciales ni sobrescriben planes. Retire los secretos de inicialización después del aprovisionamiento.

## Ejecutar en desarrollo

Desde la raíz, en PowerShell:

```powershell
./backend/mvnw.cmd -f backend/pom.xml spring-boot:run '-Dspring-boot.run.profiles=dev'
```

En otra terminal:

```powershell
cd frontend
npm ci
npm run dev
```

Abra la URL indicada por Vite, normalmente `http://127.0.0.1:5173`. Su proxy dirige `/api` a `127.0.0.1:8080`. `dev` usa H2 persistente local; no es una base productiva.

## Producción y comprobaciones

El perfil predeterminado `prod` exige `PLANNER_DATABASE_URL` (JDBC PostgreSQL), `PLANNER_DATABASE_USERNAME` y `PLANNER_DATABASE_PASSWORD`; no recurre a H2. Mantenga credenciales fuera de la URL y valide TLS, HTTPS, copias de seguridad y restauración antes de datos reales.

Como instrucciones de comprobación, no ejecutadas al crear esta Wiki: `npm test` y `npm run build` desde frontend; `./backend/mvnw.cmd -f backend/pom.xml verify` desde la raíz. [Límites de la versión](Versiones-evidencias-y-limites).
