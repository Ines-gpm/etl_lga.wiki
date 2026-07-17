## Objetivo  
  
Este apartado contiene las principales decisiones metodológicas adoptadas durante el diseño del modelo de datos y el desarrollo del proceso ETL.  
  
El objetivo es justificar las soluciones implementadas cuando las fuentes originales presentaban limitaciones, inconsistencias o diferentes formas de representar la misma información.  
  
## Diseño del modelo entidad-relación  
  
El modelo se diseñó tomando EMBARAZO como entidad central del estudio.  
  
Aunque las fuentes originales organizaban la información principalmente alrededor de la madre y el recién nacido, la mayoría de eventos clínicos relevantes (seguimiento obstétrico, uso de servicios, diagnósticos, ganancia de peso y resultados neonatales) pertenecen realmente a un embarazo concreto.  
  
Esta decisión permite representar correctamente situaciones como:  
* Mujeres con varios embarazos durante el periodo de estudio  
* Embarazos múltiples (gemelares, trillizos)  
* Información clínica específica de cada embarazo sin duplicar datos permanentes de la madre  
  
La información demográfica permanente se mantiene en la entidad MADRE, mientras que la información clínica dependiente del embarazo se almacena en EMBARAZO.  
  
## Población de estudio

Aunque algunas de las fuentes originales contienen información correspondiente a un número mayor de pacientes, el estudio se restringe exclusivamente a aquellas madres con al menos un recién nacido registrado en NEOSOFT y que tienen una cartilla de embarazo con su seguimiento.

Por este motivo, durante el proceso ETL todas las fuentes fueron filtradas utilizando el identificador materno presente en `hijo_neosoft.csv` y en `madre_catilla.csv`.

Este criterio garantiza que todas las entidades construidas pertenecen a la misma población de estudio y evita incorporar información de pacientes sin resultados neonatales disponibles.  

## Integración de fuentes de información  
La información procede de diferentes sistemas asistenciales, cada uno con un objetivo distinto.  
  
Durante el proceso ETL se integran registros de:
* Cartilla de embarazo  
* Base de Datos de Usuarios (BDU)  
* DGP  
* OMI  
* CMBD  
* NEOSOFT  
  
Cada fuente presenta distintos niveles de calidad y distintos grados de completitud.  
  
Siempre que varias fuentes proporcionaban información equivalente, se estableció un orden de prioridad basado en la calidad y especificidad del dato.  
  
Por ejemplo, para la variable talla materna se priorizó el valor registrado en DGP y únicamente cuando este no estaba disponible, se recuperó el valor procedente de la cartilla de embarazo.  
  
## Reconstrucción de los embarazos  
Las fuentes originales identifican únicamente a la madre mediante `patient_id`.  
  
Sin embargo, una misma mujer puede presentar más de un embarazo durante el periodo de estudio (2018-2023), por lo que fue necesario construir un identificador específico para cada embarazo.  
  
La reconstrucción se realiza agrupando las visitas correspondientes a una misma mujer utilizando como referencia:
* La Fecha de Última Regla (FUR), cuando está disponible  
* La fecha de la primera visita obstétrica cuando la FUR está ausente  
Cada combinación única de ambos atributos constituye un embarazo independiente.  
  
Esta decisión permite mantener correctamente todas las relaciones posteriores con las entidades HIJO, VISITA_EMBARAZO y USO_SERVICIO.  
  
## Asociación embarazo-parto-hijo  
La asociación entre los embarazos reconstruidos y los partos registrados en NEOSOFT requirió un procedimiento específico.

Para ello se desarrolló un apartado específico en 04_Arquitectura_ETL.R encargado de:  
* Reconstruir cada embarazo  
* Identificar el parto correspondiente  
* Asociar cada recién nacido con su embarazo

La asignación se realizó utilizando:  
* Identificador de la madre  
* Fecha de referencia del embarazo  
* Fecha de nacimiento del recién nacido  
* Comprobaciones cronológicas entre embarazo y parto

