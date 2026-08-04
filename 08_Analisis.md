# Introducción a los análisis
El flujo general de los análisis que se han realizado es el que se muestra en la siguiente figura:  
  
<img width="701" height="812" alt="flujo_trabajo_analisis drawio" src="https://github.com/user-attachments/assets/d297e602-5e66-44c4-801d-294fbb3d3416" />   
  
# Análisis descriptivo  
  
## Objetivo

Esta primera parte del documento realiza el análisis descriptivo del dataset analítico generado tras el proceso de integración, limpieza y transformación de la información procedente de las distintas fuentes clínicas y administrativas.

El objetivo es caracterizar la población de estudio y comparar las principales variables maternas, obstétricas, neonatales y asistenciales en función de la presencia de **macrosomía (LGA)** y del **origen materno**.

Todas las tablas se construyen siguiendo un formato homogéneo mediante la librería **gtsummary**, incorporando medidas descriptivas, tamaños muestrales y pruebas de comparación entre grupos.

---

## Flujo general del análisis  
  
En concreto, el análisis descriptivo, sigue la siguiente secuencia de trabajo:  
1. Carga del dataset analítico
2. Preparación de los datos
3. Definición de funciones auxiliares para la creación de tablas
4. Generación de tablas descriptivas
5. Exportación automática de las tablas en formato HTML  
  
---

## Dataset de entrada

El análisis utiliza como entrada el fichero: `dataset_analitico.csv`. Este dataset contiene todas las variables necesarias para el estudio, ya integradas y derivadas.

Incluye información sobre:

- características maternas
- embarazo
- recién nacido
- comorbilidades
- seguimiento prenatal
- utilización de servicios sanitarios
- variables derivadas utilizadas posteriormente en el análisis estadístico

---

## Preparación de los datos

En esta fase únicamente se realiza una transformación orientada a mejorar la interpretación clínica de una de las variables, ya que el dataset analítico ya ha sido previamente depurado y preparado durante la fase ETL.  
  
**Conversión del peso neonatal:**  
El peso al nacimiento se almacena originalmente en gramos y para facilitar la interpretación clínica y mantener la coherencia con el peso de la madre, se convierte a kilogramos dividiendo el valor entre 1000.

---

## Funciones auxiliares

Con el fin de evitar código repetitivo en todas las tablas, se definen varias funciones reutilizables.

### Función `tabla_estilo()`

Esta función aplica automáticamente el formato estándar utilizado en todas las tablas descriptivas.

Incluye:

- columna con el número de observaciones
- columna de totales
- incorporación automática de pruebas de comparación entre grupos y cálculo de sus correspondientes valores p
- prueba de Wilcoxon para variables continuas
- prueba Chi-cuadrado para variables categóricas
- formateo de p-valores (3 decimales)
- resaltado en negrita de resultados estadísticamente significativos
- formato homogéneo de etiquetas

Su utilización garantiza que todas las tablas tengan exactamente la misma estructura.

### Función `tabla_estilo_strata()`

Esta función es equivalente a la anterior, pero está diseñada para tablas estratificadas mediante `tbl_strata()`. En este caso no se añade la columna de totales, ya que cada estrato representa una población independiente.

### Función `save_table()`

Permite exportar automáticamente cada tabla al directorio de resultados. Las tablas se guardan en formato HTML mediante la librería **gt**.

---

## Tablas generadas

El script produce cinco tablas principales y una tabla suplementaria.

### Tabla 1: Baseline characteristics according to maternal origin (Spain vs Foreign) and LGA status

**Objetivo:** Describir las características basales de la población según el origen materno y la presencia de macrosomía neonatal.  
  
**Estratificación:**
- origen materno: España/Extranjera
- macrosomía neonatal: Sí/No

Se incluyen variables referentes a:  
  
**Características maternas:**  
- Edad
- Talla
- Peso inicial
- IMC inicial
- Ganancia ponderal
- Consumo de tabaco
- Consumo de alcohol

**Embarazo:**  
- Edad gestacional
- Tipo de parto

**Recién nacido:**  
- Peso al nacimiento
- Talla
- Perímetro craneal

