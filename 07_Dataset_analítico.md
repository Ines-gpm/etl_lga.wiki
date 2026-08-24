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
4. Asignacion de cada hijo a su estado LG mediante la tabla de referencia (`LGA_tabla.R`)
5. Exportación del dataset analítico final  
  
<img width="821" height="231" alt="Flujo_creación_dataset_analítico drawio" src="https://github.com/user-attachments/assets/fc098f5c-09eb-4077-8ebd-626735f07a72" />  
  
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

Se considera macrosomía cuando el peso al nacimiento es igual o superior a 4000 gramos.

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

$$peso = \frac{1}{número\ de\ hijos\ del\ embarazo}$$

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
  
#### Comparación entre el índice de Kessner y el índice APNUC  
  
| Característica | Índice de Kessner | Índice APNCU (Adequacy of Prenatal Care Utilization) |
|----------------|-------------------|------------------------------------------------------|
| **Objetivo** | Evaluar la adecuación del seguimiento prenatal considerando el momento de inicio y el número de visitas realizadas. | Evaluar la adecuación del seguimiento prenatal considerando el momento de inicio y el porcentaje de visitas realizadas respecto a las esperadas. |
| **¿Qué evalúa?** | Si la gestante inició el seguimiento en un momento adecuado y recibió un número suficiente de visitas prenatales. | Si la gestante inició precozmente el seguimiento y realizó un porcentaje suficiente de las visitas recomendadas. |
| **Variables utilizadas** | Semanas de la primera visita, número de visitas prenatales y edad gestacional al nacimiento. | Semanas de la primera visita, número de visitas prenatales y número de visitas esperadas. |
| **Dependencia de la edad gestacional al parto** | Sí. En este estudio el número mínimo de visitas se ajusta proporcionalmente en los embarazos pretérmino según la edad gestacional al nacimiento. | Sí, de forma indirecta. El número de visitas esperadas depende de la duración del embarazo, por lo que el porcentaje de utilización queda ajustado a la edad gestacional. |
| **Inicio del seguimiento considerado adecuado** | Primera visita durante el primer trimestre (≤13 semanas). | Primera visita precoz (≤16 semanas). |
| **Evaluación del número de visitas** | Se compara el número de visitas realizadas con un número mínimo exigido (9 visitas en gestaciones ≥36 semanas o un mínimo ajustado proporcionalmente en gestaciones pretérmino). | Se calcula el porcentaje de visitas realizadas respecto a las visitas esperadas para esa gestación. |
| **Criterio principal de clasificación** | Combina el trimestre de inicio del seguimiento y el cumplimiento del número mínimo de visitas. | Combina el momento de inicio del seguimiento y el porcentaje de utilización de las visitas esperadas. |
| **Categorías utilizadas en este estudio** | Inadecuado, Intermedio y Adecuado. | Inadecuado, Intermedio y Adecuado. |
| **Clasificación de seguimiento adecuado** | Primera visita en el primer trimestre y número de visitas igual o superior al mínimo exigido. | Inicio precoz y ≥80% de las visitas esperadas. |
| **Clasificación intermedia** | Primera visita en el segundo trimestre o inicio precoz con un número de visitas inferior al mínimo pero ≥5 visitas. | Inicio precoz y realización del 50–79% de las visitas esperadas. |
| **Clasificación inadecuada** | Inicio en el tercer trimestre o seguimiento claramente insuficiente. | Inicio tardío (>16 semanas) o realización de <50% de las visitas esperadas. |
| **Forma de medir la utilización del seguimiento** | Número absoluto de visitas, ajustado en este estudio según la duración del embarazo. | Porcentaje de visitas realizadas respecto a las visitas esperadas. |
| **Nivel de exigencia** | Moderado. Se basa en un número mínimo de visitas y el trimestre de inicio. | Más sensible a la intensidad del seguimiento, ya que valora el grado de cumplimiento de las visitas esperadas. |
| **Aplicación en este estudio** | Variable de ajuste en el Modelo 3 de regresión logística. | Variable de ajuste en el Modelo 4 como medida alternativa de adecuación del seguimiento prenatal. | 
  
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
  
