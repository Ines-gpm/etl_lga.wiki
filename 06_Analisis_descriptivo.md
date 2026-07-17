## Objetivo  
Una vez construido el modelo relacional y verificada la calidad de los datos mediante el proceso de control de calidad (QA), se realiza un análisis descriptivo con el objetivo de caracterizar la población de estudio y explorar las principales variables clínicas y sociodemográficas relacionadas con la macrosomía.  
  
Esta fase es el paso previo a la construcción del modelo de regresión logística, permitiendo detectar posibles patrones y relaciones entre variables que orientel el modelo posterior.   
  
## Flujo de trabajo  
El análisis seguirá la secuencia metodológica representada en la siguiente figura:  
    
<img width="250" height="642" alt="flujo_trabajo_analisis drawio" src="https://github.com/user-attachments/assets/eb3068b8-3627-4958-988d-56606d7435e5"/>  

## 1. Control de calidad
Antes de iniciar cualquier análisis, se ha verificado la calidad del conjunto de datos transformado.

Las comprobaciones incluyen:
* Valores perdidos
* Registros duplicados
* Integridad referencial entre entidades
* Consistencia de variables
* Detección de valores extremos
* Comprobación de claves primarias y foráneas

El objetivo de esta fase era detectar posibles incidencias derivadas del proceso ETL antes de realizar el análisis descriptivo.

## 2. Análisis descriptivo
Se realizará una descripción general de la población incluida en el estudio mediante estadísticos descriptivos y representaciones gráficas.

FALTA COMPLETAR

## 3. Comparación entre grupos
Además de la comparación principal entre macrosomía y no macrosomía, se estudiarán otros grupos de interés clínico.

### 3.1. Comparación según macrosomía

Se compararán:
- Características maternas
- Variables relacionadas con el embarazo
- Resultados neonatales
- Utilización de servicios sanitarios

### 3.2. Otros grupos de interés
Se podrán realizar comparaciones adicionales entre:
- Mujeres españolas frente a extranjeras
- Diversos grupos de edad entre las mujeres gestantes
- Mujeres fumadoras frente a no fumadoras
- Mujeres con y sin diabetes gestacional
- Diferentes categorías de ganancia de peso gestacional

FALTA COMPLETAR

## 4. Selección de variables  

FALTA COMPLETAR  
  
## 5. Posibles puntos de mejora del análisis

**1. Estratificar el análisis según el IMC materno inicial**  
La ganancia de peso recomendada durante el embarazo depende del IMC previo. Analizar los resultados por categorías (bajo peso, normopeso, sobrepeso y obesidad) permitiría identificar si el efecto del seguimiento prenatal sobre la macrosomía es diferente entre grupos de riesgo.  
  
**2. Incorporar diagnósticos maternos como variables de ajuste**  
Variables como diabetes gestacional, hipertensión, obesidad, preeclampsia o eclampsia son factores de riesgo conocidos para macrosomía. Ajustar el modelo por estos diagnósticos reduciría el efecto de posibles factores de confusión y permitiría estimar asociaciones más precisas.

**3. Analizar la influencia de la utilización de servicios sanitarios**  
Comparar el número de visitas a atención primaria y hospitalarias permitiría explorar si una mayor utilización del sistema sanitario se relaciona con un mejor control del embarazo o, por el contrario, con embarazos de mayor riesgo.  
  
**4. Explorar posibles interacciones entre variables**  
Evaluar si el efecto de una variable depende de otra (por ejemplo, ganancia de peso × IMC, o tabaquismo × edad materna) puede revelar subgrupos vulnerables.

FALTA COMPLETAR
