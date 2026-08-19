## Objetivo  
Este apartado describe la arquitectura del proceso ETL desarrollado para integrar las distintas fuentes de información utilizadas en el estudio. Se documentan las fases de extracción, transformación y carga, así como el flujo de ejecución para integrar las distintas fuentes de datos y construir las entidades que conforman el modelo entidad-relación.  
  
---  
  
## Arquitectura general  
Algunas entidades dependen de objetos auxiliares generados por scripts ejecutados previamente, especialmente de la tabla embarazos_aux, utilizada para reconstruir la relación entre la madre, el embarazo y los recién nacidos.  
  
<img width="950" height="931" alt="Diagrama_aequitectura_ETL drawio" src="https://github.com/user-attachments/assets/e503afa8-8b70-4f71-a587-8318a5796bd3" />  
  
Cada entidad se construye mediante un script específico. Algunas entidades dependen de objetos generados en etapas previas, especialmente de la tabla auxiliar embarazos_aux, utilizada para reconstruir la relación entre la madre, el embarazo y los recién nacidos.  
  
La ejecución completa del proceso ETL se realiza mediante un script principal (`Main.R`), que ejecuta secuencialmente cada uno de los scripts responsables de construir las distintas entidades del modelo. Esta organización facilita la reproducibilidad del proceso y garantiza que las dependencias entre entidades se resuelvan en el orden correcto.  
  
## Fuentes de datos  
Una misma fuente puede contribuir a varias entidades del modelo, ya que la información clínica, administrativa y demográfica se encuentra distribuida entre diferentes archivos.  
  
| Archivo | Fuente | Utilización |
| ------- | ------ | ----------- |
| madre_cartilla.csv | Cartilla embarazo | EMBARAZO, MADRE |
| madre_demograficos.csv | BDU | MADRE, SITUACION_ADMIN_MADRE | 
| madre_dgp.csv | DGP | MADRE, EMBARAZO |
| madre_diag_omi.csv | OMI | DIAGNOSTICO, USO_SERVICIO |
| madre_diag_cmbd.csv | CMBD | DIAGNOSTICO, USO_SERVICIO |
| hijo_neosoft.csv | NEOSOFT | Reconstrucción de embarazos, HIJO |
| hijo_demograficos.csv | BDU | HIJO, SITUACION_ADMIN_HIJO |
| hijo_diag_omi.csv | OMI | DIAGNOSTICO |  
  
---  
  
## Fase 1: Extracción  
  
### Objetivo  
Lectura de todas las fuentes originales (CSV) preservando su contenido y estructura antes de comenzar las transformaciones.  
  
### Lectura de datos  
Todos los archivos se importan mediante `read_delim()` utilizando el delimitador original (`|`) y respetando la codificación de los datos.  
  
Cada script importa exclusivamente los archivos necesarios para construir la entidad correspondiente.  
  
---  
  
## Fase 2: Transformación  
Esta fase constituye el núcleo del proceso ETL. En ella se limpian, estandarizan e integran todas las fuentes de información.  
  
### Limpieza de datos  
* Eliminación de registros duplicados (`distinct()`)  
* Estandarización de nombres de variables 
* Filtrado de registros mediante criterios de inclusión y exclusión definidos para la cohorte 
* Eliminación de registros que estén fuera de la población de estudio  
* Identificación y tratamiento de valores perdidos  
* Detección de valores extremos mediante una inspección de distribuciones  
* Sustitución de valores claramente erróneos por valores ausentes  
* Propagación de la FUR dentro de un mismo embarazo  
* Aplicación de reglas de plausibilidad sobre variables continuas
  
### Conversión de tipos  
Las variables se convierten al tipo de dato adecuado para facilitar su tratamiento. Las principales conversiones son:  
* Conversión de fechas a objetos `Date`  
* Conversión de variables numéricas almacenadas como texto  
* Conversión de variables categóricas a factores cuando corresponde  

  
### Estandarización
* Nombres de variables en snake_case  
* Fechas en formato ISO (`YYYYMMDD`)  
* Renombrado de variables  
* Unidades de medida consistentes  
* Nomenclatura homogénea de identificadores (*`id_*`*)  
  
