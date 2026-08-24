## Objetivo  
  
Este apartado contiene las principales decisiones metodológicas adoptadas durante el diseño del modelo de datos y el desarrollo del proceso ETL.  
  
El objetivo es justificar las soluciones implementadas cuando las fuentes originales presentaban limitaciones, inconsistencias o diferentes formas de representar la misma información.  
  
---  
  
## Diseño del modelo entidad-relación  
  
El modelo se diseñó tomando EMBARAZO como entidad central del estudio.  
  
Aunque las fuentes originales organizaban la información principalmente alrededor de la madre y el recién nacido, la mayoría de eventos clínicos relevantes (seguimiento obstétrico, uso de servicios, diagnósticos, ganancia de peso y resultados neonatales) pertenecen realmente a un embarazo concreto.  
  
Esta decisión permite representar correctamente situaciones como:  
* Mujeres con varios embarazos durante el periodo de estudio  
* Embarazos múltiples (gemelares, trillizos)  
* Información clínica específica de cada embarazo sin duplicar datos permanentes de la madre  
  
La información demográfica permanente se mantiene en la entidad MADRE, mientras que la información clínica dependiente del embarazo se almacena en EMBARAZO.  
  
---  
  
## Población de estudio

Aunque algunas de las fuentes originales contienen información correspondiente a un número mayor de pacientes, el estudio se restringe exclusivamente a aquellas madres con al menos un recién nacido registrado en NEOSOFT y que tienen una cartilla de embarazo con su seguimiento.

Por este motivo, durante el proceso ETL todas las fuentes fueron filtradas utilizando el identificador materno presente en `hijo_neosoft.csv` y en `madre_cartilla.csv`.

Este criterio garantiza que todas las entidades construidas pertenecen a la misma población de estudio y evita incorporar información de pacientes sin resultados neonatales disponibles.  
  
La siguiente figura resume el proceso de selección de la cohorte analizada:  
  
<img width="401" height="731" alt="Flujograma_sujetos drawio" src="https://github.com/user-attachments/assets/8c338a20-ca70-48fa-9dbb-98fa0f9ae003" />  
  
---  
  
## Integración de fuentes de información  
La información utilizada en este estudio procede de diferentes sistemas asistenciales, cada uno con un objetivo distinto.  
  
Durante el proceso ETL se integran registros de:
* Cartilla de embarazo  
* Base de Datos de Usuarios (BDU)  
* DGP  
* OMI  
* CMBD  
* NEOSOFT  
  
Cada fuente presenta distintos niveles de calidad y distintos grados de completitud.  
  
Siempre que varias fuentes proporcionaban información equivalente, se estableció un orden de prioridad basado en la calidad y especificidad del dato. Este criterio permitió priorizar sistemáticamente la fuente considerada más fiable para cada variable, evitando inconsistencias derivadas de registros discordantes.  
  
Por ejemplo, para la variable `talla_materna` se priorizó el valor registrado en DGP y únicamente cuando este no estaba disponible, se recuperó el valor procedente de la cartilla de embarazo. Sin embargo, para las variables `consumo_tabaco` y `consumo_alcohol` se priorizaron los valores registrados en la cartilla de embarazo y solo cuando no estuvieran presentes en la cartilla se emplearon los procedentes de DGP.   
  
---  
  
## Reconstrucción de los embarazos  
Debido a que las fuentes originales no disponen de un identificador de embarazo, fue necesario reconstruir cada episodio gestacional a partir de las visitas prenatales registradas en la cartilla de embarazo.

La reconstrucción se basa en la estimación de una fecha de inicio del embarazo utilizando la edad gestacional registrada en cada visita. Posteriormente, las visitas de una misma madre se agrupan cronológicamente cuando sus fechas estimadas de inicio son compatibles entre sí.

Este procedimiento permite identificar de forma independiente cada embarazo ocurrido durante el periodo de estudio, incluso cuando una misma mujer presenta múltiples gestaciones, y permite mantener correctamente todas las relaciones posteriores con las entidades HIJO y USO_SERVICIO.  
   
---  
  