### Integración de la tabla de referencia de LGA y Macrosomía (`LGA_tabla.R`)  
  
Como paso previo a la definición final de las variables de crecimiento fetal en el dataset analítico, se procesa de forma automatizada el script específico LGA_tabla.R:  
  
* Mediante la función `expand.grid()`, se crea una malla completa que combina todas las semanas gestacionales de la 24 a la 42, los dos tipos de parto agrupados (vaginal y cesarea) y las dos categorías de paridad (primipara y multipara). 
* Se calculan y asignan los valores de peso de corte correspondientes al percentil 97 promedio (p97_promedio), derivados de promediar las tablas originales de referencia para ambos sexos. 
* La tabla resultante se integra mediante un left_join con el dataset principal utilizando tres coincidencias simultáneas: `edad_gestacional_nacimiento`, `tipo_parto_agrupado` y `paridad`. Esto permite evaluar de forma individualizada la condición de LGA (lga_p97) y categorizar los subniveles de macrosomía absoluta.  
  
---  
  
### Análisis de LGA y Macrosomía  
A partir de los datos neonatales y obstétricos, se generan variables adicionales para evaluar el crecimiento fetal:  
  
* Tipo de parto agrupado (`tipo_parto_agrupado`): Se unifican las categorías de parto espontáneo, inducido y no determinado bajo una misma denominación de tipo vaginal o similar, distinguiéndolas de la cesárea. 
* Paridad (`paridad`): Se define la paridad según los antecedentes de nacimientos, clasificando a la gestante como primípara o multípara. 
* Recién nacido grande para la edad gestacional (`lga_p97`): Se integra el dataset con la tabla de referencia cruzando por edad gestacional al nacimiento, tipo de parto agrupado y paridad, considerando la condición de LGA (lga_p97 = 1) cuando el peso al nacimiento supera el percentil 97 unificado de dicha referencia. 
* Macrosomía absoluta (`macrosomia_absoluta`): Se establece un subanálisis complementario que categoriza el peso del recién nacido en tres niveles: mayor de 4500 g, rango entre 4000 y 4500 g, y normopeso/menor de 4000 g. 
  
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
- tipo_parto_agrupado
- paridad
- lga_p90

---

## Dataset analítico final

Finalmente se exporta el conjunto de datos `dataset_analitico.csv`.