Este procedimiento permitió resolver correctamente los embarazos múltiples y garantizar la integridad de las relaciones entre las entidades MADRE, EMBARAZO e HIJO.  
  
## Propagación de la Fecha de Última Regla (FUR)  
  
En numerosas historias clínicas, la FUR únicamente aparece registrada en la primera visita del embarazo. Para evitar que un mismo embarazo quedara dividido en varios registros independientes, la FUR se propagó al resto de visitas correspondientes a la misma madre utilizando el orden cronológico de las visitas.  
  
Esta imputación únicamente se realizó dentro de cada paciente y nunca entre distintas madres.  
  
## Información administrativa  
  
La información administrativa únicamente está disponible entre los años 2018 y 2023. Por este motivo, únicamente se conservaron los registros administrativos correspondientes a los años en los que cada mujer estuvo embarazada. Esta selección se realizó utilizando la FUR como referencia temporal o la fecha de la primera visita cuando la FUR esté ausente.  
  
Cuando el embarazo comenzó durante los últimos meses de 2017, se asoció el registro administrativo correspondiente a 2018, ya que no existe información administrativa disponible para 2017.  
  
Además, para evitar pérdidas de información, los valores administrativos anuales (TSI, ZBS e índice de privación) se propagan hacia años posteriores cuando un determinado año no presenta registro, conservando el último valor conocido para cada paciente.  
 
## Tratamiento de datos duplicados  
  
Todos los archivos fueron sometidos a un proceso inicial de eliminación de registros duplicados mediante `distinct()`.  
La eliminación únicamente afecta a filas completamente idénticas y no modifica registros que contienen información diferente.  
  
## Tratamiento de datos faltantes  
  
Los valores ausentes se conservaron como `NA`.  
  
Cuando una variable podía aparecer registrada en varias visitas del embarazo se utilizaron criterios específicos para recuperar el dato más representativo.  
  
Entre las principales decisiones destacan:  
* Recuperación del primer peso registrado para obtener el peso inicial  
* Recuperación del último peso registrado para obtener el peso final  
* Propagación de la FUR  
* Utilización de la primera visita cuando la FUR está ausente  
  
Para ello se implementaron funciones auxiliares que recuperan automáticamente el primer o el último valor no ausente de cada embarazo.  
  
Solamente en la entidad USO_SERVICIO se reemplazaron los `NA` por 0 puesto que esos valores indican que esa madre no asistió a visitas hospitalarias o de atención primaria (dependiendo de en qué columna se encuentre el `NA`).  
  
## Variables derivadas  
  
Durante el proceso ETL se generaron variables que no existían explícitamente en las fuentes originales.

Entre ellas destacan:  
* Identificadores artificiales  
* Peso inicial  
* Peso final  
* Ganancia de peso  
* IMC inicial  
* IMC final  
* Número de visitas obstétricas  
* Número de visitas de Atención Primaria  
* Número de visitas hospitalarias

Estas variables permiten simplificar el análisis posterior, evitando cálculos repetitivos.

## Homogeneización de formatos  
  
Todas las variables fueron estandarizadas antes de su integración.  
  
Las principales decisiones fueron:  
* Nombres de variables en snake_case
* Eliminación de espacios y caracteres especiales
* Unificación de identificadores (`id_*`)
* Conversión de fechas al estándar ISO 8601 (`AAAAMMDD`) para el almacenamiento final
* Utilización de los tipos de datos adecuados para cada variable  
  
La homogeneización facilita la integración entre fuentes y reduce errores durante el análisis.  
  
## Construcción de la entidad DIAGNÓSTICO

Los diagnósticos procedentes de Atención Primaria (OMI), Hospital (CMBD) y NEOSOFT se integraron en una única entidad.
  
