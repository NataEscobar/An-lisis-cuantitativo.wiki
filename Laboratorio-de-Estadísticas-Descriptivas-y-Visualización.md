## 1. Introducción y preparación

En este laboratorio aprenderás a explorar y resumir datos con estadísticas descriptivas y visualizaciones en R.
Primero trabajaremos con un microcenso estudiantil simulado, y al final deberás replicar los pasos con tus propios datos.

### Objetivos de esta sección

Configurar el entorno en R.

Generar un conjunto de datos reproducible.

Explorar rápidamente su estructura.

#### 1.1 Preparar el entorno

Abre RStudio y escribe:


```{r}
# Instalar paquetes (solo la primera vez)
install.packages(c("tidyverse", "skimr"))

# Cargar librerías
library(tidyverse)
library(skimr)
```
