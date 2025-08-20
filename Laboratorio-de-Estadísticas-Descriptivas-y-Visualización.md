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


### 1.2 Crear el dataset simulado

Usamos una semilla fija (`set.seed(1234)`) para que todos/as obtengamos exactamente la misma base.


