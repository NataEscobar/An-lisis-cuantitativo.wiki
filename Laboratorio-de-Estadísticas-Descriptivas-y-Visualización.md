# Laboratorio de Estadísticas Descriptivas y Visualización  

## 1. Introducción y preparación  

En este laboratorio aprenderás a **explorar y resumir datos** con estadísticas descriptivas y visualizaciones en R.  
El enfoque es **paso a paso**: cada instrucción la deberás ejecutar, observar los resultados y responder preguntas de reflexión.  

Trabajaremos primero con un **microcenso estudiantil simulado**, diseñado para ser **reproducible**, y al final deberás **replicar los mismos pasos con tu propia base de datos**.  

---

### Objetivos de esta sección
- Comprender qué son las estadísticas descriptivas y por qué son importantes.  
- Configurar el entorno en R.  
- Generar un conjunto de datos **simulado y reproducible**.  
- Explorar la estructura inicial de los datos.  

---

### Breve repaso: ¿Qué son las estadísticas descriptivas?

Las estadísticas descriptivas son un conjunto de herramientas que nos permiten **resumir, organizar y presentar la información de una base de datos**.  

Se clasifican en:  
- **Medidas de tendencia central** → resumen del valor típico (media, mediana, moda).  
- **Medidas de dispersión** → muestran qué tanto varían los datos (rango, desviación estándar, IQR).  
- **Medidas de forma** → describen la distribución (asimetría, curtosis).  

Además, los **gráficos** (histogramas, boxplots, gráficos de barras) son fundamentales para visualizar la información.  

---

### 1.1 Preparar el entorno

Abre **RStudio** y en un script nuevo escribe:  

```r
# Instalar paquetes (solo la primera vez)
install.packages(c("tidyverse", "skimr"))

# Cargar librerías
library(tidyverse)
library(skimr)
```
---

### 1.2 Crear el dataset simulado

Usamos una semilla fija (`set.seed(1234)`) para que todos/as obtengamos exactamente la misma base.

```r
# --- Reproducibilidad ---
set.seed(1234)

# --- Tamaño de muestra ---
n <- 200  # número de estudiantes

# --- Catálogos de categorías ---
programas <- c("Sociología","Antropología","Historia",
               "Literatura","Comunicación","Filosofía")
ciudades  <- c("Cali","Palmira","Jamundí","Yumbo")
generos   <- c("Mujer","Hombre","No binario","Prefiero no decir")

# --- Generación de variables ---
datos <- tibble(
  id = 1:n,
  edad = pmin(pmax(round(rnorm(n, mean = 21, sd = 3)), 16), 45),
  genero = sample(generos, n, replace = TRUE, prob = c(.56,.37,.04,.03)),
  programa = sample(programas, n, replace = TRUE, 
                    prob = c(.25,.15,.12,.18,.20,.10)),
  semestre = sample(1:10, n, replace = TRUE, 
                    prob = c(.12,.12,.12,.10,.10,.10,.09,.09,.08,.08)),
  ciudad_residencia = sample(ciudades, n, replace = TRUE, prob = c(.7,.15,.1,.05)),
  horas_cuidado = pmax(0, round(rnorm(n, mean = 12, sd = 8))),
  horas_lectura = pmax(0, round(rnorm(n, mean = 6, sd = 4))),
  bienestar = sample(1:10, n, replace = TRUE, prob = c(.02,.03,.05,.05,.1,.2,.2,.15,.12,.08))
)
```

---

Ahora vamos a visualizar la base de datos

```r
# Ver primeras filas
head(datos)
```

Salida esperada (primeras 6 filas):

```r
# A tibble: 6 × 9
     id  edad genero    programa   semestre ciudad_residencia horas_cuidado horas_lectura bienestar
  <int> <dbl> <chr>     <chr>         <int> <chr>                     <dbl>         <dbl>     <int>
1     1    23 Mujer     Filosofía         8 Cali                          7             4         9
2     2    19 Hombre    Literatura        5 Palmira                      20             8         7
3     3    22 Mujer     Sociología        1 Cali                          6             5         8
4     4    19 Mujer     Comunicación      9 Cali                          5             6         6
5     5    25 Hombre    Filosofía         2 Cali                          0             9         7
6     6    24 Hombre    Comunicación      9 Cali                         22             2         6
```
¿Te salió así?

