## Objetivo    
El objetivo de este documento es describir las variables que componen cada una de las entidades del modelo de datos, especificando su significado, origen, tipo de dato y las decisiones metodológicas adoptadas durante el proceso ETL.  
  
Asimismo, se documentan las convenciones de nomenclatura utilizadas a lo largo del proyecto, la generación de identificadores artificiales y aquellas variables y aquellas variables que no existen explicitamente en las fuentes originales.  
  
## Convenciones de nomenclatura  
 
### Variables  
Con el fin de mantener una nomenclatura homogénea en todas las entidades del modelo, todas las variables siguen las siguientes convencones:  
* Se emplea **snake_case** (palabras en minúscula y conectadas con guiones bajos)  
* No se emplean espacios  
* No se utilizan tildes  
* Los nombres son descriptivos  
  
Ejemplos:  
* `fecha_nacimiento`  
* `peso_inicial`  
* `edad_gestacional_nacimiento`  
  
### Identidicadores (id)  
Las entidades MADRE e HIJO utilizan los identificadores proporcionados en las bases de datos originales (`patient_id` renombrados a `id_madre` e `id_hijo`). Sin embargo, el resto de las entidades requieren la creación de identificadores artificiales para garantizar la integridad del modelo relacional y facilitar las operaciones.  
  
* **EMBARAZO --> id_embarazo:** Identificador artificial generado durante el proceso ETL. Su creación es necesaria porque las fuentes originales únicamente identifican a la madre, pero una misma mujer puede presentar más de un embarazo dentro del periodo de estudio. Este identificador permitirá asociar correctamente todas las entidades dependientes de un embarazo concreto (visitas, recién nacidos y uso de servicios).  
* **VISITA_EMBARAZO --> `id_visita_embarazo`:** Identificador secuencial generado para distinguir cada visita obstétrica registrada en la cartilla de embarazo.  
* **USO_SERVICIO --> `id_uso_servicio`:** Identificador artificial asignado a cada resumen de utilización de servicios sanitarios. Cada registro representa el número de visitas hospitalarias y de atención primaria correspondientes.  
* **SITUACION_ADMIN_MADRE --> `id_admin_madre`:** Identificador generado automáticamente para cada registro administrativo anual de una madre. Una misma mujer puede disponer de varios registros administrativos correspondientes a distintos años, por lo que resulta conveniente disponer de una clave primaria independiente.
* **SITUACION_ADMIN_HIJO --> `id_admin_hijo`:** Identificador equivalente al utilizado para la madre, aplicado a los registros administrativos del recién nacido.  
* **DIAGNOSTICO --> `id_diagnostico`:** Identificador artificial generado para cada diagnóstico clínico registrado. Cada fila representa un único diagnóstico correspondiente a un paciente (madre o recién nacido).  
  
### Fechas  
Todas las fechas se almacenan utilizando este formato: ```AAAA-MM-DD```.  
Siempre que sea posible, las fechas conservarán el nivel de precisión presente en las fuentes originales.  
  
Cuando únicamente se conzca el año y el mes, se asignará automáticamente el primer día del mes (`01`)con el único objetivo de mantener un formato de fecha homogéneo durante el proceso ETL.  
  
Las variables temporales utilizaran el sufijo `_dt` o el prefijo `fecha_`. 
  
### Variables categóricas  
  
### Missing values  
  
## Tipos de datos  
Las variables utilizarán los siguientes tipos de datos:

| Tipo | Ejemplo |
|------|----------|
| Integer | edad_materna |
| Numeric | peso_nacimiento |
| Character | nacionalidad |
| Date | fecha_parto |
| Logical | muerte_neonatal |  
  
## Variables derivadas  
Determinadas variables no existen explícitamente en las fuentes originales y se generan durante el proceso ETL.

| Variable | Origen | Descripción |
|-----------|---------|-------------|
| id_embarazo | ETL | Identificador único del embarazo |
| id_visita_embarazo | ETL | Identificador único de cada visita obstétrica |
| id_admin_madre | ETL | Identificador único del registro administrativo materno |
| id_admin_hijo | ETL | Identificador único del registro administrativo neonatal |
| id_diagnostico | ETL | Identificador único del diagnóstico |
| peso_inicial | madre_cartilla | Primer peso registrado durante el embarazo |
| peso_final | madre_cartilla | Último peso registrado durante el embarazo |
| ganancia_peso | Derivada | Diferencia entre peso final y peso inicial |
| imc_inicial | madre_cartilla | IMC correspondiente al inicio del embarazo |
| imc_final | madre_cartilla | Último IMC registrado durante el embarazo |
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
| talla | Numeric | Talla de la madre (cm) | madre_cartilla |  
  
### EMBARAZO  
  
PENDIENTE  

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
| anÑO | Integer | Año del registro administrativo | Derivado del nombre de las columnas |
| tsi | Character | Tramo de copago farmacéutico | madre_demograficos |
| zbs | Character | Zona básica de salud | madre_demograficos |
| indice_privacion | Numeric | Índice de privación | madre_demograficos |
| altabdu_dt | Date | Fecha de alta en BDU | madre_demograficos |
| bajabdu_dt | Date | Fecha de baja en BDU | madre_demograficos |
| motivo_baja | Character | Motivo de baja en BDU | madre_demograficos |  
  
### SITUACION_ADMIN_HIJO  
  
PENDIENTE  

### VISITA_EMBARAZO  
  
PENDIENTE  
  
### DIAGNOSTICO  
  
PENDIENTE  
  
### USO SERVICIO  
  
PENDIENTE  
