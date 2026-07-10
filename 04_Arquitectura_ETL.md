## Objetivo  
Este apartado describe la arquitectura del proceso ETL desarrollado para integrar las distintas fuentes de información utilizadas en el estudio. Se documentan las fases de extracción, transformación y carga, así como el flujo de datos seguido hasta obtener el modelo relacional final.  
  
## Arquitectura general  
El proceso ETL sigue una arquitectura secuencial donde múltiples fuentes de información independientes se integran progresivamente hasta construir un único modelo de datos.  
  
<img width="700" height="225" alt="Arquitectura_basica drawio" src="https://github.com/user-attachments/assets/1f31a774-787a-428d-812b-3a27d996dad3" />
  
Cada entidad del modelo se construye de forma independiente, reutilizando fuentes necesarias y aplicando posteriormente las relaciones definidas del modelo E/R.  
  
## Fuentes de datos  
  
| Archivo | Fuente | Utilización |
| ------- | ------ | ----------- |
| madre_cartilla.csv | Cartilla embarazo | EMBARAZO, MADRE, VISITA_EMBARAZO |
| madre_demograficos.csv | BDU | MADRE, SITUACION_ADMIN_MADRE | 
| madre_dgp.csv | DGP | MADRE |
| madre_diag_omi.csv | OMI | DIAGNOSTICO, USO_SERVICIO |
| madre_diag_cmbd.csv | CMBD | DIAGNOSTICO, USO_SERVICIO |
| hijo_neosoft.csv | NEOSOFT | HIJO, EMBARAZO |
| hijo_demograficos.csv | BDU | HIJO, SITUACION_ADMIN_HIJO |
| hijo_diag_omi.csv | OMI | DIAGNOSTICO |  
  
## Fase 1: Extracción  
  
### Objetivo  
Lectura de todas las fuentes originales (CSV) preservando su contenido y estructura antes de comenzar las transformaciones.  
  
### Lectura de datos  
Todos los archivos se importan mediante `read_delim()` utilizando el delimitador original (`|`) y respetando la codificación de los datos.  
  
Cada script importa exclusivamente los archivos necesarios para construir la entidad correspondiente.  
  
## Fase 2: Transformación  
Esta fase constituye el núcleo del proceso ETL. En ella se limpian, estandarizan e integran todas las fuentes de información.  
  
### Limpieza de datos  
* Eliminación de registros duplicados (`distinct()`)  
* Estandarización de nombres (`clean_names()`)  
* Eliminación de registros que estén fuera de la población de estudio  
* Tratamiento de valores perdidos  
* Detección de valores extremos mediante una inspección de distribuciones  
* Sustitución de valores claramente erróneos por valores ausente  
* Propagación de la FUR dentro de un mismo embarazo
  
### Conversión de tipos  
Las variables se convierten al tipo de dato adecuado para facilitar su tratamiento. Las principales conversiones son:  
* Fechas  
* Variables numéricas  
* Variables categóricas  
* Variables lógicas  
  
### Estandarización
* Nombres de variables en snake_case  
* Fechas en formato ISO 8601 (YYYYMMDD)  
* Renombrado de variables  
* Unidades de medida consitentes  
* Nomenclatura homogénea de identificadores (*id_*)  
  
### Variables derivadas  
Durante el proceso ETL se generan variables que no existen explicitamente en las fuentes originales. Entre ellas destacan:  
* Identificadores artificiales  
* Peso inicial y final del embarazo  
* Ganancia de peso  
* IMC inicial y final  
* Número de visitas  
* Año administrativo asociado al embarazo  
  
### Controles de calidad  
Antes de generar cada entidad se realizaron distintas comprobaciones de calidad para verificar la consistencia de los datos. Entre ellas se incluyen:  
* Comprobación de claves primarias duplicadas
* Comprobación de claves foráneas
* Verificación del número de registros antes y después de cada transformación
* Comprobación de cardinalidades entre entidades
* Inspección de valores extremos mediante histogramas y diagramas de caja
* Comprobación manual de casos conflictivos cuando resulta necesario  
  
Estas validaciones permiten detectar errores de integración antes de la construcción del modelo final.  
  
## Fase 3: Carga  
### Construcción de entidades  
Cada entidad se genera mediante un script independiente:  
  
| Script | Entidad generada |
| ------ | ---------------- |
| 01_build_madre.R | MADRE |
| 02_build_embarazo.R | EMBARAZO |
| 03_build_hijo.R | HIJO |
| 04_build_situacion_admin_madre.R | SITUACION_ADMIN_MADRE |
| 05_build_situacion_admin_hijo.R | SITUACION_ADMIN_HIJO |
| 06_build_visita_embarazo.R | VISITA_EMBARAZO |
| 07_build_diagnostico.R | DIAGNOSTICO |
| 08_build_uso_servicio.R | USO_SERVICIO |  
  
### Relaciones  
Una vez construidas todas las entidades, las relaciones definidas en el modelo entidad-relacion se establecen mediante los identificadores primarios y claves foráneas correspondientes.  
