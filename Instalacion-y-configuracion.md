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

## Obtener exactamente la versión documentada

Los comandos siguientes son instrucciones para una copia nueva; no modifican el repositorio remoto. Si ya tiene trabajo local, consérvelo y no cambie de referencia sin revisarlo.

```powershell
git clone https://github.com/BGV14/planificador-escolar.git
cd planificador-escolar
git switch --detach v1.0.0
git rev-parse HEAD
```

El último comando debe mostrar `4ac89e57bb247e6764c3518d4777f3a85d894a3b`. El estado separado permite consultar la entrega sin confundirla con cambios nuevos; para desarrollar, cree una rama propia antes de editar.

## Comprobar herramientas antes de descargar dependencias

```powershell
java -version
node --version
npm --version
```

Confirme Java 21 y que `JAVA_HOME` apunte a ese JDK. No se fija aquí una versión mínima de Node sin contrastar los requisitos de las dependencias bloqueadas. `npm ci` respeta el lockfile y requiere acceso al registro de paquetes; la primera ejecución del wrapper Maven también puede descargar herramientas y dependencias. No se realizaron esas descargas para elaborar la Wiki.

### Seleccionar el perfil conscientemente

| Entorno | Selección | Datos y requisitos |
|---|---|---|
| Desarrollo local | `spring-boot.run.profiles=dev` | H2 de archivo; datos locales persistentes, no desechables por defecto |
| Producción | `prod`, predeterminado | Tres variables `PLANNER_DATABASE_*`; PostgreSQL y perímetro HTTPS previamente autorizados |
| Pruebas | Configuración de los tests | Fixtures sintéticos; no sustituye una prueba con PostgreSQL desplegado |

No copie una base H2 de desarrollo a un servidor público. No elimine su archivo para resolver un error de arranque: antes determine si contiene información que deba conservarse.

## Confirmar el arranque local

- Compruebe que el backend termina su inicio sin errores de migración.
- Mantenga backend y Vite en terminales separadas; abra la URL que Vite indique realmente.
- Si el puerto 5173 está ocupado, Vite puede indicar otro; no suponga que la pestaña anterior apunta al proceso correcto.
- Use la cuenta aprovisionada; iniciar otra vez no cambia su contraseña.
- Tras un inicio correcto, retire del entorno los secretos temporales de inicialización.

La configuración del proxy está en [vite.config.ts](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/frontend/vite.config.ts). El código de inicialización está en [Bootstrap.java](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/backend/src/main/java/pe/edu/planner/config/Bootstrap.java). Para errores concretos, consulte [Solución de problemas](Solucion-de-problemas).
