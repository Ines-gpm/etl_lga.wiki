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
  
## Integración de fuentes de información  
La información procede de diferentes sitemas asistenciales, cada uno con un objetivo distinto.  
  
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
  
## Identificación de los embarazos  
Las fuentes originales identifican únicamente a la madre mediante `patient_id`.  
  
Sin embargo, una misma mujer puede presentar más de un embarazo durante el periodo de estudio (2018-2023), por lo que fue necesario construir un identificador específico para cada embarazo.  
  
El `id_embarazo` se genera agrupando todas las visitas que comparten el mismo identificador de la madre (`patient_id`) y la Fecha de Última Regla (FUR). Cada combinación única de ambos atributos constituye un embarazo independiente.  
  
Esta decisión permite mantener correctamente todas las relaciones posteriores con las entidades HIJO, VISITA_EMBARAZO y USO_SERVICIO.  
  
## Propagación de la Fecha de Última Regla (FUR)  
  
En numerosas historias clínicas, la FUR únicamente aparece registrada en la primera visita del embarazo. Para evitar que un mismo embarazo quedara dividido en varios registros independientes, la FUR se propagó al resto de visitas correspondientes a la misma madre utilizando el orden cronológico de las visitas.  
  
Esta imputación únicamente se realizó dentro de cada paciente y nunca entre distintas madres.  
  
## Asociación entre embarazo y parto  
  
La información correspondiente al parto se encontraba distribuida entre distintos archivos.  
  
La fecha de parto se obtuvo a partir de la fecha de nacimiento del recién nacido registrada en BDU.  
  
Dado que únicamente se disponía del año y del mes de nacimiento, se asignó convencionalmente el primer día del mes (`01`) para construir una fecha válida.  
  
Posteriormente, se creó una tabla auxiliar (`info_parto`) que contiene, para cada parto:  
* El identificador de la madre  
* La fecha del parto  
* El tipo del parto  
Esta tabla facilita la incorporación de la información obstétrica a la entidad EMBARAZO mediante operaciones de unión (`join`).  
  
Antes de realizar la integración, se efectuaron comprobaciones específicas para verificar que el número de embarazos y el número de partos eran coherentes para cada madre.  
  
## Información administrativa  
  
La información administrativa únicamente está disponible entre los años 2018 y 2023. Por este motivo, únicamente se conservaron los registros administrativos correspondientes a los años en los que cada mujer estuvo embarazada. Esta selección se realizó utilizando la FUR como referencia temporal.  
  
Cuando el embarazo comenzó durante los últimos meses de 2017, se asoció el registro administrativo correspondiente a 2018, ya que no existe información administrativa disponible para 2017.  
  
Además, existen 292 madres sin FUR registrada, por lo que para asignarles la situación administrativa correspondiente se emplea la fecha de nacimiento del recién nacido como referencia temporal.  
 
## Tratamiento de datos duplicados  
  
Todos los archivos fueron sometidos a un proceso inicial de eliminación de registros duplicados mediante `distinct()`.  
La eliminación únicamente afecta a filas completamente idénticas y no modifica registros que contienen información diferente.  
  
## Tratamiento de datos faltantes  
  
Los valores ausentes se conservaron como `NA`.  
  
Cuando una variable podía aparecer registrada en varias visitas del embarazo se utilizaron criterios específicos para recuperar el dato más representativo.  
  
Por ejemplo:  
* Peso inicial: primer valor disponible  
* Peso final: último valor disponible  
* IMC inicial: primer valor disponible  
* IMC final: último valor disponible  
  
Para ello se implementaron funciones auxiliares que recuperan automáticamente el primer o el último valor no ausente de cada embarazo.  
  
Solamente en la entidad USO_SERVICIO se remplazaron los `NA` por 0 puesto que esos valores indican que esa madre no asistió a visitas hospitalarios o de atención primaria (dependiendo de en que columna se encuentre el `NA`).  
  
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
* Unificación de identificadores
* Conversión de fechas al estándar ISO 8601 (AAAAMMDD) para el almacenamiento final
* Utilización de los tipos de datos adecuados para cada variable  
  
La homogeneización facilita la integración entre fuentes y reduce errores durante el análisis.

## Control de calidad de los datos  
  
Durante el proceso ETL se realizaron diversas comprobaciones para identificar posibles inconsistencias.  
  
Entre ellas:
* Detección de registros duplicados
* Comprobación de claves primarias
* Verificación de las relaciones entre entidades
* Comprobación del número de embarazos y partos por madre
* Revisión de distribuciones de variables continuas
* Identificación de valores extremos  
  
Estas verificaciones permitieron detectar posibles errores antes de construir el conjunto de datos final.  
  
## Tratamiento de valores extremos  
  
Determinadas variables presentaban valores claramente incompatibles con la práctica clínica (por ejemplo, pesos maternos de varios miles de kilogramos o tallas inferiores a un metro).  
  
Para minimizar el impacto de posibles errores de registro, se establecieron criterios de depuración.  
  
En la entidad MADRE, las tallas inferiores a 100 cm se consideran implausibles y se sustituyen por valores ausentes (NA).  
  
En la entidad EMBARAZO, los pesos iniciales y finales se evalúan mediante su distribución poblacional. Los valores situados fuera del intervalo definido por ±2 desviaciones estándar respecto a la media se consideran candidatos a valores atípicos. Cuando es posible, estos valores se recuperan a partir de la información registrada en DGP; en caso contrario, se sustituyen por valores ausentes (`NA`).  
  
## Resolución de conflictos entre fuentes  
  
En algunas variables existían múltiples registros procedentes de diferentes fuentes. En estos casos se definieron reglas explícitas para garantizar la reproducibilidad del proceso.  
  
Ejemplos:  
* Prioridad de la talla registrada en DGP frente a la cartilla de embarazo  
* Utilización del primer registro disponible para variables correspondientes al inicio del embarazo (`peso_inicial`, `imc_inicial`)  
* Utilización del último registro disponible para variables correspondientes al final del embarazo (`peso_final, `imc_final`)  
  
## Supuestos realizados  
  
Durante el desarrollo del proyecto fue necesario asumir varios supuestos debido a limitaciones de las fuentes originales.  
  
Los principales fueron:  
* La FUR identifica de forma única un embarazo dentro de una misma mujer  
* El primer día del mes representa la fecha cuando únicamente se dispone de año y mes  
* La información demográfica de la madre permanece estable durante el periodo de estudio  
* Los registros administrativos anuales representan la situación administrativa de ese año completo  
* Los registros duplicados completos corresponden a duplicaciones de extracción y no a información clínica diferente  
  
## Limitaciones  
  
El modelo presenta algunas limitaciones derivadas de la disponibilidad de la información original.  
  
Entre las principales destacan:  
* Ausencia de información administrativa previa a 2018  
* Existencia de embarazos sin FUR registrada  
* Pérdida de precisión temporal cuando únicamente se dispone del año y del mes  
* Posibles errores de codificación presentes en las bases de datos originales  
* Necesidad de generar identificadores artificiales para representar correctamente otras entidades  
