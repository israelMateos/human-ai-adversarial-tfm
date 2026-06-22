# Sinergia Humano-IA con Modelos Espacio-Temporales para Clasificación Colaborativa y Robustez Frente a Ataques Adversariales: Resultados experimentales y datos estadísticos

Este repositorio contiene los datos en bruto y los resultados estadísticos extendidos correspondientes al Trabajo Fin de Máster titulado **"Sinergia Humano-IA con Modelos Espacio-Temporales para Clasificación Colaborativa y Robustez Frente a Ataques Adversariales"**.

Con el fin de garantizar la reproducibilidad y la transparencia empírica, se publican de forma abierta los registros crudos de todas las configuraciones evaluadas (más de 500 iteraciones del estudio de ablación), así como los datos analíticos utilizados para las pruebas estadísticas por factores.

## Estructura de los datos

Los archivos están numerados en orden cronológico y según la narrativa del documento de la memoria principal. Todos se proporcionan en formato tabular `.csv`.

### 1. Estudio de rendimiento global

Evalúa el impacto de siete factores de diseño arquitectónico sobre la exactitud (*accuracy*) en un conjunto de validación global cruzada.

* `01_global_performance_grid_raw.csv`: Resultados exhaustivos en bruto de todas las configuraciones combinadas.
* `02_global_performance_parsed_factors.csv`: Datos aplanados y agrupados por factor de diseño, utilizados para aplicar la prueba de Kruskal-Wallis y comparaciones múltiples *post-hoc* (U de Mann-Whitney).

### 2. Generalización en dominios desconocidos (LOSO)

Evalúa la capacidad de generalización de la red STGNN en una configuración "Leave-One-Session-Out" (entrenando con $N-1$ dominios y validando en el restante).

* `03_loso_generalization_grid_raw.csv`: Resultados brutos de la configuración LOSO.
* `04_loso_generalization_parsed_factors.csv`: Datos agrupados por factor para las pruebas de significancia en el entorno de generalización.

### 3. Sesión de estilos arquitectónicos y resiliencia adversarial

Resultados del experimento dinámico que separa el impacto de los humanos y de los agentes artificiales (*bots*), sometiendo a estos últimos a un ataque adversario de caja blanca (PGD) por *ensemble*.

* `05_architectural_styles_human_bot_raw.csv`: Análisis de rendimiento en el entorno limpio (híbrido vs. solo humanos).
* `06_adversarial_vulnerability_raw.csv`: Análisis de vulnerabilidad midiendo la métrica ASR (*Attack Success Rate*), para estudiar la resiliencia topológica del modelo frente a la propagación de errores sintéticos.

## Uso y referencia

Estos ficheros son el complemento analítico directo del **Capítulo 7 (Resultados)** y del **Anexo C** de la memoria del proyecto. Los estadísticos principales (baremos $\eta^2$ y $p$-valores) se detallan en dicho anexo de la memoria.

*Autor: Israel Mateos Aparicio Ruiz Santa Quiteria*  
*Tutor: Julio Alberto López Gómez*  
*Cotutora: María Gloria Bueno García*  
*VISILAB, Universidad de Castilla-La Mancha (UCLM)*