Para mantener la trazabilidad del origen de cada registro, se incorporaron variables que identifican:
* Tipo de paciente (madre/hijo)
* Origen del diagnóstico
* Fecha del diagnóstico

De esta forma, todos los diagnósticos pueden analizarse conjuntamente sin perder información sobre su procedencia.  
  
## Construcción de la entidad USO_SERVICIO

La utilización de servicios sanitarios se resumió a nivel de embarazo y se contabilizaron de forma independiente:  
* Visitas obstétricas registradas en la cartilla  
* Visitas de Atención Primaria  
* Visitas hospitalarias

Cuando varios diagnósticos correspondían al mismo paciente y la misma fecha se consideraron pertenecientes al mismo episodio asistencial.  
  
## Control de calidad de los datos  
  
Tras finalizar el proceso ETL se desarrolló un proceso independiente de aseguramiento de la calidad (QA).

Las principales comprobaciones incluyen:  
* Detección de registros duplicados
* Comprobación de claves primarias
* Verificación de las relaciones entre entidades
* Comprobación del número de embarazos y partos por madre
* Revisión de distribuciones de variables continuas
* Identificación de valores extremos  
  
Estas verificaciones permitieron detectar posibles errores antes de construir el conjunto de datos final.  
  
## Tratamiento de valores extremos  
  
Determinadas variables presentaban valores claramente incompatibles con la práctica clínica (por ejemplo, pesos maternos miles de kilogramos o tallas inferiores a un metro).  
  
Para minimizar el impacto de posibles errores de registro, se establecieron criterios de depuración.  
  
En la entidad MADRE, las tallas inferiores a 100 cm y superiores a 210 cm se consideran implausibles y se sustituyen por valores ausentes (NA).  
  
En la entidad EMBARAZO, los pesos iniciales y finales se evalúan mediante su distribución poblacional. Para identificar posibles errores de registro se establecieron límites basados en los cuantiles extremos de la distribución de ambas fuestes (DGP y cartilla de embarazo).  
  
Cuando el valor procedente de la fuente prioritaria (DGP) se encontraba fuera de dichos límites, se intentó recuperar el peso utilizando el valor registrado en la cartilla de embarazo.  
  
La estrategia aplicada fue la siguiente:  
1. Si el peso registrado en DGP era plausible, se conservó dicho valor.  
2. Si el peso de DGP era implausible, pero el registrado en la cartilla era plausible, se sustituyó por este último.  
3. Si ambas fuentes presentaban valores implausibles, el peso se consideró no fiable y se sustituyó por `NA`.   
  
Esta estrategia se aplicó de forma independiente tanto para el peso inicial como para el peso final del embarazo y después se recalculó la ganancia de peso total.  
  
## Supuestos realizados  
  
Durante el desarrollo del proyecto fue necesario asumir varios supuestos debido a limitaciones de las fuentes originales.  
  
Los principales fueron:  
* La FUR identifica de forma única un embarazo dentro de una misma mujer  
* La primera visita puede utilizarse como aproximación cuando la FUR está ausente  
* El primer día del mes representa la fecha cuando únicamente se dispone de año y mes  
* La información demográfica de la madre permanece estable durante el periodo de estudio  
* La situación administrativa anual representa el estado administrativo del embarazo iniciado ese año
* Los registros duplicados completos corresponden a duplicaciones de extracción y no a información clínica diferente  
  
## Limitaciones  
  
El modelo presenta algunas limitaciones derivadas de la disponibilidad de la información original.  
  
Entre las principales destacan:  
* Ausencia de información administrativa previa a 2018  
* Existencia de embarazos sin FUR registrada  
* Pérdida de precisión temporal cuando únicamente se dispone del año y del mes  
* Posibles errores de codificación presentes en las bases de datos originales  
* Necesidad de generar identificadores artificiales para representar correctamente otras entidades  
* Dependencia de reglas de reconstrucción para asociar embarazos, partos y recién nacidos