## Objetivo

El objetivo de este proceso es construir el conjunto de datos analítico final a partir de las entidades obtenidas tras el proceso ETL.

Para ello se integran las diferentes entidades del modelo entidad-relación en un único conjunto de datos y posteriormente se generan las variables derivadas necesarias para el análisis descriptivo y los modelos de regresión logística.

El dataset final contiene un registro por recién nacido. En los embarazos múltiples existen varios registros asociados a un mismo embarazo, compartiendo las variables maternas y del embarazo.

---

## Flujo de construcción

La construcción del dataset analítico se desarrolla en cuatro etapas:

1. Carga de las entidades transformadas
2. Construcción del dataset base mediante la integración de las entidades del modelo E/R
3. Generación de variables derivadas
4. Exportación del dataset analítico final  
  
<img width="781" height="231" alt="Flujo_creación_dataset_analítico drawio" src="https://github.com/user-attachments/assets/445bf524-0691-44d3-a5e4-ff7df86bb24a" />  
  
---

## Carga de entidades

Se cargan las entidades generadas durante el proceso ETL:

- EMBARAZO
- MADRE
- HIJO
- USO_SERVICIO
- DIAGNÓSTICO
- SITUACIÓN_ADMIN_MADRE

Durante esta fase se convierten las variables temporales al tipo fecha para facilitar los cálculos posteriores.

---

## Construcción del dataset base

El dataset base contiene únicamente variables originales procedentes de las entidades del modelo entidad-relación. No se generan todavía variables derivadas.

La integración se realiza mediante uniones (`left_join`) utilizando los identificadores definidos en el modelo.

### Variables procedentes de EMBARAZO

Se incorporan las principales variables clínicas del embarazo:
- Identificador de embarazo
- Identificador de madre
- Fecha de última regla (FUR)
- Fecha del parto
- Fecha de la primera visita prenatal
- Edad materna
- Peso inicial
- Peso final
- Ganancia de peso
- IMC inicial
- IMC final
- Consumo de tabaco
- Consumo de alcohol
- Antecedentes obstétricos
- Tipo de parto

### Variables procedentes de MADRE

Se incorporan las variables permanentes de la madre:

- Nacionalidad
- Talla

### Variables procedentes de HIJO

Se añaden las variables neonatales:
- Identificador del recién nacido
- Peso al nacimiento
- Edad gestacional
- Talla
- Perímetro craneal

Además, se genera una variable binaria de macrosomía.

Se considera macrosomía cuando el peso al nacimiento es igual o superior a 4500 gramos.

### Variables procedentes de USO_SERVICIO

Se incorporan los indicadores de utilización de servicios sanitarios:

- Número de visitas prenatales
- Número de visitas hospitalarias
- Número de visitas de Atención Primaria

### Variables procedentes de SITUACIÓN_ADMIN_MADRE

La información administrativa se incorpora utilizando el año de inicio del embarazo (año de la FUR).

Se añaden las siguientes variables:

- TSI
- ZBS
- Índice de privación

---

## Variables derivadas

Una vez construido el dataset base se generan las variables necesarias para el análisis estadístico.

### Peso analítico del embarazo

El dataset contiene un registro por recién nacido. En consecuencia, los embarazos múltiples aparecen representados por varios registros.

Para evitar que estos embarazos tengan una influencia desproporcionada en los análisis, se calcula un peso analítico definido como:

$$peso = \frac{1}{número de hijos del embarazo}$$

De esta forma, todos los embarazos contribuyen con el mismo peso total, independientemente del número de recién nacidos.

### Edad gestacional en la primera visita prenatal

Se calcula el número de semanas transcurridas entre la Fecha de Última Regla (FUR) y la primera visita prenatal. Esta variable permite caracterizar el momento de inicio del seguimiento obstétrico.

### Inicio precoz del control prenatal

Se genera una variable binaria y se considera inicio precoz cuando la primera visita prenatal se realiza durante las primeras 12 semanas de gestación, siguiendo las recomendaciones de la Organización Mundial de la Salud.

### Número esperado de visitas prenatales

Se calcula el número esperado de visitas utilizando el calendario clásico de seguimiento prenatal recomendado por el American College of Obstetricians and Gynecologists (ACOG).

El cálculo considera:

- semana de inicio del seguimiento
- edad gestacional al parto

La frecuencia de visitas utilizada es:

- una visita cada cuatro semanas hasta la semana 28
- una visita cada dos semanas entre las semanas 28 y 36
- una visita semanal desde la semana 36 hasta el parto

### Índice de Kessner

Se calcula el índice de adecuación del seguimiento prenatal según el método de Kessner.

La clasificación combina:

- trimestre de inicio del seguimiento
- número de visitas prenatales
- duración de la gestación

En gestaciones pretérmino, el número mínimo de visitas requerido se ajusta proporcionalmente a la edad gestacional.

El índice se clasifica en:

- Adecuado
- Intermedio
- Inadecuado

### Índice APNCU

También se calcula el índice APNCU (Adequacy of Prenatal Care Utilization o índice de Kotelchuck).

Este indicador combina:

- momento de inicio del seguimiento prenatal
- porcentaje de visitas realizadas respecto a las visitas esperadas

La clasificación utilizada es:

- Inadecuado
- Intermedio
- Adecuado
- Adecuado Plus

### Complicaciones obstétricas

A partir de la entidad DIAGNÓSTICO se generan variables binarias que indican la presencia de determinadas complicaciones durante el embarazo.

Únicamente se consideran los diagnósticos registrados entre la FUR y la fecha del parto.

Las variables generadas son:

- Diabetes gestacional
- Hipertensión gestacional
- Preeclampsia
- Eclampsia

Los embarazos sin diagnósticos compatibles se consideran negativos para dichas complicaciones.

### Ganancia excesiva de peso

Se genera una variable binaria que identifica la ganancia excesiva de peso durante el embarazo.

Los puntos de corte dependen del IMC inicial siguiendo las recomendaciones clínicas habituales:

| IMC inicial | Ganancia excesiva |
|-------------|-------------------|
| <18.5 | >18 kg |
| 18.5–24.9 | >16 kg |
| 25–29.9 | >11.5 kg |
| ≥30 | >9 kg |

### Madre extranjera

Se construye una variable binaria que clasifica la nacionalidad materna como:

- España (`0`)
- Extranjera (`1`)

### Región global de origen

Además de la clasificación anterior, se genera una variable basada en la clasificación propuesta por Juárez et al. (Scientific Reports, 2025).

Los países se agrupan en:

- Global North
- Global South

España, los países de la Unión Europea, Canadá y Estados Unidos se clasifican como Global North y el resto de nacionalidades se consideran Global South.

---

## Conversión de variables categóricas

Antes de exportar el dataset, las variables categóricas y binarias se convierten al tipo factor para facilitar su utilización en los análisis estadísticos.

Entre ellas se incluyen:

- consumo de tabaco
- consumo de alcohol
- macrosomía
- inicio precoz del control prenatal
- madre extranjera
- diabetes gestacional
- hipertensión gestacional
- preeclampsia
- eclampsia
- ganancia excesiva de peso
- tipo de parto
- TSI
- ZBS

---

## Dataset analítico final

Finalmente se exporta el conjunto de datos `dataset_analitico.csv`.

Este dataset constituye la base utilizada en todos los análisis descriptivos, inferenciales y modelos de regresión desarrollados posteriormente.  
  
