## Objetivo del modelo
El modelo entidad-relación se ha diseñado con el objetivo de integrar diferentes fuentes de información clínica y sociodemográfica relacionada con mujeres embarazadas y sus recién nacidos mediante un proceso ETL.  
  
El propósito del modelo es construir una estructura de datos consistente que facilite:
* La integración de los distintos archivos csv,  
* La trazabilidad de la información durante el proceso ETL,
* La reducción de redundancias,
* La generación posterior de un conjunto de datos analítico para el análisis descriptivo y modelos de regresión.  
  
Es por esto que el modelo se ha construido en torno al concepto de **embarazo** ya que constituye el evento clínico común sobre el que se relaciona la mayor parte de la información disponible.  
  
## Principios de diseño
Durante el diseño del modelo se siguieron varias decisiones generales.  
  
### Separación entre información permanente e información temporal  
Se hace una distinción clara entre:
* Información propia de la mujer, que es estable en el tiempo,
* Información específica de cada embarazo,
* Información correspondiente al recién nacido,
* Información administrativa,
* Información registrada durante el seguimiento clínico.  
  
Esta separación evita redundancias y permite que una misma mujer pueda presentar múltiples embarazos sin duplicar información.  
  
### Embarazo como entidad central del modelo  
La entidad **EMBARAZO** es el núcleo del modelo; aunque los datos procedan de múltiples fuentes independientes, la mayoría de variables clínicas hacen referencia al embarazo o dependen de él.  
  
Modelar el embarazo como una entidad independiente permite representar correctamente que:
* Una mujer puede tener varios embarazos,
* Cada embarazo posee sus propias características clínicas,
* Un embarazo puede dar lugar a uno o varios recién nacidos.  
  
## Descripción de las entidades  

### MADRE  
Representa la información demográfica permanente de cada mujer.
#### Atributos  
* id_madre (clave primaria)
* fecha_nacimiento
* pais_nacimiento
* nacionalidad  
  
Estos atributos se consideran estables a lo largo del tiempo y, por lo tanto, no dependen de embarazo. Por el contrario, no se incluyen variables como edad, IMC o consumo de tabaco/alcohol, puesto que pueden variar entre embarazos.  
  
### EMBARAZO
Es la entidad principal del modelo.  
#### Atributos   
* id_embarazo (clave primaria)
* id_madre (clave foránea de MADRE)
* fur (fecha última menstruación)
* fecha_parto (es la fecha de nacimiento del niño)
* tipo_parto
* embarazos_anteriores
* nacimientos_anteriores
* abortos_anteriores
* edad_materna
* peso
* talla
* imc
* consumo_tabaco
* consumo_alcohol  
  
Estas variables describen el estado de la mujer durante un embarazo concreto. Aunque algunas variables podrían calcularse (por ejemplo, el IMC), se almacenan porque existen en las fuentes anteriores y son de interés para análisis posteriores.  
  
### VISITA_EMBARAZO  
Representa las visitas de seguimiento registradas en la cartilla de embarazo, donde cada visita pertenece únicamente a un embarazo.  
#### Atributos  
* id_visita_embarazo (clave primaria)
* id_embarazo (clave foránea de EMBARAZO)
* visita_nm
* fecha_visita
* primera_visita
* edad_gestacional_visita  
  
No se relacionan directamente con la madre, ya que una misma mujer puede presentar múltiples embarazos y cada uno posee un seguimiento independiente.  
  
### HIJO  
Representa la información correspondiente al nacido.  
#### Atributos
* id_hijo (clave primaria)
* id_embarazo (clave foránea de EMBARAZO)
* peso_nacimiento
* talla_nacimiento
* perimetro_craneal
* edad_gestacional_nacimiento
* malformacion_cd
* muerte_neonatal
* fecha_nacimiento
* fecha_fallecimiento  
  
