# Pandas `dtype` Cheat Sheet

> Guía rápida para definir, convertir y validar tipos de datos en DataFrames de pandas.

## Tipos recomendados para el trabajo diario

| Tipo de dato real | `dtype` recomendado | Admite nulos | Ejemplos | Cuándo usarlo |
|---|---|:---:|---|---|
| **Texto** | `"string"` | ✅ | `"ACME"`, `"Puebla"` | Nombres, descripciones, comentarios y texto en general |
| **Identificadores** | `"string"` | ✅ | RFC, pedimento, folio, código postal | Códigos que no deben utilizarse matemáticamente, aunque contengan sólo números |
| **Enteros** | `"Int64"` | ✅ | `1`, `250`, `<NA>` | Cantidades, conteos, piezas y número de operaciones |
| **Enteros sin nulos** | `"int64"` | ❌ | `1`, `250`, `5000` | Cálculos cuando existe garantía de que nunca habrá valores faltantes |
| **Decimales** | `"Float64"` | ✅ | `1500.50`, `<NA>` | Importes, pesos, cantidades decimales y métricas |
| **Decimales NumPy** | `"float64"` | Sí, mediante `NaN` | `1500.50`, `NaN` | Cálculo numérico y compatibilidad con NumPy |
| **Booleanos** | `"boolean"` | ✅ | `True`, `False`, `<NA>` | Indicadores como válido/no válido, pagado/no pagado o activo/inactivo |
| **Booleanos sin nulos** | `"bool"` | ❌ | `True`, `False` | Cuando sólo pueden existir dos estados y no hay valores faltantes |
| **Fecha y hora** | `"datetime64[ns]"` | ✅ | `2026-11-13` | Fechas de pago, creación, modificación y vencimiento |
| **Fecha con zona horaria** | `"datetime64[ns, UTC]"` | ✅ | `2026-11-13 14:00 UTC` | Registros de sistemas donde importa la zona horaria |
| **Duración** | `"timedelta64[ns]"` | ✅ | `3 days`, `05:30:00` | Diferencias entre fechas, tiempos transcurridos y SLA |
| **Categoría** | `"category"` | ✅ | `"A1"`, `"A3"`, `"F4"` | Columnas con un conjunto reducido y repetitivo de valores |
| **Objeto genérico** | `"object"` | ✅ | Valores mixtos | Datos heredados o heterogéneos; evitarlo cuando pueda usarse un tipo específico |

## Métodos de conversión recomendados

| Quiero convertir a... | Método preferido | Ejemplo |
|---|---|---|
| Texto | `.astype("string")` | `df["RFC"] = df["RFC"].astype("string")` |
| Entero nullable | `pd.to_numeric()` y `.astype("Int64")` | `df["CANTIDAD"] = pd.to_numeric(df["CANTIDAD"], errors="coerce").astype("Int64")` |
| Decimal nullable | `pd.to_numeric()` y `.astype("Float64")` | `df["IMPORTE"] = pd.to_numeric(df["IMPORTE"], errors="coerce").astype("Float64")` |
| Booleano nullable | `.astype("boolean")` | `df["VALIDO"] = df["VALIDO"].astype("boolean")` |
| Fecha | `pd.to_datetime()` | `df["FECHA"] = pd.to_datetime(df["FECHA"], errors="coerce")` |
| Categoría | `.astype("category")` | `df["CLAVE"] = df["CLAVE"].astype("category")` |
| Duración | `pd.to_timedelta()` | `df["DURACION"] = pd.to_timedelta(df["DURACION"], errors="coerce")` |

## Regla rápida de decisión