### Variables derivadas  
Durante el proceso ETL se generan variables que no existen explicitamente en las fuentes originales. Entre ellas destacan:  
- Identificadores artificiales 
- Fecha del parto asociada al embarazo
- Peso inicial y final del embarazo
- Ganancia de peso
- IMC inicial y final
- Número de visitas durante el embarazo
- Año administrativo asociado al embarazo
- Fecha de nacimiento reconstruida cuando es necesario  
  
### Reconstrucción de embarazos y asociación embarazo-parto-hijo  
Las fuentes de información originales no contienen un identificador único que permita relacionar de forma directa cada embarazo con el parto correspondiente y con los recién nacidos asociados.

Por este motivo, fue necesario desarrollar un procedimiento de reconstrucción cronológica capaz de identificar cada episodio gestacional y vincularlo posteriormente con el parto y los hijos registrados en las diferentes bases de datos.

El resultado de este proceso es una tabla auxiliar denominada **`embarazos_aux`**, utilizada posteriormente durante la construcción de las entidades **EMBARAZO**, **HIJO**, **USO_SERVICIO** y **SITUACION_ADMIN_MADRE**. Esta tabla no forma parte del modelo entidad-relación final y únicamente se emplea durante el proceso ETL.  
  
El problema es que la información clínica se encuentra distribuida entre distintas fuentes:

| Fuente | Información disponible |
|---------|------------------------|
| **madre_cartilla.csv** | Visitas obstétricas y Fecha de Última Regla (FUR) |
| **hijo_neosoft.csv** | Información del parto y del recién nacido |
| **hijo_demograficos.csv** | Fecha aproximada de nacimiento del recién nacido |

Ninguna de estas fuentes contiene un identificador común que permita conocer explícitamente qué visitas corresponden a cada embarazo ni asociarlas automáticamente con el parto correspondiente. Por ello, fue necesario reconstruir esta relación a partir de la información temporal disponible.
 
#### Algoritmo de reconstrucción

La reconstrucción se realiza siguiendo las etapas que se describen a continuación.

1. **Limpieza de las fuentes**

En primer lugar, se realiza la limpieza de todas las fuentes implicadas:

- Conversión de nombres mediante `clean_names()`
- Eliminación de registros duplicados
- Conversión de fechas al tipo `Date`
- Filtrado de madres pertenecientes a la población de estudio

2. **Estimación de la fecha de inicio del embarazo**  
La edad gestacional registrada en la cartilla presenta múltiples formatos de escritura, por lo que inicialmente se normaliza y se convierte a un número de días.  
  
A continuación, para cada visita prenatal se estima una fecha de inicio del embarazo restando la edad gestacional registrada a la fecha de la visita. De esta forma, cada visita queda asociada a una estimación temporal del inicio del embarazo.  
  
3. **Agrupación de visitas prenatales**  
Las visitas prenatales de una misma madre se ordenan cronológicamente según la fecha estimada de inicio del embarazo.  
  
Dos visitas consecutivas se consideran pertenecientes a embarazos distintos cuando la diferencia entre sus fechas estimadas de inicio supera los 28 días. Cada grupo obtenido representa un embarazo reconstruido.  
  
4. **Construcción de la tabla auxiliar de embarazos**  
Una vez agrupadas las visitas, cada embarazo pasa a representarse mediante un único registro.   
  
Para cada embarazo se calcula:  
- fecha estimada de inicio del embarazo
- primera visita
- última visita
- número de visitas
- FUR registrada cuando está disponible  
  
Posteriormente se asigna un orden cronológico a los embarazos de cada madre.

5. **Reconstrucción de los partos**  
A partir de la información neonatal se genera una tabla auxiliar con un registro por fecha de parto.  
  
Cuando existen gestaciones múltiples (gemelos o trillizos), todos los recién nacidos, de la misma madre, nacidos en la misma fecha, se consideran pertenecientes a un único parto.

