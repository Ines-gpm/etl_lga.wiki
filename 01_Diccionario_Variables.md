## Objetivo    
El objetivo de este documento es describir las variables que componen cada una de las entidades del modelo de datos, especificando su significado, origen, tipo de dato y las decisiones metodológicas adoptadas durante el proceso ETL.  
  
Asimismo, se documentan las convenciones de nomenclatura utilizadas a lo largo del proyecto, la generación de identificadores artificiales y las variables generadas durante el proceso ETL.  
  
Se documentan tanto las variables que forman parte del modelo entidad-relación como las variables derivadas incorporadas al dataset analítico empleado en los análisis estadísticos.  
  
---  
  
## Convenciones de nomenclatura  
 
### Variables  
Con el fin de mantener una nomenclatura homogénea en todas las entidades del modelo, todas las variables siguen las siguientes convenciones:  
* Se emplea **snake_case** (palabras en minúscula y conectadas con guiones bajos)  
* No se emplean espacios ni carácteres especiales  
* No se utilizan tildes  
* Los nombres son descriptivos  
  
Ejemplos:  
* `fecha_nacimiento`  
* `peso_inicial`  
* `edad_gestacional_nacimiento`  
  
### Identificadores (id)  
Las entidades MADRE e HIJO utilizan los identificadores proporcionados en las bases de datos originales (`patient_id` renombrados a `id_madre` e `id_hijo`). Sin embargo, el resto de las entidades requieren la creación de identificadores artificiales para garantizar la integridad del modelo relacional y facilitar las operaciones.  
  
* **EMBARAZO --> id_embarazo:** Identificador artificial generado durante el proceso ETL. Su creación es necesaria porque las fuentes originales únicamente identifican a la madre, pero una misma mujer puede presentar más de un embarazo dentro del periodo de estudio. Este identificador permitirá asociar correctamente todas las entidades dependientes de un embarazo concreto (recién nacidos y uso de servicios).    
* **USO_SERVICIO --> `id_uso_servicio`:** Identificador artificial asignado a cada resumen de utilización de servicios sanitarios. Cada registro representa el número de visitas hospitalarias y de atención primaria correspondientes.  
* **SITUACION_ADMIN_MADRE --> `id_admin_madre`:** Identificador generado automáticamente para cada registro administrativo anual de una madre. Una misma mujer puede disponer de varios registros administrativos correspondientes a distintos años, por lo que resulta conveniente disponer de una clave primaria independiente.
* **SITUACION_ADMIN_HIJO --> `id_admin_hijo`:** Identificador equivalente al utilizado para la madre, aplicado a los registros administrativos del recién nacido.  
* **DIAGNOSTICO --> `id_diagnostico`:** Identificador artificial generado para cada diagnóstico clínico registrado. Cada fila representa un único diagnóstico correspondiente a un paciente (madre o recién nacido).  
  
### Fechas  
Todas las fechas se almacenan utilizando este formato ISO 8601 sin separadores: `AAAAMMDD`.  
Durante el proceso de ETL las fechas se manipulan como objetos `Date` de R cuando resulta necesario realizar operaciones temporales. Sin embargo, antes de generar las tablas finales, todas las fechas se transforman al formato `AAAAMMDD` para mantener un estándar consistente en todo el proyecto.  
  
Cuando únicamente se conoce el año y el mes, se asignará automáticamente el día 15 del mes con el único objetivo de mantener un formato de fecha homogéneo durante el proceso ETL.  
  
Las variables temporales utilizarán el sufijo `_dt` o el prefijo `fecha_`. 
  
### Variables categóricas  
Las variables categóricas se almacenan como factores (`factor`) durante el análisis cuando resulta conveniente.  
Siempre que es posible, se utilizan categorías explícitas, evitando códigos numéricos difíciles de interpretar.  
  
### Missing values  
Los valores ausentes se representan mediante `NA`. Durante el proceso ETL no se imputan valores faltantes, salvo en aquellos casos documentados específicamente, como:  
  
* La propagación de FUR dentro de un mismo embarazo mediante `fill()`  
* La asignación del primer día del mes cuando únicamente se dispone del año y del mes  
* Priorizar la información entre varias fuentes cuando existe la misma variable  
* En _uso_servicio_ marcar como `0` en vez de `NA` el número de visitas de seguimiento, atención primaria u hospitalarias, puesto que este valor no indica que el valor sea desconocido, sino que no se han registrado visitas.  
* Eliminación de registros con valores ausentes antes del Propensity Score Matching.
  
---  
  
## Tipos de datos  
Las variables utilizarán los siguientes tipos de datos:

