## Objetivo del modelo
El modelo entidad-relación se ha diseñado con el objetivo de integrar diferentes fuentes de información clínica, administrativa y sociodemográfica relacionada con mujeres embarazadas y sus recién nacidos mediante un proceso ETL.  
  
El propósito del modelo es construir una estructura de datos consistente que facilite:
* La integración de los distintos archivos csv  
* La trazabilidad de la información durante el proceso ETL
* La reducción de redundancias
* La generación posterior de un conjunto de datos analítico para el análisis descriptivo y modelos de regresión.  
  
Es por esto que el modelo se ha construido en torno al concepto de **embarazo** ya que constituye el evento clínico común sobre el que se relaciona la mayor parte de la información disponible.  
  
---  
  
## Alcance del modelo

El modelo entidad-relación representa únicamente las entidades del proceso ETL. Las variables específicamente creadas para el análisis estadístico (por ejemplo, `macrosomia`, `indice_kessner` o `indice_apncu`) no forman parte del modelo relacional, sino que se generan posteriormente durante la construcción del dataset analítico.  
  
---  
  
## Principios de diseño
Durante el diseño del modelo se siguieron varias decisiones generales.  
  
### Separación entre información permanente e información temporal  
Se hace una distinción clara entre:
* Información propia de la mujer, que es estable en el tiempo
* Información específica de cada embarazo
* Información correspondiente al recién nacido
* Información administrativa
* Información registrada durante el seguimiento clínico.  
  
Esta separación evita redundancias y permite que una misma mujer pueda presentar múltiples embarazos sin duplicar información.  
  
### Embarazo como entidad central del modelo  
La entidad **EMBARAZO** es el núcleo del modelo; aunque los datos procedan de múltiples fuentes independientes, la mayoría de variables clínicas hacen referencia al embarazo o dependen de él.  
  
Modelar el embarazo como una entidad independiente permite representar correctamente que:
* Una mujer puede tener varios embarazos
* Cada embarazo posee sus propias características clínicas
* Un embarazo puede dar lugar a uno o varios recién nacidos.  
  
---  
  
## Descripción de las entidades  

### MADRE  
Representa la información demográfica de la mujer que no depende de un embarazo concreto y que permanece estable durante el periodo de estudio.  
  
#### Atributos  
* `id_madre` (clave primaria)
* `anio_nacimiento`
* `pais_nacimiento`
* `nacionalidad`  
* `talla`  
  
Estos atributos se consideran estables a lo largo del tiempo y, por lo tanto, no dependen de embarazo. Por el contrario, no se incluyen variables como edad, IMC o consumo de tabaco/alcohol, puesto que pueden variar entre embarazos.  
  
### EMBARAZO
Es la entidad central del modelo, ya que representa el episodio clínico que relaciona la mayor parte de la información disponible. Tanto las características clínicas maternas como el seguimiento obstétrico, el uso de servicios sanitarios y la información del recién nacido se organizan alrededor de un embarazo concreto.
  
#### Atributos   
* `id_embarazo` (clave primaria)
* `id_madre` (clave foránea de MADRE)
* `fur` (fecha última menstruación)
* `fecha_parto` (aproximada a partir del mes y año de nacimiento disponibles en las fuentes)
* `tipo_parto`
* `embarazos_anteriores`
* `nacimientos_anteriores`
* `abortos_anteriores`
* `edad`
* `peso_inicial`  
* `peso_final`  
* `ganancia_peso`
* `imc_inicial`
* `imc_final`
* `consumo_tabaco`
* `consumo_alcohol`  
  
Estas variables describen el estado de la mujer durante un embarazo concreto. Aunque algunas variables podrían derivarse a partir de otras (como el IMC inicial y final a partir del peso y la talla), se almacenan porque están disponibles en las fuentes originales y facilitan el análisis posterior.  
  
### HIJO  
Cada registro representa un recién nacido. El modelo permite que un mismo embarazo pueda asociarse con varios hijos, permitiendo representar embarazos múltiples (gemelares, trillizos).  
#### Atributos
* `id_hijo` (clave primaria)
* `id_embarazo` (clave foránea de EMBARAZO)
* `peso_nacimiento`
* `talla_nacimiento`
* `perimetro_craneal`
* `edad_gestacional_nacimiento`
* `malformacion_cd`
* `muerte_neonatal`
* `fecha_nacimiento`  
  
Estos atributos pertenecen exclusivamente al recién nacido y no al embarazo ni a la madre. Mantener esta información en una entidad independiente evita duplicar datos del embarazo y facilita los análisis neonatales posteriores.  
  
### SITUACION_ADMIN_MADRE  
Recoge la información administrativa de la madre, procedente de BDU. La información administrativa cambia a lo largo del tiempo, por ello no se almacena directamente en MADRE.  
Para el análisis únicamente se conserva el registro correspondiente al año en el que se inicia cada embarazo (año de la FUR). En los embarazos iniciados en 2017 se utiliza el registro administrativo de 2018 debido a que la información administrativa únicamente está disponible entre 2018 y 2023.  
#### Atributos
* `id_admin_madre` (clave primaria)  
* `id_madre` (clave foránea de MADRE)
* `anio`
* `tsi`
* `zbs`
* `indice_privacion`
* `altabdu_dt`
* `bajabdu_dt`
* `motivo_baja`
  