Para cada variable se muestran:
- mediana
- primer cuartil
- tercer cuartil

o bien:

- frecuencia absoluta
- porcentaje

### Tabla suplementaria S1: Baseline characteristics according to maternal origin

Amplía la Tabla 1 incorporando variables adicionales relacionadas con:

**Comorbilidades maternas:**  
- Diabetes gestacional
- Hipertensión gestacional
- Preeclampsia
- Eclampsia

**Seguimiento prenatal:**  
- Semana de la primera visita
- Inicio precoz del seguimiento
- Número de visitas
- Visitas esperadas
- Porcentaje de cumplimiento
- Índice de Kessner
- Índice APNCU

**Utilización de servicios:**  
- Atención Primaria
- Hospital

Esta tabla proporciona una caracterización completa de las diferencias existentes entre madres españolas y extranjeras.

### Tabla 2: Baseline characteristics according to Global North vs Global South and LGA status

Repite el análisis descriptivo de la Tabla 1, sustituyendo la clasificación por nacionalidad por una agrupación geográfica:

- Global North
- Global South

El objetivo es estudiar posibles diferencias según grandes regiones de origen.

### Tabla 3: Maternal comorbidities associated with LGA

Resume la frecuencia de las principales patologías maternas relacionadas con el embarazo:

- Diabetes gestacional
- Hipertensión gestacional
- Preeclampsia
- Eclampsia

comparando embarazos con y sin macrosomía neonatal.

### Tabla 4: Prenatal follow-up and healthcare utilisation

**Objetivo:** Describir la utilización de recursos sanitarios durante el embarazo.

Incluye:  
- **Seguimiento obstétrico:** Número de visitas prenatales 
- **Atención sanitaria:** 
    - Visitas en Atención Primaria 
    - Visitas hospitalarias

El análisis se presenta estratificado por:

- origen materno
- macrosomía neonatal

### Tabla 5: Adequacy of prenatal care according to neonatal macrosomia

**Objetivo:** Evaluar la adecuación del seguimiento prenatal e incluye indicadores relacionados con:

**Inicio del seguimiento:**  
- Semana de la primera visita
- Inicio precoz

**Adecuación del seguimiento:**  
- Número de visitas realizadas
- Número de visitas esperadas
- Porcentaje de cumplimiento
- Índice de Kessner
- Índice APNCU

El objetivo es estudiar si existen diferencias en la calidad del seguimiento prenatal entre embarazos con y sin macrosomía neonatal.

---

## Estadística utilizada

Las variables continuas se resumen mediante:

- mediana
- primer cuartil
- tercer cuartil

Las variables categóricas se describen mediante:

- frecuencia absoluta
- porcentaje

Las comparaciones entre grupos utilizan:

| Tipo de variable | Prueba estadística |
|------------------|--------------------|
| Continua | Wilcoxon rank-sum test |
| Categórica | Chi-cuadrado de Pearson |

Los valores de **p < 0.05** aparecen resaltados automáticamente.

---

## Exportación de resultados

Todas las tablas generadas se exportan automáticamente en formato HTML al directorio de resultados del proyecto.
  
---  
---  
  
# Análisis multivariante  
  
## Objetivo

Esta segunda parte del documento realiza el análisis multivariante del estudio mediante modelos de regresión logística para evaluar la asociación entre el origen materno y la macrosomía neonatal (LGA).

El análisis se desarrolla en dos fases complementarias:

1. **Análisis principal**, basado en una secuencia jerárquica de modelos de regresión logística con distintos niveles de ajuste.
2. **Análisis de sensibilidad**, utilizando Propensity Score Matching (PSM) para construir una cohorte emparejada de madres españolas y extranjeras con características basales comparables y comprobar la robustez de los resultados obtenidos en el análisis principal.

En todos los modelos se estiman Odds Ratios (OR), intervalos de confianza del 95% y se realizan diferentes procedimientos de diagnóstico para evaluar la calidad del ajuste.

---

## Flujo general del análisis

El análisis sigue la siguiente secuencia de trabajo:

