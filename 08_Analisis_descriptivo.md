## Objetivo

Este script realiza el análisis descriptivo del dataset analítico generado tras el proceso de integración, limpieza y transformación de la información procedente de las distintas fuentes clínicas y administrativas.

El objetivo es caracterizar la población de estudio y comparar las principales variables maternas, obstétricas, neonatales y asistenciales en función de la presencia de **macrosomía (LGA)** y del **origen materno**.

Todas las tablas se construyen siguiendo un formato homogéneo mediante la librería **gtsummary**, incorporando medidas descriptivas, tamaños muestrales y pruebas de comparación entre grupos.

---

## Flujo general del análisis  
El flujo general del análisis descriptivo se resume en la siguiente figura:  
  
<img width="701" height="812" alt="flujo_trabajo_analisis drawio" src="https://github.com/user-attachments/assets/d297e602-5e66-44c4-801d-294fbb3d3416" />  
  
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

Esto permite:

- mantener una copia reproducible de cada análisis
- revisar los resultados sin ejecutar nuevamente el código
- reutilizar directamente las tablas en informes y publicaciones
