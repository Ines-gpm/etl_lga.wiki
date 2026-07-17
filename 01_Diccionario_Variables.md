## Objetivo    
El objetivo de este documento es describir las variables que componen cada una de las entidades del modelo de datos, especificando su significado, origen, tipo de dato y las decisiones metodológicas adoptadas durante el proceso ETL.  
  
Asimismo, se documentan las convenciones de nomenclatura utilizadas a lo largo del proyecto, la generación de identificadores artificiales y las variables generadas durante el proceso ETL.  
  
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
Todas las fechas se almacenan utilizando este formato básico de la norma ISO 8601 sin separadores: `AAAAMMDD`.  
Durante el proceso de ETL las fechas se manipulan como objetos `Date` de R cuando resulta necesario realizar operaciones temporales. Sin embargo, antes de generar las tablas finales, todas las fechas se transforman al formato `AAAAMMDD` para mantener un estándar consistente en todo el proyecto.  
  
Cuando únicamente se conoce el año y el mes, se asignará automáticamente el primer día del mes (`01`) con el único objetivo de mantener un formato de fecha homogéneo durante el proceso ETL.  
  
Las variables temporales utilizarán el sufijo `_dt` o el prefijo `fecha_`. 
  
### Variables categóricas  
  
### Missing values  
Los valores ausentes se representan mediante `NA`. Durante el proceso ETL no se imputan valores faltantes, salvo en aquellos casos documentados específicamente, como:  
  
* La propagación de FUR dentro de un mismo embarazo mediante `fill()`  
* La asignación del primer día del mes cuando únicamente se dispone del año y del mes  
* Priorizar la información entre varias fuentes cuando existe la misma variable  
* En _uso_servicio_ marcar como `0` en vez de `NA` el número de visitas de seguimiento, atención primaria u hospitalarias, puesto que este valor no indica que el valor sea desconocido, sino que no se han registrado visitas. 
  
## Tipos de datos  
Las variables utilizarán los siguientes tipos de datos:

| Tipo | Ejemplo |
|------|----------|
| Integer | edad_materna |
| Numeric | peso_nacimiento |
| Character | nacionalidad |
| Character (AAAAMMDD)| fecha_parto |
| Logical | muerte_neonatal |  
  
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
| id_embarazo | Character | Embarazo al que pertenece | ETL |
| fecha_nacimiento | Date | Fecha de nacimiento | hijo_demograficos |
| peso_nacimiento | Numeric | Peso al nacimiento (g) | hijo_neosoft |
| talla_nacimiento | Numeric | Talla al nacimiento (cm) | hijo_neosoft |
| perimetro_craneal | Numeric | Perímetro craneal al nacimiento | hijo_neosoft |
| edad_gestacional_nacimiento | Integer | Edad gestacional al nacimiento (semanas) | hijo_neosoft |
| tipo_parto | Character | Tipo de parto | hijo_neosoft |
| malformacion_cd | Character | Código de malformación | hijo_neosoft |
| muerte_neonatal | Logical | Indica si ocurrió muerte neonatal | hijo_neosoft |  
  
### SITUACION_ADMIN_MADRE  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_admin_madre | Integer | Identificador del registro administrativo | ETL |
| id_madre | Character | Identificador de la madre | madre_demograficos |
| aniO | Integer | Año del registro administrativo | Derivado del nombre de las columnas |
| tsi | Character | Tramo de copago farmacéutico | madre_demograficos |
| zbs | Character | Zona básica de salud | madre_demograficos |
| indice_privacion | Numeric | Índice de privación | madre_demograficos |
| altabdu_dt | Date | Fecha de alta en BDU | madre_demograficos |
| bajabdu_dt | Date | Fecha de baja en BDU | madre_demograficos |
| motivo_baja | Character | Motivo de baja en BDU | madre_demograficos |   
  
La información administrativa únicamente está disponible entre 2018 y 2023. Los embarazos cuya FUR corresponde a finales de 2017 se vinculan al registro administrativo de 2018. Los embarazos sin FUR registrada se asociarán a un registro administrativo mediante una aproximación de fecha de inicio del embarazo (fecha de parto menos 9 meses).  
  
### SITUACION_ADMIN_HIJO  
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_admin_hijo | Integer | Identificador del registro administrativo | ETL |
| id_hijo | Character | Identificador del recién nacido | hijo_demograficos |
| año | Integer | Año del registro administrativo | Derivado |
| tsi | Character | Tramo de copago farmacéutico | hijo_demograficos |
| zbs | Character | Zona básica de salud | hijo_demograficos |
| indice_privacion | Numeric | Índice de privación | hijo_demograficos |
| altabdu_dt | Character | Fecha de alta administrativa (AAAAMMDD) | hijo_demograficos |
| bajabdu_dt | Character | Fecha de baja administrativa (AAAAMMDD) | hijo_demograficos |
| motivo_baja | Character | Motivo de baja administrativa | hijo_demograficos |   
  
### DIAGNOSTICO  
  
PENDIENTE  
  
### USO SERVICIO   
  
| Variable | Tipo | Descripción | Origen |
|----------|------|-------------|--------|
| id_uso_servicio | Integer | Identificador del registro | ETL |
| id_embarazo | Integer | Embarazo asociado | ETL |
| n_visitas_atencion_primaria | Integer | Número de visitas a Atención Primaria | Derivada |
| n_visitas_hospitalarias | Integer | Número de episodios hospitalarios | Derivada |
| n_visitas_embarazo | Integer | Número de visitas de seguimiento | Derivada |  