| Pregunta | Si la respuesta es sí, usa... |
|---|---|
| ¿Es texto descriptivo? | `"string"` |
| ¿Parece número, pero realmente es un código o identificador? | `"string"` |
| ¿Se utilizará para contar o hacer aritmética entera? | `"Int64"` |
| ¿Puede contener decimales? | `"Float64"` |
| ¿Representa verdadero, falso o desconocido? | `"boolean"` |
| ¿Representa una fecha y/u hora? | `datetime64[ns]` mediante `pd.to_datetime()` |
| ¿Representa tiempo transcurrido? | `timedelta64[ns]` mediante `pd.to_timedelta()` |
| ¿Tiene pocos valores posibles que se repiten mucho? | `"category"` |
| ¿No sabes todavía qué contiene? | Inspecciona primero; usa `"object"` sólo provisionalmente |

## Aplicación a datos operativos

| Columna | `dtype` recomendado | Motivo |
|---|---|---|
| `RFC` | `"string"` | Es un identificador, no un número |
| `RAZON SOCIAL` | `"string"` | Es texto descriptivo |
| `PEDIMENTO` | `"string"` | Es un identificador y puede requerir conservar ceros |
| `FOLIO` | `"string"` | Es un identificador alfanumérico |
| `CODIGO POSTAL` | `"string"` | Puede contener ceros iniciales y no se calcula |
| `CLAVE` | `"category"` | Tiene un conjunto discreto de valores como A1, A3 o F4 |
| `TIPO OPERACION` | `"category"` | Sus valores suelen repetirse |
| `CANTIDAD PEDIMENTOS` | `"Int64"` | Es un conteo y puede incluir nulos |
| `IMPORTE` | `"Float64"` | Es un valor numérico decimal y puede incluir nulos |
| `FECHA PAGO` | `"datetime64[ns]"` | Requiere operaciones de fecha |
| `FECHA RECEPCION` | `"datetime64[ns]"` | Requiere operaciones de fecha |
| `VALIDO` | `"boolean"` | Maneja `True`, `False` y `<NA>` |
| `OBSERVACIONES` | `"string"` | Es texto libre |

## Plantilla recomendada

```python
import pandas as pd

# Carga inicial
df = pd.read_excel("operaciones.xlsx")

# Conversión de texto e identificadores
df = df.astype({
    "RFC": "string",
    "RAZON SOCIAL": "string",
    "PEDIMENTO": "string",
    "FOLIO": "string",
    "OBSERVACIONES": "string",
})

# Conversión de números potencialmente sucios
df["CANTIDAD PEDIMENTOS"] = (
    pd.to_numeric(df["CANTIDAD PEDIMENTOS"], errors="coerce")
    .astype("Int64")
)

df["IMPORTE"] = (
    pd.to_numeric(df["IMPORTE"], errors="coerce")
    .astype("Float64")
)

# Conversión de fechas
df["FECHA PAGO"] = pd.to_datetime(
    df["FECHA PAGO"],
    errors="coerce"
)

# Conversión de categorías y booleanos
df["CLAVE"] = df["CLAVE"].astype("category")
df["VALIDO"] = df["VALIDO"].astype("boolean")
```

## Inspección y validación

```python
# Resumen de columnas, nulos y dtypes
df.info()

# Dtype de cada columna
df.dtypes

# Conteo de valores nulos por columna
df.isna().sum()

# Valores y frecuencias de una columna categórica
df["CLAVE"].value_counts(dropna=False)

# Seleccionar columnas por tipo
df.select_dtypes(include=["string"])
df.select_dtypes(include=["number"])
df.select_dtypes(include=["datetime"])
```

## Diferencias importantes

| Tipo tradicional | Tipo nullable de pandas | Diferencia principal |
|---|---|---|
| `"int64"` | `"Int64"` | `Int64` admite `<NA>` |
| `"float64"` | `"Float64"` | `Float64` usa el sistema nullable de pandas |
| `"bool"` | `"boolean"` | `boolean` admite `<NA>` |
| `"object"` | `"string"` | `string` expresa claramente que la columna contiene texto |

> **Regla de oro:** elige el `dtype` según lo que el dato representa, no según cómo se ve. Un folio como `"00123456"` parece numérico, pero debe conservarse como `string` porque es un identificador, no una cantidad.
