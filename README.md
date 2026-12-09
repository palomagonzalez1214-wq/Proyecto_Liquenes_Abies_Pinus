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

## Parte Estadística: Análisis de Líquenes Epífitos

Este apartado contiene los scripts en Python para procesar y evaluar estadísticamente la cobertura y frecuencia de líquenes epífitos según la especie de árbol (*Abies* y *Pinus*), la orientación (**Norte** vs. **Sur**) y su forma de crecimiento (**costroso**, **folioso** y **fruticuloso**).

## Archivos

* **`graficas_proyecto_liquenes.ipynb`**: Limpia la base de datos, calcula estadísticas descriptivas (promedios, medianas, cuartiles) y genera los gráficos comparativos entre grupos.
* **`Analsis_estadistico_proeycto_liquenes.ipynb`**: Ejecuta las pruebas de hipótesis no paramétricas (Wilcoxon y Friedman) con corrección de Holm para determinar diferencias significativas.

## Requisitos

Para ejecutar los cuadernos necesitas **Python 3** y las siguientes librerías:

```bash
pip install pandas numpy scipy matplotlib seaborn


## Como citar o usar estos datos

Si utilizas esta base de datos, por favor cita este repositorio indicando el enlace y el año de consulta. 