1. Carga del dataset analítico
2. Definición de funciones auxiliares
3. Construcción de los modelos de regresión logística
4. Evaluación del rendimiento de cada modelo
5. Generación de una tabla resumen con los modelos principales
6. Construcción de una cohorte emparejada mediante Propensity Score Matching
7. Repetición de los mismos modelos sobre la cohorte emparejada
8. Generación de la tabla resumen del análisis de sensibilidad
9. Exportación automática de resultados  
  
---

## Dataset de entrada

El análisis utiliza como entrada el fichero: `dataset_analitico.csv`

Este conjunto de datos corresponde al dataset analítico generado durante la fase de integración y transformación de datos e incluye todas las variables necesarias para el análisis multivariante.

Entre ellas se encuentran:

- variables maternas
- características obstétricas
- variables neonatales
- comorbilidades
- seguimiento prenatal
- utilización de servicios sanitarios
- variables derivadas
- variable de exposición (origen materno)
- variable resultado (macrosomía neonatal)

---

## Funciones auxiliares

Para evitar la repetición de código se definen varias funciones reutilizables.

### Función `obtener_OR()`

Los modelos de regresión logística estiman sus coeficientes en escala logarítmica (log-odds).

Esta función transforma automáticamente dichos coeficientes a **Odds Ratios (OR)** e incorpora los correspondientes intervalos de confianza del 95%. De esta forma, los resultados pueden interpretarse directamente.

### Función `diagnostico_modelo()`

Cada modelo ajustado es sometido a una evaluación diagnóstica para comprobar su estabilidad y calidad. La función realiza automáticamente cuatro procedimientos.

#### 1. Multicolinealidad

Se calcula el **Variance Inflation Factor (VIF)** para detectar posibles correlaciones elevadas entre variables explicativas.

Valores bajos indican ausencia de problemas importantes de colinealidad.

#### 2. Pseudo R²

Se calcula el **Pseudo R²**, utilizado para comparar el rendimiento global entre modelos puesto que permite evaluar si la incorporación de nuevas variables mejora el ajuste.

#### 3. Calibración

Se aplica el test de **Hosmer-Lemeshow**, que compara las probabilidades predichas por el modelo con las probabilidades observadas.

Un valor de **p > 0.05** indica que el modelo presenta una calibración adecuada.

#### 4. Capacidad discriminativa

Se calcula la curva ROC y el área bajo la curva (AUC). Esta medida evalúa la capacidad del modelo para distinguir correctamente entre recién nacidos con y sin macrosomía.

Valores de AUC próximos a 1 indican una excelente capacidad discriminativa.

---

## Modelos de regresión logística

### Estrategia de modelización

Se construyen cuatro modelos de regresión logística de forma jerárquica, donde cada modelo incorpora un mayor grado de ajuste con respecto al anterior para evaluar la estabilidad de la asociación entre el origen materno y la macrosomía neonatal.

Todos los modelos utilizan:

- **Variable dependiente:** Macrosomía neonatal (Sí/No)
- **Variable principal de exposición:** Origen materno (madre española vs madre extranjera)

### Modelo 1: Asociación cruda

Incluye únicamente la variable de exposición y  su objetivo es estimar la asociación no ajustada entre el origen materno y la macrosomía neonatal.

### Modelo 2: Ajuste por factores maternos basales

Incorpora potenciales factores de confusión presentes antes o al inicio del embarazo:

- edad materna
- IMC inicial
- talla
- ganancia ponderal
- consumo de tabaco
- consumo de alcohol
- embarazos previos
- índice de privación

Este modelo estima la asociación entre el origen materno y la macrosomía neonatal tras ajustar por potenciales factores de confusión maternos presentes antes o al inicio del embarazo.

### Modelo 3: Ajuste adicional por índice de Kessner

Al Modelo 2 se añade: índice de Kessner

El objetivo es evaluar si la adecuación del seguimiento prenatal modifica la asociación observada.

### Modelo 4: Ajuste adicional por índice APNCU

Se replica la estrategia del Modelo 3 sustituyendo el índice de Kessner por el índice APNCU. Esto permite comprobar la robustez de los resultados utilizando dos medidas alternativas de adecuación del control prenatal.