| Tipo | Ejemplo |
|------|----------|
| Integer | edad_materna |
| Numeric | peso_nacimiento |
| Character | nacionalidad |
| Date | fecha_parto |
| Factor| consumo_tabaco |
| Logical | macrosomia |  
  
---  
  
## Variables derivadas  
Determinadas variables no existen explícitamente en las fuentes originales y se generan durante el proceso ETL.

| Variable | Origen | Descripción |
|-----------|---------|-------------|
| id_embarazo | ETL | Identificador único del embarazo |
| id_admin_madre | ETL | Identificador único del registro administrativo materno |
| id_admin_hijo | ETL | Identificador único del registro administrativo neonatal |
| id_diagnostico | ETL | Identificador único del diagnóstico |
| id_uso_servicio | ETL | Identificador único del registro de utilización de servicios |
| peso_inicial | madre_cartilla | Primer peso registrado durante el embarazo |
| peso_final | madre_cartilla | Último peso registrado durante el embarazo |
| ganancia_peso | Derivada | Diferencia entre peso final y peso inicial |
| imc_inicial | madre_cartilla | IMC correspondiente al inicio del embarazo |
| imc_final | madre_cartilla | Último IMC registrado durante el embarazo |
| fecha_parto| hijo_demograficos | Fecha aproximada del parto construida a partir del año y mes de nacimiento |
| n_visitas_embarazo | madre_cartilla | Número total de visitas obstétricas del embarazo |
| n_visitas_atencion_primaria | madre_diag_omi | Número de episodios registrados en Atención Primaria durante el embarazo |
| n_visitas_hospitalarias | madre_diag_cmbd | Número de episodios hospitalarios durante el embarazo |
| macrosomia | Derivada | Variable binaria que indica si el recién nacido presentó macrosomía (peso al nacimiento ≥ 4000 g) |
| lga_p97| Derivada | Recién nacido Grande para la Edad Gestacional según el percentil 97 (variable principal de resultado en los modelos) |
| madre_extranjera | Derivada | Variable binaria que clasifica el origen materno como española o extranjera a partir del país de nacimiento |
| indice_kessner | Derivada | Índice de adecuación del seguimiento prenatal calculado según los criterios de Kessner |
| indice_apncu | Derivada | Índice APNCU (Adequacy of Prenatal Care Utilization) que clasifica la adecuación del seguimiento prenatal |
| global_region | Derivada | Clasificación del origen materno en Global North / Global South |
| diabetes_gestacional | Diagnósticos | Variable binaria que indica la presencia de diabetes gestacional durante el embarazo |
| hipertension_gestacional | Diagnósticos | Variable binaria que indica la presencia de hipertensión gestacional durante el embarazo |
| preeclampsia | Diagnósticos | Variable binaria que indica la presencia de preeclampsia durante el embarazo |
| eclampsia | Diagnósticos | Variable binaria que indica la presencia de eclampsia durante el embarazo |  
  
---  
  
## Diccionario por entidad  
  
### MADRE  
 
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_madre | Character | Identificador único de la madre | madre_demograficos |
| año_nacimiento | Integer | Año de nacimiento | madre_demograficos |
| pais_nacimiento | Character | País de nacimiento | madre_demograficos |
| nacionalidad | Character | Nacionalidad | madre_demograficos |
| talla | Numeric | Talla de la madre (cm). Se prioriza el valor procedente de DGP y, si no existe, el registrado en la cartilla. Valores inferiores a 100 cm y superiores a 210 cm se consideran erróneos y se reemplazan por NA. | madre_dgp/madre_cartilla |  
  
### EMBARAZO  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_embarazo | Integer | Identificador único del embarazo | ETL |
| id_madre | Character | Madre a la que pertenece el embarazo | madre_cartilla |
| fur | Character | Fecha de última regla (AAAAMMDD) | madre_cartilla |
| fecha_parto | Character | Fecha aproximada del parto (AAAAMMDD) | hijo_demograficos |
| edad | Integer | Edad materna al inicio del embarazo | madre_cartilla |
| peso_inicial | Numeric | Primer peso registrado durante el embarazo | madre_cartilla |
| peso_final | Numeric | Último peso registrado durante el embarazo | madre_cartilla |
| ganancia_peso | Numeric | Diferencia entre peso final e inicial | Derivada |
| imc_inicial | Numeric | Primer IMC registrado | madre_cartilla |
| imc_final | Numeric | Último IMC registrado | madre_cartilla |
| consumo_tabaco | Character | Consumo de tabaco durante el embarazo | madre_cartilla |
| consumo_alcohol | Character | Consumo de alcohol durante el embarazo | madre_cartilla |
| embarazos_anteriores | Integer | Número de embarazos previos | madre_cartilla |
| abortos_anteriores | Integer | Número de abortos previos | madre_cartilla |
| nacimientos_anteriores | Integer | Número de partos previos | madre_cartilla |
| tipo_parto | Character | Tipo de parto | hijo_neosoft |

