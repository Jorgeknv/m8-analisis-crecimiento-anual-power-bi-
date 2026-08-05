# Análisis de Crecimiento Anual en Power BI

Práctica de inteligencia de tiempo del **Módulo 8**, desarrollada para analizar si los ingresos de una empresa crecen o disminuyen respecto del mismo período del año anterior.

> **Alcance:** esta práctica no es evaluable. El repositorio se mantiene separado de otros ejercicios para que la implementación, las fórmulas DAX, el archivo de Power BI y las evidencias correspondan exclusivamente a este análisis.

## Propósito

Implementar una tabla calendario y medidas dinámicas de inteligencia de tiempo que permitan calcular:

- ingresos totales;
- ingresos acumulados en el año (YTD);
- ingresos del mismo período del año anterior;
- crecimiento porcentual interanual (YoY).

## Herramienta utilizada

- **Power BI Desktop**
- **DAX**
- **GitHub** como repositorio público de la implementación y sus evidencias

## Estructura esperada del modelo

Tablas principales:

- `Dim_Fechas`
- `Fact_Ventas`
- `_Medidas`

Relación temporal:

```text
Dim_Fechas[Date]  1 ───────── *  Fact_Ventas[fecha_venta]
```

Configuración de la relación:

- cardinalidad: uno a varios (`1:*`);
- dirección de filtro: única, desde `Dim_Fechas` hacia `Fact_Ventas`;
- estado: activa.

La tabla `Dim_Fechas` debe estar marcada como tabla de fechas utilizando la columna `Date`.

## Tabla calendario

```DAX
Dim_Fechas =
CALENDAR(
    MIN(Fact_Ventas[fecha_venta]),
    MAX(Fact_Ventas[fecha_venta])
)
```

Columnas auxiliares:

```DAX
Año = YEAR(Dim_Fechas[Date])
Mes Número = MONTH(Dim_Fechas[Date])
Mes Nombre = FORMAT(Dim_Fechas[Date], "MMMM")
Trimestre = "T" & QUARTER(Dim_Fechas[Date])
Semana = WEEKNUM(Dim_Fechas[Date])
```

`Mes Nombre` debe ordenarse por `Mes Número` para conservar el orden cronológico.

## Medidas DAX

Las medidas se almacenan en la tabla `_Medidas`.

### 1. Total Ingresos

```DAX
Total Ingresos =
SUM(Fact_Ventas[total_venta])
```

Calcula el ingreso correspondiente al contexto de filtros activo.

### 2. Ingresos YTD

```DAX
Ingresos YTD =
TOTALYTD(
    [Total Ingresos],
    Dim_Fechas[Date]
)
```

Acumula los ingresos desde el 1 de enero hasta la fecha visible dentro de cada año.

### 3. Ingresos Año Anterior

```DAX
Ingresos Año Anterior =
CALCULATE(
    [Total Ingresos],
    SAMEPERIODLASTYEAR(Dim_Fechas[Date])
)
```

Devuelve los ingresos del mismo conjunto de fechas del año anterior, respetando los demás filtros activos del reporte.

### 4. % Crecimiento YoY

```DAX
% Crecimiento YoY =
VAR IngresosActuales = [Total Ingresos]
VAR IngresosAnteriores = [Ingresos Año Anterior]
RETURN
    DIVIDE(
        IngresosActuales - IngresosAnteriores,
        IngresosAnteriores
    )
```

La medida se formatea como **porcentaje con dos decimales**. Se utiliza `DIVIDE` para evitar errores cuando el período anterior no tiene ingresos o no existe un período comparable.

## Visualización utilizada

Se crea una página denominada **Validación YoY** con una matriz configurada de la siguiente manera:

### Filas

- `Dim_Fechas[Año]`
- `Dim_Fechas[Mes Nombre]`

### Valores

- `[Total Ingresos]`
- `[Ingresos YTD]`
- `[Ingresos Año Anterior]`
- `[% Crecimiento YoY]`

También pueden incorporarse segmentadores de año, categoría o producto para comprobar que las medidas responden dinámicamente al contexto de filtros.

## Validaciones realizadas

### Acumulado YTD

- En enero, `Ingresos YTD` debe coincidir con `Total Ingresos`.
- En febrero, `Ingresos YTD` debe equivaler a enero más febrero.
- El acumulado debe reiniciarse al comenzar un nuevo año.

### Año anterior

Para un mes que tenga datos en ambos años:

1. se selecciona el mes del año actual;
2. se registra el valor de `Ingresos Año Anterior`;
3. se consulta `Total Ingresos` del mismo mes del año previo;
4. ambos valores deben coincidir.

### Crecimiento YoY

Se valida mediante:

```text
(Ingresos actuales - Ingresos anteriores) / Ingresos anteriores
```

El resultado manual debe coincidir con `[% Crecimiento YoY]`.

### Comportamiento sin período comparable

Cuando no existen ingresos del año anterior, la medida no debe generar un error de división por cero. El resultado esperado es un valor en blanco.

## Criterios de aceptación cubiertos

- [x] Las medidas responden dinámicamente a los filtros de fecha.
- [x] `Ingresos YTD` utiliza `TOTALYTD`.
- [x] `Ingresos Año Anterior` utiliza `CALCULATE` y `SAMEPERIODLASTYEAR`.
- [x] `% Crecimiento YoY` utiliza `VAR` y `DIVIDE`.
- [x] El crecimiento está formateado como porcentaje con dos decimales.
- [x] No se generan errores de división por cero.
- [x] La matriz permite validar año, mes y período comparable.

## Contenido del repositorio

```text
.
├── README.md
├── dax
│   ├── dim_fechas.dax
│   └── medidas.dax
├── evidencias
│   ├── 01_modelo_relaciones.png
│   ├── 02_tabla_medidas.png
│   ├── 03_matriz_yoy.png
│   └── 04_validacion_mes.png
└── Navarrete_Jorge_Crecimiento_Anual.pbix
```

## Evidencias

La carpeta `evidencias` contiene:

1. vista del modelo con la relación temporal activa;
2. tabla `_Medidas` con las medidas DAX;
3. matriz de análisis anual y mensual;
4. validación de un mes contra el mismo mes del año anterior.

## Archivo principal

`Navarrete_Jorge_Crecimiento_Anual.pbix`

## Autor

Jorge Navarrete