## Asociación embarazo-parto-hijo  
Una vez reconstruidos los embarazos, fue necesario establecer su correspondencia con los partos registrados en NEOSOFT.  
  
Dado que las fuentes originales no disponen de un identificador común, la asociación se realizó mediante criterios cronológicos basados en la identidad de la madre y la compatibilidad temporal entre el embarazo reconstruido y la fecha del parto.  
  
Esta estrategia permite representar correctamente tanto embarazos únicos como gestaciones múltiples, preservando la integridad de las relaciones entre las entidades MADRE, EMBARAZO e HIJO.  
  
---  
  
## Estimación de la fecha de inicio del embarazo  
  
La Fecha de Última Regla (FUR) constituye una de las referencias clínicas más precisas para estimar el inicio del embarazo. Sin embargo, en las fuentes originales no siempre estaba registrada o presentaba inconsistencias respecto a la fecha del parto.  
  
Por este motivo, durante la determinación de la fecha definitiva de inicio del embarazo se estableció el siguiente orden de prioridad:  
1. Utilizar la FUR registrada cuando resulta cronológicamente compatible con la fecha del parto. 
2. En ausencia de una FUR válida, utilizar la fecha estimada a partir de la edad gestacional registrada. 
3. Si ninguna de las anteriores es compatible, estimar la fecha de inicio restando 280 días a la fecha del parto.  
  
Esta estrategia permitió priorizar la información clínica disponible, manteniendo la coherencia temporal de los embarazos reconstruidos.  
  
---  
  
## Información administrativa  
  
La información administrativa únicamente está disponible entre los años 2018 y 2023. Por este motivo, únicamente se conservaron los registros administrativos correspondientes a los años en los que cada mujer estuvo embarazada. Esta selección se realizó utilizando la FUR como referencia temporal o la fecha de la primera visita cuando la FUR esté ausente.  
  
Cuando el embarazo comenzó durante los últimos meses de 2017, se asoció el registro administrativo correspondiente a 2018, ya que no existe información administrativa disponible para 2017.  
  
Además, para evitar pérdidas de información, los valores administrativos anuales (TSI, ZBS e índice de privación) se propagan hacia años posteriores cuando un determinado año no presenta registro, conservando el último valor conocido para cada paciente.  
  
---  
  
## Tratamiento de datos duplicados  
  
Todos los archivos fueron sometidos a un proceso inicial de eliminación de registros duplicados mediante `distinct()`.  
La eliminación únicamente afecta a filas completamente idénticas y no modifica registros que contienen información diferente.  
  
---   
  
## Tratamiento de datos faltantes  
  
Los valores ausentes se conservaron como `NA` cuando representaban información desconocida o no registrada.  
  
Cuando una variable podía aparecer registrada en varias observaciones de un mismo embarazo, se aplicaron criterios específicos para recuperar el valor más representativo, como la selección del primer o del último valor no ausente.  
  
Entre las principales decisiones destacan:  
* Recuperación del primer peso registrado para obtener el peso inicial  
* Recuperación del último peso registrado para obtener el peso final  
* Selección de la FUR cuando es compatible con la cronología del embarazo 
* Estimación de la fecha de inicio del embarazo cuando la FUR no es válida o está ausente  
  
Para ello se implementaron funciones auxiliares que recuperan automáticamente el primer o el último valor no ausente de cada embarazo.  
  
En la entidad USO_SERVICIO se reemplazaron los `NA` por 0 puesto que esos valores indican que esa madre no asistió a visitas hospitalarias o de atención primaria (dependiendo de en qué columna se encuentre el `NA`). De igual forma ocurre en la entidad EMBARAZO con los antecedentes obstétricos: `embarazos_anteriores`, `nacimientos_anteriores` y `abortos_anteriores` ya que la ausencia de registro se trata de una ausencia del antecedente.  
  
---  
  
## Variables derivadas  
  
Durante el proceso ETL se generaron variables que no existían explícitamente en las fuentes originales.

Entre ellas destacan:  
* Identificadores artificiales  
* Fecha de inicio del embarazo  
* Orden de embarazo en una misma madre  
* Ganancia de peso  
* IMC inicial  
* IMC final  
* Número de visitas obstétricas  
* Número de visitas de Atención Primaria  
* Número de visitas hospitalarias