### HIJO  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_hijo | Character | Identificador único del recién nacido | hijo_neosoft |
| id_embarazo | Integer | Embarazo al que pertenece | ETL |
| fecha_nacimiento | Character| Fecha de nacimiento | hijo_demograficos |
| peso_nacimiento | Numeric | Peso al nacimiento (g) | hijo_neosoft |
| talla_nacimiento | Numeric | Talla al nacimiento (cm) | hijo_neosoft |
| perimetro_craneal | Numeric | Perímetro craneal al nacimiento | hijo_neosoft |
| edad_gestacional_nacimiento | Integer | Edad gestacional al nacimiento (semanas) | hijo_neosoft |
| malformacion_cd | Character | Código de malformación | hijo_neosoft |
| muerte_neonatal | Logical | Indica si ocurrió muerte neonatal | hijo_neosoft |  
  
### SITUACION_ADMIN_MADRE  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_admin_madre | Integer | Identificador del registro administrativo | ETL |
| id_madre | Character | Identificador de la madre | madre_demograficos |
| anio | Integer | Año del registro administrativo | Derivado del nombre de las columnas |
| tsi | Character | Tramo de copago farmacéutico | madre_demograficos |
| zbs | Character | Zona básica de salud | madre_demograficos |
| indice_privacion | Numeric | Índice de privación | madre_demograficos |
| altabdu_dt | Character| Fecha de alta en BDU | madre_demograficos |
| bajabdu_dt | Character| Fecha de baja en BDU | madre_demograficos |
| motivo_baja | Character | Motivo de baja en BDU | madre_demograficos |   
  
La información administrativa únicamente está disponible entre 2018 y 2023. Los embarazos cuya FUR corresponde a finales de 2017 se vinculan al registro administrativo de 2018. Los embarazos sin FUR registrada se asociarán a un registro administrativo mediante una aproximación de fecha de inicio del embarazo (fecha de parto menos 9 meses).  
  
### SITUACION_ADMIN_HIJO  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_admin_hijo | Integer | Identificador del registro administrativo | ETL |
| id_hijo | Character | Identificador del recién nacido | hijo_demograficos |
| tsi | Character | Tramo de copago farmacéutico | hijo_demograficos |
| zbs | Character | Zona básica de salud | hijo_demograficos |
| indice_privacion | Numeric | Índice de privación | hijo_demograficos |
| altabdu_dt | Character | Fecha de alta administrativa (AAAAMMDD) | hijo_demograficos |
| bajabdu_dt | Character | Fecha de baja administrativa (AAAAMMDD) | hijo_demograficos |
| motivo_baja | Character | Motivo de baja administrativa | hijo_demograficos |   
  
### DIAGNOSTICO  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_diagnostico | Integer | Identificador del diagnóstico | ETL |
| id_paciente | Character | El id de la madre o del recién nacido | ETL |
| tipo_paciente | Character | Madre o Hijo | ETL |
| origen | Character | OMI, CMBD | ETL |
| diag_cd | Character | Código diagnóstico | madre/hijo_diag_omi y madre_diag_cmbd |
| diag_st | Character | Descripción | madre/hijo_diag_omi y madre_diag_cmbd |
| diag_dt | Date | Fecha del diagnóstico | madre/hijo_diag_omi y madre_diag_cmbd |  
  
### USO SERVICIO   
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_uso_servicio | Integer | Identificador del registro | ETL |
| id_embarazo | Integer | Embarazo asociado | ETL |
| n_visitas_atencion_primaria | Integer | Número de visitas a Atención Primaria | Derivada |
| n_visitas_hospitalarias | Integer | Número de episodios hospitalarios | Derivada |
| n_visitas_embarazo | Integer | Número de visitas de seguimiento | Derivada |  
  
---  
  
## Dataset analítico

Tras completar el proceso ETL y las reglas de transformación, se genera un único dataset analítico (`dataset_analitico.csv`) que constituye la base para todos los análisis.

