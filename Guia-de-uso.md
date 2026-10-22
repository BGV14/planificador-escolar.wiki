# Guía de uso

Esta guía corresponde a **v1.0.0**. Inicie sesión con una cuenta aprovisionada y utilice datos sintéticos para la demostración académica; no existe registro público ni acceso de demostración que sustituya la autenticación.

## Recorrido recomendado

1. Seleccione el **Plan académico**: año, nivel y edad/grado. Compruebe el contexto visible antes de modificar o descargar información.
2. En **Escuela y horarios**, ADMIN crea áreas, asigna responsables y configura horarios/bloqueos. Puede crear otro contexto vacío; no copia currículo automáticamente.
3. En **Banco de temas**, agregue o consulte temas del área. La edición depende de la titularidad o del permiso compartido dentro de la misma escuela.
4. En **Mi planificación**, programe sesiones por fecha exacta, mes, estado y notas. Las fechas no se desplazan automáticamente ante bloqueos; revise avisos y solapamientos.
5. En **Avance anual**, consulte catálogo completo, totales por área y filtros. Los filtros del detalle no reducen el denominador anual.

**Temas del año es otra pantalla:** muestra 17 temas sintéticos generados para demostración; no interprete sus conteos como progreso escolar real.

## Importar sin sobrescribir a ciegas

Abra **Importaciones**, revise la vista previa y confirme expresamente que los valores entrantes tienen prioridad. Una vista previa desactualizada requiere volver a calcularla. El importador heredado se ofrece solo para PRIMARY grado 6 compatible. No importe información privada en una demostración pública.

## Exportar y resolver avisos

**Exportar plan** descarga XLSX/PDF del área y mes seleccionados. La copia v2 incluye solo catálogo heredado; excluye temas personalizados. La instantánea v4 abarca toda la escuela y sus contextos, pero **no tiene restauración automática** ni puede importarse como v2.

Ante una edición desactualizada, recargue antes de reintentar; no fuerce la sobrescritura. Una sesión expirada exige iniciar sesión nuevamente y una denegación de permisos no se resuelve cambiando identificadores.

Fuentes: [interfaz del tag](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/frontend/src/App.tsx) y [contratos del README](https://github.com/BGV14/planificador-escolar/blob/4ac89e57bb247e6764c3518d4777f3a85d894a3b/README.md). [Inicio](Home).

## Ejemplo operativo: crear un plan independiente

Con una cuenta ADMIN y datos sintéticos:

1. En **Plan académico**, despliegue **Crear plan para otro año, nivel o etapa**.
2. Elija año, nivel y edad/grado; confirme **Crear plan vacío**.
3. Compruebe la etiqueta del nuevo contexto. No espere áreas o temas copiados del año anterior.
4. Abra **Escuela y horarios**, cree un área y asigne su responsable.
5. En **Banco de temas**, cree un tema personalizado para esa área.
6. Cree su sesión y compruebe que la fecha pertenece al año seleccionado.

Un docente puede abrir contextos existentes, pero no crearlos. Si comienza con PRIMARY grado 6 ya aprovisionado, el catálogo inicial de cuatro áreas responde a la regla de inicialización, no a una copia automática de planes.

### Antes de guardar una sesión

| Campo o decisión | Comprobación |
|---|---|
| Contexto | Año/nivel/etapa correctos en el encabezado |
| Área y tema | Pertenecen al contexto y son editables por la cuenta |
| Fecha exacta | Día válido dentro del año; no cambia por seleccionar otro mes |
| Asignación mensual | Puede diferir de la fecha; revise el aviso, no oculte el conflicto |
| Estado | `Trabajado` marca completado; pendiente no equivale a trabajado |
| Bloqueos | Una fecha bloqueada rechaza la escritura; no se reubica la sesión |

Un bloqueo nuevo puede solaparse con sesiones ya guardadas: se conservan y se muestran avisos. Resolver un aviso implica revisar la planificación, no asumir una corrección automática.

## Interpretar la cobertura anual

**Avance anual** clasifica cada tema una sola vez: trabajado, planificado pendiente o no planificado. Un tema sin sesión sigue perteneciendo al catálogo. Los filtros de área y estado limitan el detalle visible, no el denominador anual. Con catálogo vacío no debe inventarse un porcentaje.

Al volver al calendario, compruebe el mes y el área. Al cambiar de contexto, la vista debe corresponder a la nueva selección y no reutilizar datos antiguos. **Temas del año**, en cambio, sigue siendo la consulta sintética separada: una coincidencia de nombres no la convierte en evidencia del catálogo real.

## Importación: puntos de decisión

1. Confirme que el contexto sea PRIMARY grado 6 compatible y que la copia sea del formato heredado admitido.
2. Pegue únicamente una copia sintética autorizada y solicite vista previa.
3. Revise campos añadidos, actualizados, sin cambio y advertencias.
4. Entienda que los valores entrantes ganan por campo; un vacío explícito también es un valor entrante.
5. Marque el consentimiento y confirme el mismo texto de la vista previa.
6. Si cambia el texto, el contexto o la revisión del plan, vuelva a previsualizar antes de confirmar.

Un error de validación o una fecha bloqueada debe impedir una confirmación parcial. La vista previa por sí sola no guarda el resultado. No trate una exportación v4 como una copia heredada importable.

## Elegir la descarga correcta

| Objetivo | Opción | Límite |
|---|---|---|
| Compartir planificación mensual | XLSX o PDF | Revise área, mes, contexto y anexos |
| Conservar mapas del catálogo heredado | v2 | Solo PRIMARY grado 6; no incluye temas personalizados |
| Conservar estructura de todos los planes | v4 | Toda la escuela; sin restauración automática implementada |

Revise anexos de fin de semana, temas sin programar, notas y discrepancias mes/fecha: la cuadrícula no debe usarse como único resumen. Cierre sesión al terminar y no publique las descargas si contienen datos privados.