---

## Tabla resumen de modelos

Una vez ajustados los cuatro modelos, los resultados se integran en una única tabla comparativa.

La tabla muestra para cada modelo:

- Odds Ratio (OR)
- intervalo de confianza del 95 %
- variables incluidas

Esta organización facilita la comparación de la estabilidad de las estimaciones conforme aumenta el grado de ajuste.

La tabla se exporta automáticamente en formato HTML.

---

## Análisis de sensibilidad mediante Propensity Score Matching

### Objetivo

El análisis principal puede verse afectado por diferencias basales entre madres españolas y extranjeras.

Con el fin de reducir este posible sesgo de confusión, se realiza un análisis de sensibilidad utilizando **Propensity Score Matching (PSM)**.

El objetivo no es sustituir el análisis principal, sino comprobar si las asociaciones observadas permanecen cuando ambos grupos presentan características basales comparables.

### Construcción del propensity score

El propensity score se estima mediante un modelo de regresión logística que incluye exclusivamente variables disponibles antes o al inicio del embarazo.

Las covariables utilizadas son:

- edad materna
- IMC inicial
- talla
- embarazos anteriores
- nacimientos anteriores
- abortos anteriores
- consumo de tabaco
- consumo de alcohol
- índice de privación
- TSI
- zona básica de salud

### Emparejamiento

El emparejamiento se realiza mediante:

- vecino más próximo (Nearest Neighbor Matching)
- relación 1:1
- sin reemplazo (cada madre sólo puede formar parte de un único par emparejado)
- caliper = 0.2

Antes del emparejamiento, se eliminan los registros con valores perdidos en cualquiera de las variables utilizadas para estimar el propensity score.

### Evaluación del balance

Tras el emparejamiento se comprueba el equilibrio entre ambos grupos mediante:

- resumen del matching
- standardized mean differences
- Love Plot

Estas herramientas permiten verificar que las covariables presentan una distribución similar entre madres españolas y extranjeras tras el proceso de emparejamiento.

---

## Modelos tras Propensity Score Matching

Una vez obtenida la cohorte emparejada, se repiten exactamente los mismos cuatro modelos de regresión logística utilizados en el análisis principal.

La única diferencia es que ahora los modelos se ajustan sobre la población emparejada obtenida mediante Propensity Score Matching.

Esto permite comprobar si las asociaciones observadas inicialmente permanecen cuando ambos grupos presentan características basales comparables.

La estructura de los modelos es idéntica:

- Modelo 1: asociación cruda
- Modelo 2: ajuste por factores maternos
- Modelo 3: ajuste adicional por índice de Kessner
- Modelo 4: ajuste adicional por índice APNCU

Cada modelo vuelve a someterse al mismo procedimiento diagnóstico:

- VIF
- Pseudo R²
- Hosmer-Lemeshow
- Curva ROC

---

## Tabla resumen tras Propensity Score Matching

Los cuatro modelos ajustados sobre la cohorte emparejada se integran en una segunda tabla resumen.

Esta tabla permite comparar los resultados del análisis principal con los obtenidos tras el emparejamiento y evaluar la robustez de las asociaciones observadas. También se exporta automáticamente en formato HTML.

---

## Estadística utilizada

Los modelos se estiman mediante regresión logística binaria.

Los resultados se presentan como:

- Odds Ratio (OR)
- Intervalo de confianza del 95 %
- p-value

El rendimiento de los modelos se evalúa mediante:

| Procedimiento | Objetivo |
|--------------|----------|
| VIF | Detectar multicolinealidad |
| Pseudo R² | Comparar el ajuste entre modelos |
| Hosmer-Lemeshow | Evaluar la calibración |
| Curva ROC (AUC) | Evaluar la capacidad discriminativa |

---

## Exportación de resultados

El script genera automáticamente:

- Tabla resumen de los cuatro modelos principales
- Tabla resumen de los cuatro modelos tras Propensity Score Matching

Ambas tablas se exportan en formato HTML al directorio de resultados del proyecto.