Cómo leer esta salida:
* Cada fila es un estudiante.
* La variable `edad` muestra que en la primera fila el/la estudiante tiene 23 años.
* `genero` y `programa` son variables categóricas.
* `horas_cuidado` y `horas_lectura` son números enteros que indican cuántas horas a la semana dedica a cuidado no remunerado o a lectura recreativa.
* `bienestar es una escala del 1 al 10 que mide percepción de bienestar subjetivo.

---

### 1.3 Explorar la estructura de los datos

Ejecuta:
```r
# Estructura de la base
str(datos)
````

Salida esperada (resumen de estructura):

```r
tibble [200 × 9] (S3: tbl_df/tbl/data.frame)
 $ id              : int [1:200] 1 2 3 4 5 6 ...
 $ edad            : num [1:200] 23 19 22 19 25 24 ...
 $ genero          : chr [1:200] "Mujer" "Hombre" "Mujer" ...
 $ programa        : chr [1:200] "Filosofía" "Literatura" "Sociología" ...
 $ semestre        : int [1:200] 8 5 1 9 2 9 ...
 $ ciudad_residencia: chr [1:200] "Cali" "Palmira" "Cali" ...
 $ horas_cuidado   : num [1:200] 7 20 6 5 0 22 ...
 $ horas_lectura   : num [1:200] 4 8 5 6 9 2 ...
 $ bienestar       : int [1:200] 9 7 8 6 7 6 ...
````

Cómo leer esta salida:

* `tibble [200 × 9]` → la base tiene 200 filas (observaciones) y 9 columnas (variables).
* Las etiquetas `int`, `num`, `chr` indican el tipo de variable:
* `int` → número entero.
* `num` → número con decimales.
* `chr` → texto (carácter).

Así identificamos qué variables son numéricas (edad, horas, bienestar) y cuáles categóricas (género, programa, ciudad).

---

```r
# Dimensiones de la base
dim(datos)
````
Salida esperada:

```r
[1] 200   9
````

Cómo leer esta salida:

El primer número (`200`) → cantidad de observaciones.
El segundo número (`9) → cantidad de variables.

---

# Resumen descriptivo rápido
Ejecuta:

```r
# Resumen descriptivo rápido
skim(datos)
````
Salida esperada (extracto):

```r
── Data Summary ────────────────────────
                           Values
Name                       datos
Number of rows             200
Number of columns          9
_______________________
Column type frequency:
  character                3
  numeric                  6
________________________
Variable type: character
  skim_variable n_missing complete_rate n_unique
1 genero                0             1        4
2 programa              0             1        6
3 ciudad_residencia     0             1        4

Variable type: numeric
  skim_variable   mean    sd  p0  p25  p50  p75 p100
1 edad           21.2   3.05 16   19   21   23   32
2 semestre        5.5   2.84  1    3    6    8   10
3 horas_cuidado  11.8   8.09  0    6   11   17   37
4 horas_lectura   6.0   4.04  0    3    6    9   17
5 bienestar       6.3   1.92  1    5    6    8   10
````

### Cómo leer esta salida

- `n_missing = 0` → no hay valores perdidos.  
- `n_unique` en categóricas → cuántas categorías distintas hay (ej: `genero` tiene 4).  
- En variables numéricas aparecen medidas básicas:  
  - `mean` → promedio. Ej: en `horas_cuidado` es **11.8 horas semanales**.  
  - `sd` → desviación estándar, mide la dispersión (en `horas_cuidado` es 8.09, lo que muestra bastante variabilidad).  
  - `p0`, `p25`, `p50`, `p75`, `p100` → percentiles (mínimo, cuartiles y máximo).  
  - Ejemplo: en `horas_lectura`, el 50% de los estudiantes leen **6 horas o menos** por semana.  

---

### Preguntas de reflexión

1. Según `skim()`, ¿qué variable tiene mayor variabilidad?  
2. ¿Qué porcentaje aproximado de estudiantes tiene menos de 5 horas de lectura semanal?  
3. ¿Cuál es la moda de la variable `programa` (el programa más frecuente)?  
4. ¿Por qué crees que es útil separar variables numéricas y categóricas desde el inicio?  

