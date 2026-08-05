# Evidencias de la implementación

Esta carpeta reúne las capturas utilizadas para verificar la implementación del análisis de crecimiento anual en Power BI.

## 1. Modelo y relaciones

**Archivo:** `01_modelo_relaciones.png`

Muestra el modelo de datos con:

- `Dim_Fechas[Date]` relacionada con `Fact_Ventas[fecha_venta]`.
- Cardinalidad uno a varios (`1:*`).
- Dirección de filtro única desde la dimensión hacia la tabla de hechos.
- Relación activa.
- Relaciones existentes con clientes, productos y categorías.

## 2. Tabla de medidas

**Archivo:** `02_tabla_medidas.png`

Muestra la tabla `_Medidas` con las siguientes medidas DAX:

- `Total Ingresos`
- `Ingresos YTD`
- `Ingresos Año Anterior`
- `% Crecimiento YoY`

## 3. Matriz de análisis YoY

**Archivo:** `03_matriz_yoy.png`

Muestra la matriz organizada por año y mes con:

- ingresos del período;
- acumulado anual;
- ingresos del mismo período del año anterior;
- variación porcentual interanual.

En el período comparable de enero a julio:

- Ingresos 2024: `$18,814.00`
- Ingresos del mismo período de 2023: `$13,026.00`
- Crecimiento YoY: `44.43%`

El total general de la matriz fue desactivado para evitar una interpretación incorrecta al combinar años distintos.

## 4. Validación de un mes

**Archivo:** `04_validacion_mes.png`

Comprueba que `Ingresos Año Anterior` devuelve el valor correspondiente al mismo mes del año previo.

La validación confirma que el valor mostrado para marzo de 2024 como año anterior coincide con el ingreso total de marzo de 2023.

## Resultado

Las evidencias confirman que:

- las medidas responden dinámicamente a los filtros;
- `Ingresos YTD` acumula correctamente dentro de cada año;
- `SAMEPERIODLASTYEAR` recupera el período comparable;
- `% Crecimiento YoY` utiliza `DIVIDE` y no genera errores cuando no existe un período anterior.