Este dataset constituye la base utilizada en todos los análisis descriptivos, inferenciales y modelos de regresión desarrollados posteriormente.  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_embarazo | Integer | Identificador único del embarazo. | ETL |
| id_madre | Character | Identificador único de la madre. | MADRE |
| id_hijo | Character | Identificador único del recién nacido. | HIJO |
| fur | Date | Fecha de última regla. | EMBARAZO |
| fecha_parto | Date | Fecha del parto. | EMBARAZO |
| primera_visita_fecha | Date | Fecha de la primera visita prenatal registrada. | EMBARAZO |
| edad | Integer | Edad materna al inicio del embarazo. | EMBARAZO |
| peso_inicial | Numeric | Primer peso registrado durante el embarazo (kg). | EMBARAZO |
| peso_final | Numeric | Último peso registrado durante el embarazo (kg). | EMBARAZO |
| ganancia_peso | Numeric | Diferencia entre el peso final y el inicial durante el embarazo (kg). | Derivada |
| imc_inicial | Numeric | IMC registrado al inicio del embarazo. | EMBARAZO |
| imc_final | Numeric | Último IMC registrado durante el embarazo. | EMBARAZO |
| consumo_tabaco | Factor | Consumo de tabaco durante el embarazo (No/Yes). | EMBARAZO |
| consumo_alcohol | Factor | Consumo de alcohol durante el embarazo (No/Yes). | EMBARAZO |
| embarazos_anteriores | Integer | Número de embarazos previos. | EMBARAZO |
| abortos_anteriores | Integer | Número de abortos previos. | EMBARAZO |
| nacimientos_anteriores | Integer | Número de partos previos. | EMBARAZO |
| tipo_parto | Factor | Tipo de parto registrado. | HIJO |
| nacionalidad | Character | Nacionalidad de la madre. | MADRE |
| talla | Numeric | Talla materna (cm). | MADRE |
| peso_nacimiento | Numeric | Peso del recién nacido al nacimiento (g). | HIJO |
| edad_gestacional_nacimiento | Integer | Edad gestacional al nacimiento (semanas). | HIJO |
| talla_nacimiento | Numeric | Talla del recién nacido al nacimiento (cm). | HIJO |
| perimetro_craneal | Numeric | Perímetro craneal al nacimiento (cm). | HIJO |
| lga_p97| Factor | Indicador binario de recién nacido grande para su edad gestacional (> percentil 97 unificado de la referencia) | Derivada |
| macrosomia | Factor | Indica si el recién nacido presentó macrosomía (≥4000 g). | Derivada |
| n_visitas_embarazo | Integer | Número total de visitas de seguimiento prenatal. | USO_SERVICIO |
| n_visitas_hospitalarias | Integer | Número de episodios hospitalarios durante el embarazo. | USO_SERVICIO |
| n_visitas_atencion_primaria | Integer | Número de visitas a Atención Primaria durante el embarazo. | USO_SERVICIO |
| tsi | Factor | Tramo de copago farmacéutico de la madre. | SITUACION_ADMIN_MADRE |
| zbs | Factor | Zona Básica de Salud de la madre. | SITUACION_ADMIN_MADRE |
| indice_privacion | Numeric | Índice de privación socioeconómica asociado a la ZBS. | SITUACION_ADMIN_MADRE |
| semanas_primera_visita | Numeric | Semanas de gestación transcurridas hasta la primera visita prenatal. | Derivada |
| primera_visita_precoz | Factor | Indica si la primera visita prenatal ocurrió antes o en la semana 12 de gestación. | Derivada |
| trimestre_primera_visita | Character | Trimestre de gestación en el que se realizó la primera visita prenatal. | Derivada |
| indice_kessner | Factor ordenado | Clasificación de la adecuación del seguimiento prenatal según el índice de Kessner. | Derivada |
| indice_apncu | Factor ordenado | Clasificación de la adecuación del seguimiento prenatal según el índice APNCU (Kotelchuck). | Derivada |
| diabetes_gestacional | Factor | Presencia de diabetes gestacional durante el embarazo (No/Yes). | DIAGNOSTICO |
| hipertension_gestacional | Factor | Presencia de hipertensión gestacional durante el embarazo (No/Yes). | DIAGNOSTICO |
| preeclampsia | Factor | Presencia de preeclampsia durante el embarazo (No/Yes). | DIAGNOSTICO |
| eclampsia | Factor | Presencia de eclampsia durante el embarazo (No/Yes). | DIAGNOSTICO |
| ganancia_excesiva_peso | Factor | Indica si la ganancia de peso durante el embarazo fue superior a la recomendada según el IMC inicial. | Derivada |
| madre_extranjera | Factor | Clasificación del origen materno (Spain/Foreign). | Derivada |
| maternal_origin | Factor | Origen materno utilizado en el análisis (Spain/Foreign). | Derivada |
| global_region | Factor | Clasificación del país de origen materno como Global North o Global South. | Derivada |
| peso_embarazo | Numeric | Peso analítico asignado (`1 / n_hijos`) para equilibrar el peso de los embarazos múltiples | Derivada |
| visitas_esperadas | Numeric | Número de visitas prenatales esperadas según las recomendaciones del ACOG y la edad gestacional | Derivada |
| porcentaje_visitas | Numeric | Porcentaje de visitas de seguimiento realizadas respecto al total de visitas esperadas | Derivada |
| tipo_parto_agrupado | Character | Versión simplificada del tipo de parto (vaginal o similar frente a cesárea) | Derivada |
| paridad | Factor| Categorización de la paridad materna en primípara o multípara | Derivada |
| lga_p90 | Factor| Indicador binario de recién nacido grande para su edad gestacional (> p90 de la referencia) | Derivada |
| macrosomia_absoluta | Character | Subanálisis con la categorización detallada del peso al nacer (>4500g, 4000-4500g, <4000g) | Derivada |  