6. **Emparejamiento embarazo-parto**  
El emparejamiento se realiza de forma independiente para cada madre. Cada embarazo reconstruido se compara con los partos registrados para esa misma madre y solo se consideran compatibles aquellos partos cuya duración gestacional estimada se encuentre entre 160 y 310 días desde el inicio del embarazo.  
  
Cuando existen varios candidatos compatibles, se selecciona aquel cuya duración gestacional se aproxima más a 280 días, considerada la duración estándar de un embarazo a término.   
  
Una vez que un parto ha sido asociado a un embarazo, deja de estar disponible para asignaciones posteriores. Esta restricción evita que un mismo parto pueda vincularse accidentalmente a varios embarazos reconstruidos y garantiza la consistencia temporal del proceso.  
  
7. **Asociación embarazo-hijo**  
Una vez identificado el parto correspondiente, se reincorporan todos los recién nacidos nacidos en esa misma fecha. De este modo, un mismo embarazo puede quedar asociado a varios hijos, permitiendo representar correctamente gestaciones múltiples.

8. **Determinación de la FUR definitiva**  
Finalmente se determina la fecha de inicio del embarazo siguiendo el siguiente orden de prioridad:  
   1. Se utiliza la FUR registrada cuando resulta compatible con la fecha del parto. 
   2. En ausencia de una FUR válida, se utiliza la fecha estimada a partir de la edad gestacional registrada. 
   3. Si ninguna de las anteriores es compatible, la fecha de inicio se estima restando 280 días a la fecha del parto.  
  
Esta estrategia prioriza la información clínica disponible y garantiza una estimación coherente de la cronología del embarazo.

#### Tabla auxiliar generada

El procedimiento genera la tabla auxiliar **`embarazos_aux`**, que no forma parte del modelo entidad-relación final puesto que su única finalidad es facilitar la construcción del resto de entidades.

Las principales variables generadas son:

| Variable | Descripción |
|----------|-------------|
| `id_hijo` | Identificador artificial del recién nacido asociado |
| `id_madre` | Identificador de la madre |
| `orden_embarazo` | Orden cronológico del embarazo dentro de cada madre |
| `fecha_inicio_embarazo` | Fecha estimada de inicio del embarazo a partir de la edad gestacional |
| `primera_visita_fecha` | Fecha de la primera visita prenatal |
| `ultima_visita_fecha` | Fecha de la última visita prenatal |
| `n_visitas_embarazo` | Número de visitas prenatales |
| `fur` | Fecha de Última Regla definitiva utilizada en el resto del proceso ETL |
| `fecha_parto` | Fecha del parto asociada al embarazo |
| `tipo_parto` | Tipo de parto asociado |  
  
---  
  
## Fase 3: Carga  
En la fase de carga, las tablas generadas durante la transformación se exportan como entidades independientes del modelo relacional. Cada entidad se almacena como un archivo CSV y constituye la entrada para las etapas posteriores de análisis descriptivo, modelos de regresión y análisis de sensibilidad.  
  
### Construcción de entidades  
Cada entidad es generada mediante un script específico y posteriormente exportada como un archivo CSV independiente.  
  
| Script | Entidad generada |
| ------ | ---------------- |
| 01_build_madre.R | MADRE |
| 02_reconstruccion_embarazos.R | Tabla auxiliar embarazos_aux (Proceso intermedio) |
| 03_build_embarazo.R | EMBARAZO |
| 04_build_hijo.R | HIJO |
| 05_build_situacion_admin_madre.R | SITUACION_ADMIN_MADRE |
| 06_build_situacion_admin_hijo.R | SITUACION_ADMIN_HIJO |
| 07_build_diagnostico.R | DIAGNOSTICO |
| 08_build_uso_servicio.R | USO_SERVICIO |  
  
### Relaciones  
Una vez construidas todas las entidades, las relaciones definidas en el modelo entidad-relación se materializan mediante las claves primarias y foráneas generadas durante el proceso ETL.  
  
La consistencia de estas relaciones se verifica durante la fase de control de calidad, garantizando la integridad referencial entre las distintas entidades antes de la generación del dataset analítico.  