Estos atributos pertenecen exclusivamente al recién nacido y no al embarazo ni a la madre. Mantenerlos separados facilita posteriores análisis neonatales.    
  
### SITUACION_ADMIN_MADRE  
Recoge la información administrativa de la madre, procedente de BDU. La información administrativa cambia a lo largo del tiempo, por ello no se almacena directamente en MADRE.  
#### Atributos
* id_admin_madre (clave primaria)  
* id_madre (clave foránea de MADRE)
* año
* tsi
* zbs
* altabdu_dt
* bajabdu_dt
* motivo_baja
* indice_privacion
  
Una misma mujer puede presentar varios registros administrativos correspondientes a distintos años.  
  
### SITUCION_ADMIN_HIJO
Esta entidad almacena la información administrativa asociada al recién nacido procedente de BDU. Aunque podría pensarse que el recién nacido hereda automáticamente la situación administrativa de la madre, esto no siempre ocurre. En algunos casos, el recién nacido figura administrativamente vinculado al padre u otro tutor, por lo que su información administrativa puede diferir de la de la madre.
  
### USO_SERVICIO  
Esta entidad agrupa visitas clínicas no relacionadas específicamente con el seguimiento del embarazo. Por ello, al ser procesos clínicos distintos, se mantiene separada de VISITA_EMBARAZO.  
#### Atributos  
* id_uso_servicio (clave primaria)
* id_madre (clave foránea de MADRE)
* id_hijo (clave foránea de HIJO)
* visita_nm
* fecha_visita  
  
### DIAGNOSTICO  
Esta entidad almacena los diagnósticos clínicos registrados mediante códigos normalizados.  
#### Atributos  
* id_diagnostico (clave primaria)
* id_madre (clave foránea de MADRE)
* id_hijo (clave foránea de HIJO)
* diag_dt (fecha)  
* diag_cd (código)  
* diag_st (estado)
  
## Justificación de las relaciones  
El modelo se basa en relaciones uno a muchos.  
* **MADRE --> EMBARAZO :**  Una mujer puede tener varios embarazos a lo largo de su vida y cada embarazo pertenece únicamente a una mujer.  
* **EMBARAZO--> VISITA_EMBARAZO :** Durante un embarazo pueden registrarse múltiples visitas de seguimiento, donde cada visita pertenece únicamente a un embarazo.
* **EMBARAZO --> HIJO :** Un embarazo puede dar lugar a uno o a varios recién nacidos. Esto permite representar tanto embarazos únicos como múltiples (gemelares, trillizos, etc).  
* **MADRE --> SITUACION_ADMIN_MADRE :** Cada mujer puede presentar distintos registros administrativos correspondientes a diferentes años.  
* **HIJO --> SITUACION_ADMIN_HIJO :** Del mismo modo, cada recién nacido puede disponer de varios registros administrativos.  
* **MADRE --> USO_SERVICIO :**  Una mujer puede asistir a múltiples visitas independientemente del seguimiento de su embarazo; esas visitas pertenecerán únicamente a una mujer.
* **MADRE --> DIAGNOSTICO :** Una mujer puede tener distintos diagnósticos a lo largo del tiempo.  
* **HIJO --> DIAGNOSTICO :**  Un nacido puede tener distintos diagnósticos a lo largo del tiempo.  

## Decisiones de diseño  
Las principales decisiones del diseño fueron:
* Utilizar el embarazo como entidad central del modelo.
* Separar información permanente de la madre, de la información específica y/o dependiente del embarazo.
* Modelar las visitas obstétricas como entidad independiente del resto de visitas por otras causas.
* Mantener separados los datos maternos de los neonatales.
* Almacenar la información administrativa en entidades específicas para evitar múltiples columnas por año.  
  
## Visualización del diagrama E/R  

<img width="1000" height="500" alt="R_E_diagram drawio" src="https://github.com/user-attachments/assets/b53785a0-fafd-4e0b-bfd3-792c3e9b90e5" />