Estas variables permiten simplificar el análisis posterior, evitando cálculos repetitivos.
  
---  
  
## Homogeneización de formatos  
  
Todas las variables fueron estandarizadas antes de su integración.  
  
Las principales decisiones fueron:  
* Nombres de variables en snake_case
* Eliminación de espacios y caracteres especiales
* Unificación de identificadores (`id_*`)
* Conversión de fechas al estándar ISO 8601 (`AAAAMMDD`) para el almacenamiento final
* Utilización de los tipos de datos adecuados para cada variable  
  
La homogeneización facilita la integración entre fuentes y reduce errores durante el análisis.  
  
---  
  
## Construcción de la entidad DIAGNÓSTICO

Los diagnósticos procedentes de Atención Primaria (OMI), Hospital (CMBD) y NEOSOFT se integraron en una única entidad.
  
Para mantener la trazabilidad del origen de cada registro, se incorporaron variables que identifican:
* Tipo de paciente (madre/hijo)
* Origen del diagnóstico
* Fecha del diagnóstico

De esta forma, todos los diagnósticos pueden analizarse conjuntamente sin perder información sobre su procedencia.  
  
---  
  
## Construcción de la entidad USO_SERVICIO

La utilización de servicios sanitarios se resumió a nivel de embarazo y se contabilizó de forma independiente:  
* Visitas obstétricas registradas en la cartilla  
* Visitas de Atención Primaria  
* Visitas hospitalarias

Cuando varios diagnósticos correspondían al mismo paciente y la misma fecha se consideraron pertenecientes al mismo episodio asistencial.  
  
---  
  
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
  
---  
  
## Tratamiento de valores extremos  
Determinadas variables presentaban valores claramente incompatibles con la práctica clínica (por ejemplo, pesos maternos extremadamente bajos o elevados, o tallas inferiores a un metro).  
  
Para minimizar el impacto de posibles errores de registro, se establecieron diferentes criterios de depuración en función de la variable.  
  
En la entidad MADRE, las tallas inferiores a 100 cm y superiores a 210 cm se consideraron implausibles y se sustituyeron por valores ausentes (NA).  
  
En la entidad EMBARAZO, el tratamiento del peso materno se realizó mediante un procedimiento escalonado:  
1. En primer lugar, se aplicó un filtro de plausibilidad biológica, descartando pesos iniciales inferiores a 30 kg o superiores a 200 kg, y pesos finales inferiores a 35 kg o superiores a 220 kg. 
2. Posteriormente, sobre los valores restantes se identificaron posibles valores atípicos utilizando el criterio del rango intercuartílico (IQR), considerando como atípicos aquellos situados fuera del intervalo definido. 
3. Cuando un peso procedente de la cartilla de embarazo era identificado como atípico, se intentó recuperar un valor alternativo clínicamente plausible procedente de DGP. Para ello se seleccionó el registro temporalmente más próximo al inicio del embarazo (±30 días) para el peso inicial y el más próximo al parto (±20 días) para el peso final. Si no existía un registro alternativo válido, se conservó el valor original. 
4. Finalmente, se detectaron posibles errores de introducción de datos en los que el peso coincidía con la talla materna. Cuando únicamente uno de los pesos (inicial o final) presentaba esta inconsistencia, se sustituyó por el otro peso registrado. Si ambos pesos coincidían con la talla, ambos valores se consideraron no fiables y se sustituyeron por NA.  
  
Tras estas correcciones, la ganancia total de peso durante el embarazo se recalculó y únicamente se conservó cuando se encontraba dentro de un intervalo clínicamente plausible (-10 a 35 kg).  
  
---  
  
##  Recalculado del índice de masa corporal (IMC)  
El IMC inicial y el IMC final se recalcularon cuando el valor original estaba ausente o presentaba valores clínicamente implausibles.  
  
Para ello se utilizaron el peso correspondiente (inicial o final) y la talla materna, aplicando la expresión:
$$IMC = \frac{peso (kg)}{talla^2 (m)}$$ 
  
El cálculo únicamente se realizó cuando ambas variables estaban disponibles y la talla presentaba un valor válido.  
  
