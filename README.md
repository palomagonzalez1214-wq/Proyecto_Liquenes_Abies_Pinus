# Proyecto_Liquenes_Abies_Pinus

## Descripción del proyecto
Este repositorio contiene los datos organizados y el diccionario de variables del muestreo de líquenes epífitos según su forma de crecimiento (**costroso**, **folioso** y **fruticuloso**), evaluando el efecto del hospedero (*Abies* vs. *Pinus*) y la orientación en el tronco (**Norte** vs. **Sur**).

## Estructura del repositorio
* `data/raw/`: Archivo Excel original (`Liquenes_datos_organizados.xlsx`).
* `data/processed/`: Archivos en formato `.csv` listos para análisis estadístico (`liquenes_datos_largos.csv`) y el diccionario de variables (`diccionario_datos.csv`).

## Variables principales (`liquenes_datos_largos.csv`)
| Variable | Descripción |
| :--- | :--- |
| `Equipo` | Equipo de muestreo que registró el dato. |
| `Hospedero` | Género del árbol hospedero (`Abies` o `Pinus`). |
| `Orientacion` | Exposición de la cara del tronco (`Norte` o `Sur`). |
| `Forma_crecimiento` | Biotipos de líquenes: `Costroso`, `Folioso`, `Fruticuloso`. |
| `Frecuencia` | Número de registros/presencias observadas. |
| `Cobertura_proporcion` | Proporción de cobertura registrada (0 a 1). |

## Cómo citar o usar estos datos
Si utilizas esta base de datos, por favor cita este repositorio indicando el enlace y el año de consulta.