Este dataset integra información procedente de las distintas entidades y contiene tanto variables originales como variables derivadas utilizadas en:  
- Análisis descriptivo
- Modelos de regresión logística
- Análisis de sensibilidad mediante Propensity Score Matching  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_embarazo | Integer | Identificador único del embarazo | ETL |
| id_madre | Character | Identificador único de la madre | MADRE |
| id_hijo | Character | Identificador único del recién nacido | HIJO |
| fur | Date | Fecha de última regla | EMBARAZO |
| fecha_parto | Date | Fecha del parto | EMBARAZO |
| primera_visita_fecha | Date | Fecha de la primera visita prenatal registrada | EMBARAZO |
| edad | Integer | Edad materna al inicio del embarazo | EMBARAZO |
| peso_inicial | Numeric | Primer peso registrado durante el embarazo (kg) | EMBARAZO |
| peso_final | Numeric | Último peso registrado durante el embarazo (kg) | EMBARAZO |
| ganancia_peso | Numeric | Diferencia entre el peso final y el inicial durante el embarazo (kg) | Derivada |
| imc_inicial | Numeric | IMC registrado al inicio del embarazo | EMBARAZO |
| imc_final | Numeric | Último IMC registrado durante el embarazo | EMBARAZO |
| consumo_tabaco | Factor | Consumo de tabaco durante el embarazo (No/Yes) | EMBARAZO |
| consumo_alcohol | Factor | Consumo de alcohol durante el embarazo (No/Yes) | EMBARAZO |
| embarazos_anteriores | Integer | Número de embarazos previos | EMBARAZO |
| abortos_anteriores | Integer | Número de abortos previos | EMBARAZO |
| nacimientos_anteriores | Integer | Número de partos previos | EMBARAZO |
| tipo_parto | Factor | Tipo de parto registrado | HIJO |
| nacionalidad | Character | Nacionalidad de la madre | MADRE |
| talla | Numeric | Talla materna (cm) | MADRE |
| peso_nacimiento | Numeric | Peso del recién nacido al nacimiento (g) | HIJO |
| edad_gestacional_nacimiento | Integer | Edad gestacional al nacimiento (semanas) | HIJO |
| talla_nacimiento | Numeric | Talla del recién nacido al nacimiento (cm) | HIJO |
| perimetro_craneal | Numeric | Perímetro craneal al nacimiento (cm) | HIJO |
| macrosomia | Factor | Indica si el recién nacido presentó macrosomía (≥4000 g) | Derivada |
| lga_p97 | Factor | Recién nacido LGA (percentil 97), variable dependiente principal de los modelos | Derivada |
| n_visitas_embarazo | Integer | Número total de visitas de seguimiento prenatal | USO_SERVICIO |
| n_visitas_hospitalarias | Integer | Número de episodios hospitalarios durante el embarazo | USO_SERVICIO |
| n_visitas_atencion_primaria | Integer | Número de visitas a Atención Primaria durante el embarazo | USO_SERVICIO |
| tsi | Factor | Tramo de copago farmacéutico de la madre | SITUACION_ADMIN_MADRE |
| zbs | Factor | Zona Básica de Salud de la madre | SITUACION_ADMIN_MADRE |
| indice_privacion | Numeric | Índice de privación socioeconómica asociado a la ZBS | SITUACION_ADMIN_MADRE |
| semanas_primera_visita | Numeric | Semanas de gestación transcurridas hasta la primera visita prenatal | Derivada |
| primera_visita_precoz | Factor | Indica si la primera visita prenatal ocurrió antes o en la semana 12 de gestación | Derivada |
| trimestre_primera_visita | Character | Trimestre de gestación en el que se realizó la primera visita prenatal | Derivada |
| indice_kessner | Factor ordenado | Clasificación de la adecuación del seguimiento prenatal según el índice de Kessner | Derivada |
| indice_apncu | Factor ordenado | Clasificación de la adecuación del seguimiento prenatal según el índice APNCU (Kotelchuck) | Derivada |
| diabetes_gestacional | Factor | Presencia de diabetes gestacional durante el embarazo (No/Yes) | DIAGNOSTICO |
| hipertension_gestacional | Factor | Presencia de hipertensión gestacional durante el embarazo (No/Yes) | DIAGNOSTICO |
| preeclampsia | Factor | Presencia de preeclampsia durante el embarazo (No/Yes) | DIAGNOSTICO |
| eclampsia | Factor | Presencia de eclampsia durante el embarazo (No/Yes) | DIAGNOSTICO |
| ganancia_excesiva_peso | Factor | Indica si la ganancia de peso durante el embarazo fue superior a la recomendada según el IMC inicial | Derivada |
| madre_extranjera | Factor | Clasificación del origen materno (Spain/Foreign) | Derivada |
| maternal_origin | Factor | Origen materno utilizado en el análisis (Spain/Foreign) | Derivada |
| global_region | Factor | Clasificación del país de origen materno como Global North o Global South | Derivada |