Tras el cálculo, los valores obtenidos fueron sometidos nuevamente a un control de plausibilidad. Los IMC inferiores a 12 kg/m² o superiores a 70 kg/m² se consideraron incompatibles con la práctica clínica y se sustituyeron por valores ausentes (NA).

Esta estrategia permitió recuperar información válida en aquellos casos en los que el IMC no estaba registrado o presentaba errores evidentes, manteniendo la coherencia con los pesos y la talla finalmente aceptados.
  
---  
  
### Definición y estandarización de criterios para Macrosomía y LGA (Large for Gestational Age)

Para la identificación de los recién nacidos grandes para la edad gestacional (LGA) y el análisis complementario de macrosomía, se adoptó un enfoque metodológico estandarizado basado en tablas de referencia específicas por edad gestacional (de la semana 24 a la 42). Dado el diseño del estudio y las limitaciones de las fuentes disponibles, se asumieron las siguientes decisiones de diseño metodológico:

* Ante la carencia de información sobre el sexo del recién nacido en los registros originales, se ha optado por emplear de forma unificada el percentil 97 de las tablas de referencia correspondientes a las niñas para toda la cohorte.
* Aunque este enfoque puede sobreestimar ligeramente la prevalencia de LGA en los recién nacidos varones, el uso de un umbral tan restrictivo (el percentil 97 femenino) asegura que los casos catalogados como LGA sean verdaderamente representativos de un crecimiento fetal excesivo.
* Las distintas modalidades de nacimiento se han reclasificado en dos grandes categorías analíticas (`tipo_parto_agrupado`): parto vaginal o similar (agrupando parto espontáneo, inducido y no determinado) frente a cesárea.
* Se distingue de forma estricta entre gestantes primíparas y multíparas.
* Se define como recién nacido LGA aquel cuyo peso al nacimiento supera el percentil 97 de la tabla de referencia cruzando las tres dimensiones clave: edad gestacional al nacimiento, tipo_parto_agrupado y paridad. 
   
**Fuente de referencia:** Terán, J. M., Varea, C., Bernis, C., Bogin, B., & González-González, A. (2017). Nuevas curvas de peso al nacer por paridad y tipo de parto para la población española / New birthweight charts according to parity and type of delivery for the Spanish population. Gaceta Sanitaria, 31(2), e5-e10. [LGA](https://www.gacetasanitaria.org/es-new-birthweight-charts-according-parity-articulo-S0213911116302527#fig0010)  
  
---  
  
## Supuestos realizados  
  
Durante el desarrollo del proyecto fue necesario asumir varios supuestos debido a limitaciones de las fuentes originales.  
  
Los principales fueron:  
* Las visitas pertenecientes a un mismo embarazo presentan fechas estimadas de inicio temporalmente compatibles  
* La fecha de inicio estimada obtenida a partir de la edad gestacional constituye una aproximación válida cuando no se dispone de una FUR compatible  
* El primer día del mes representa la fecha cuando únicamente se dispone de año y mes  
* La información demográfica de la madre permanece estable durante el periodo de estudio  
* La situación administrativa anual representa el estado administrativo del embarazo iniciado ese año
* Los registros duplicados completos corresponden a duplicaciones de extracción y no a información clínica diferente 
* Dos visitas prenatales separadas por más de 28 días en la fecha estimada de inicio corresponden a embarazos distintos   
  
---  
  
## Limitaciones  
  
El modelo presenta algunas limitaciones derivadas de la disponibilidad de la información original.  
  
Entre las principales destacan:  
* Ausencia de información administrativa previa a 2018  
* Existencia de embarazos sin FUR registrada  
* Pérdida de precisión temporal cuando únicamente se dispone del año y del mes  
* Posibles errores de codificación presentes en las bases de datos originales  
* Necesidad de generar identificadores artificiales para representar correctamente otras entidades  
* Dependencia de reglas de reconstrucción para asociar embarazos, partos y recién nacidos 
* La reconstrucción de los embarazos depende de la calidad y completitud de la información temporal disponible en las fuentes originales, especialmente de la edad gestacional registrada y de las fechas de parto   