Una misma mujer puede presentar varios registros administrativos correspondientes a distintos años.  
  
### SITUACION_ADMIN_HIJO
Esta entidad almacena la información administrativa asociada al recién nacido procedente de BDU. Aunque podría pensarse que el recién nacido hereda automáticamente la situación administrativa de la madre, esto no siempre ocurre. En algunos casos, el recién nacido figura administrativamente vinculado al padre u otro tutor, por lo que su información administrativa puede diferir de la de la madre.  
  
#### Atributos

* `id_admin_hijo` (clave primaria)
* `id_hijo` (clave foránea de HIJO)
* `tsi`
* `zbs`
* `altabdu_dt`
* `bajabdu_dt`
* `motivo_baja`
* `indice_privacion`  
  
### USO_SERVICIO  
Esta entidad almacena un resumen del uso de los servicios sanitarios durante un embarazo concreto, incluyendo visitas hospitalarias, de atención primaria y de seguimiento del embarazo.  
  
#### Atributos  
* `id_uso_servicio` (clave primaria)
* `id_embarazo` (clave foránea de EMBARAZO)
* `n_visitas_atencion_primaria`
* `n_visitas_hospitalarias`  
* `n_visitas_embarazo`  
  
### DIAGNOSTICO  
Esta entidad almacena todos los diagnósticos clínicos registrados tanto para la madre como para el recién nacido. Se ha optado por unificar ambos tipos de diagnósticos en una única entidad, evitando duplicar la estructura de datos.  
  
La identificación del paciente se realiza mediante el atributo id_paciente, mientras que el atributo tipo_paciente permite distinguir si el diagnóstico corresponde a una madre o a un recién nacido. El atributo origen indica la fuente clínica de procedencia del diagnóstico (OMI o CMBD).  

Posteriormente, durante la construcción del dataset analítico, estos diagnósticos se agregan para generar variables clínicas binarias como diabetes gestacional, hipertensión gestacional, preeclampsia o eclampsia.
  
#### Atributos  
* `id_diagnostico` (clave primaria)
* `id_paciente`  
* `tipo_paciente`
* `diag_dt`  
* `diag_cd`  
* `diag_st`  
* `origen`  
  
---  
  
## Justificación de las relaciones  
El modelo se ha diseñado utilizando relaciones principalmente de uno a muchos (1:N), ya que una misma entidad puede generar múltiples registros asociados a lo largo del tiempo.  
  
* **MADRE --> EMBARAZO (1:N):**  Una misma mujer puede presentar varios embarazos a lo largo de su vida, mientras que cada embarazo pertenece únicamente a una mujer.  
* **EMBARAZO --> HIJO (1:N):** Un embarazo puede dar lugar a uno o a varios recién nacidos. Esto permite representar tanto embarazos únicos como múltiples (gemelares, trillizos, etc).  
* **MADRE --> SITUACION_ADMIN_MADRE (1:N):** Cada mujer puede presentar distintos registros administrativos correspondientes a diferentes años.  
* **HIJO --> SITUACION_ADMIN_HIJO (1:1):** Cada recién nacido puede disponer de un único registro administrativo.  
* **EMBARAZO--> USO_SERVICIO (1:1):** Cada embarazo dispone de un único registro que resume la utilización de servicios sanitarios durante su seguimiento.  
* **MADRE/HIJO --> DIAGNOSTICO (1:N):** Una mujer y un recién nacido pueden presentar distintos diagnósticos a lo largo del tiempo.  
 
---  
  
## Decisiones de diseño  
Las principales decisiones del diseño fueron:
* Utilizar el embarazo como entidad central del modelo.
* Separar información permanente de la madre, de la información específica y/o dependiente del embarazo.
* Resumir el uso de los servicios sanitarios en una entidad independiente asociada al embarazo.
* Mantener separados los datos maternos de los neonatales.
* Almacenar la información administrativa en entidades específicas para evitar múltiples columnas por año.  
* Unificar los diagnósticos maternos y neonatales en una única entidad, diferenciándolos mediante el tipo de paciente y el origen del registro clínico  
* Mantener un modelo relacional independiente del dataset analítico  
* Generar las variables específicas para el análisis estadístico únicamente durante la fase de construcción del dataset analítico  
  
---  
  
## Visualización del diagrama E/R  
  
<img width="1050" height="725" alt="R_E_diagram drawio" src="https://github.com/user-attachments/assets/6b8d893c-bf04-4f7a-b2ff-e1810f8f4a9e" />  
  
**Leyenda**  
- **PK:** clave primaria
- **FK:** clave foránea
- Las relaciones 1:N indican que un registro puede asociarse con múltiples registros en la entidad relacionada.
- Las entidades representan el resultado del proceso ETL y constituyen la base para la generación del dataset analítico.
