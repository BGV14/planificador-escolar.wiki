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
