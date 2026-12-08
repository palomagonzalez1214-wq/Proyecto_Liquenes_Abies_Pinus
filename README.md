# Proyecto_Liquenes_Abies_Pinus

## Descripción del proyecto
Este repositorio guarda los datos organizados de nuestro muestreo de líquenes. Aquí se compara cómo cambian su frecuencia y cobertura dependiendo del tipo de árbol (*Abies* o *Pinus*) y de la orientación del tronco (cara Norte o cara Sur), dividiéndolos en tres formas de crecimiento: **costroso**, **folioso** y **fruticuloso**.

## Archivos del proyecto

* **`Liquenes_datos_organizados.xlsx`**: El archivo original con toda la información dividida en tres pestañas (`Datos`, `Datos_largos` y `Diccionario`).
* **`liquenes_datos_anchos.csv`**: La primera pestaña (`Datos`) del archivo original, con las tablas separadas por bosque y orientación del tronco más los totales generales.
* **`liquenes_datos_largos.csv`**: La tabla principal limpia y lista para trabajar o hacer gráficas (120 registros).
* **`diccionario_datos.csv`**: La guía rápida con el significado de cada columna y cómo se tomaron los datos.

## Variables principales (`liquenes_datos_largos.csv`)
| Variable | Descripción |
| :--- | :--- |
| `Equipo` | Equipo de muestreo que registró el dato. |
| `Hospedero` | Género del árbol hospedero (`Abies` o `Pinus`). |
| `Orientacion` | Exposición de la cara del tronco (`Norte` o `Sur`). |
| `Forma_crecimiento` | `Costroso`, `Folioso`, `Fruticuloso`. |
| `Frecuencia` | Número de registros observados. |
| `Cobertura_proporcion` | Proporción de cobertura registrada (0 a 1). |

## Cómo citar o usar estos datos
Si utilizas esta base de datos, por favor cita este repositorio indicando el enlace y el año de consulta. 
