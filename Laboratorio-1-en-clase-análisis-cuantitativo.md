<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Laboratorio 1 - Introducción a R</title>
</head>
<body>
  <h1>Laboratorio 1: Introducción a R</h1>
  <p>Este laboratorio está diseñado para que practiques los conceptos vistos en clase 1. A través de ejemplos nuevos, instrucciones paso a paso y preguntas orientadoras, reforzarás el uso del entorno R, variables, operadores, vectores, funciones estadísticas y la lógica del lenguaje.</p>

  <h2>0. Antes de comenzar</h2>
  <p>Abre RStudio y crea un nuevo script llamado <code>laboratorio_1.R</code>. Guarda tu script en una carpeta llamada <code>intro_r</code>.</p>

  <h2>1. Preparación del entorno</h2>
  <ol>
    <li>Asigna el directorio de trabajo con <code>setwd()</code>. Puedes usar <code>getwd()</code> para verificar.</li>
    <li>Limpia el entorno con <code>rm(list = ls())</code>.</li>
    <li>Instala el paquete <code>tidyverse</code> si no lo tienes. Luego cárgalo con <code>library(tidyverse)</code>.</li>
  </ol>
  <p><strong>Pregunta:</strong> ¿Qué sucede si llamas una función de un paquete que no está cargado?</p>

  <h2>2. Operaciones básicas y comentarios</h2>
  <p>Ejecuta los siguientes cálculos e incluye un comentario en cada línea explicando qué sucede:</p>
  <pre><code class="language-r">
  12 + 8
  100 / 25
  3^4
  (10 - 2) * 3
  </code></pre>
  <p><strong>Actividad:</strong> Crea 3 operaciones más y coméntalas tú mismo/a.</p>

  <h2>3. Variables y asignación</h2>
  <p>Declara variables para representar el número de asistentes a un evento, el costo por persona y el ingreso total. Luego responde:</p>
  <ul>
    <li>¿Qué pasa si cambias el nombre de una variable y olvidas actualizarla en el cálculo?</li>
    <li>¿Qué ocurre si usas un signo <code>=</code> en lugar de <code><-</code>?</li>
  </ul>

  <h2>4. Funciones matemáticas</h2>
  <p>Explora estas funciones y escribe qué hacen. Prueba también con otros valores.</p>
  <pre><code class="language-r">
  sqrt(81)
  abs(-120)
  round(5.6789, digits = 1)
  ceiling(3.2)
  floor(3.8)
  </code></pre>
  <p><strong>Exploración:</strong> Busca qué hace la función <code>log()</code>.</p>

  <h2>5. Vectores numéricos</h2>
  <p>Declara un vector de edades que tenga al menos 25 observaciones (debes inventártelo) y luego calcula:</p>
  <ul>
    <li>Edad promedio</li>
    <li>Edad más alta</li>
    <li>Cuántos valores son mayores de 30</li>
  </ul>
  </code></pre>

  <h2>6. Vectores de texto</h2>
  <p>Declara un vector con los nombres de tus comidas favoritas (al menos 5 valores). Luego:</p>
  <ol>
    <li>Imprime el primer y el tercer elemento</li>
    <li>Cuenta cuántas letras tiene cada nombre</li>
    <li>Agrega un nuevo elemento al final</li>
  </ol>

  <h2>7. Operadores lógicos y relacionales</h2>
  <p>Evalúa estas expresiones. Escribe en un comentario si son verdaderas o falsas y por qué:</p>
  <pre><code class="language-r">
  7 > 3
  5 == 5
  10 != 10
  (4 <= 4) & (6 > 2)
  !(8 == 9)
  </code></pre>
  <p><strong>Pregunta:</strong> ¿Qué hace el operador <code>|</code>?</p>

  <h2>8. Filtrado con vectores lógicos</h2>
  <p>Crea un vector de ingresos mensuales y usa lógica para filtrar los que superan $1.200.000:</p>
  <pre><code class="language-r">
  ingresos <- c(1000000, 1500000, 1200000, 900000, 1800000)
  </code></pre>
  <p><strong>Pregunta:</strong> ¿Cómo escribirías una condición para los ingresos iguales o menores a $1.000.000?</p>

  <h2>9. Datos aleatorios</h2>
  <p>De esta manera puedes generar una muestra aleatoria de 5 letras:</p>
  <pre><code class="language-r">
  sample(LETTERS, 5)
  </code></pre>
  <p>Crea una muestra de 7 letras y en un comentario escribe que letras te salieron</p>
  <p>Crea una muestra de 100 observaciones normales con media 0 y desviación estándar 1. Usa <code>rnorm()</code>.</p>

  <h2>10. Funciones estadísticas</h2>
  <p>Usa este vector de alturas para calcular los siguientes indicadores estadísticos:</p>
  <pre><code class="language-r">
  alturas <- c(1.65, 1.70, 1.75, 1.60, 1.80, 1.72)
  </code></pre>
  <ul>
    <li>Media</li>
    <li>Desviación estándar</li>
    <li>Resumen estadístico (summary)</li>
  </ul>
<h3>10.1. Análisis por grupos con <code>dplyr</code></h3>
<p>Ahora crea un data frame con las siguientes variables:</p>
<pre><code class="language-r">
libreria(dplyr)
personas <- tibble(
  nombre = c("Ana", "Luis", "Sofía", "Carlos", "María", "Julián", "Camila", "Pedro"),
  sexo = c("F", "M", "F", "M", "F", "M", "F", "M"),
  edad = c(23, 35, 29, 41, 31, 27, 30, 38),
  estatura = c(1.65, 1.80, 1.70, 1.75, 1.68, 1.73, 1.66, 1.78)
)
</code></pre>
<p>Usando <code>dplyr</code>, responde:</p>
<ul>
  <li>¿Cuál es la estatura promedio por sexo?</li>
  <li>¿Cuál es la edad mínima y máxima por sexo?</li>
  <li>¿Cuántas personas hay en cada grupo de sexo?</li>
</ul>

  <h2>11. Guardar y cargar objetos</h2>
  <p>Guarda las variables creadas y practica la limpieza del entorno y recarga de datos:</p>
  <pre><code class="language-r">
  save(alturas, edades, file = "mis_datos.RData")
  rm(list = ls())
  load("mis_datos.RData")
  </code></pre>
  <p>Explica que hiciste en cada línea de código en un comentario</p>

  <h2>12. Desafío final</h2>
  <p>Imagina que trabajas en una panadería. Crea las siguientes variables, debes inventarte los valores (recuerda que todos los vectores deben tener el mismo tamaño):</p>
  <ul>
    <li>Nombre de los productos (vector de texto)</li>
    <li>Precios unitarios (vector numérico)</li>
    <li>Cantidad vendida por producto (vector numérico)</li>
    <li>Calcula los ingresos por producto</li>
    <li>Filtra los productos con ingreso mayor a $150.000</li>
  </ul>
  <p><strong>Extra:</strong> Guarda el resultado en un archivo .RData y vuelve a cargarlo.</p>

</body>
</html>

