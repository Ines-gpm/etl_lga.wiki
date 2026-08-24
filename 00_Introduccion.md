## Objetivo técnico  
Este proyecto tiene como objetivo diseñar e implementar un proceso ETL (Extract, Transform, Load) que permita integrar distintas fuentes de información clínica y administrativa relacionadas con mujeres embarazadas y sus recién nacidos.  
  
El resultado del proceso será una base de datos que sirva como soporte para la realización de un análisis descriptivo y modelos de regresión logística.  
   
---  
  
## Objetivo científico  
El estudio presenta dos objetivos principales; por un lado, evaluar si el mayor riesgo de recién nacidos grandes para su edad gestacional (**LGA**, definido por el percentil 97) observado en los hijos de mujeres extranjeras en comparación con los de mujeres españolas se asocia con un peor seguimiento prenatal (considerando índices como Kessner y APNCU, semanas de gestación en la primera visita y el número de consultas).  
  
Por otro lado, se analizará si la asociación entre un peor seguimiento durante el embarazo y el riesgo de LGA podría explicarse por factores médicos asociados como el incremento excesivo de peso durante el embarazo, diabetes e hipertensión gestacional.   
  
---  
  
## Diseño del estudio  
Es un estudio observacional retrospectivo, donde se incluyen todas las mujeres embarazadas entre el 1 de enero de 2018 y el 31 de diciembre de 2023, y el seguimiento se les realizó hasta el parto.  
  
La cohorte de estudio incluye exclusivamente embarazos que finalizaron con un nacimiento registrado en NEOSOFT y con un seguimiento registrado en la cartilla de embarazo, ya que este sistema constituye la población de referencia del estudio.  
  
---  
  
## Flujo general del proyecto  
  
<img width="550" height="300" alt="Flujo_proyecto drawio" src="https://github.com/user-attachments/assets/2c36a4cb-7b2b-4af2-9eb5-bb6112dea7eb" />  
  
---  
  
## Fuentes de información  
La información empleada procede de diferentes sistemas de información, cada uno centrado en un ámbito concreto.  
  
### Información materna  
**Cartilla de embarazo:** Contiene la información clínica registrada durante el seguimiento del embarazo donde cada registro corresponde a una visita realizada durante el seguimiento del embarazo.  
Variables principales:  
* Fecha de las visitas
* Fecha de última regla (FUR)
* Número de embarazos, partos y abortos previos
* Peso
* Talla
* IMC
* Consumo de tabaco
* Consumo de alcohol

Archivo: _**madre_cartilla.csv**_  
  
**Base de Datos de Usuarios (BDU):** Contiene información demográfica y administrativa longitudinal de la madre.  
Variables principales:  
* País de nacimiento
* Nacionalidad
* TSI
* Zona Básica de Salud (ZBS)
* Índice de privación
* Fechas de alta y baja administrativa

Archivo: _**madre_demograficos.csv**_  
  
**DGP:** Contiene resultados de pruebas y registros estructurados realizados durante la atención sanitaria.  
Variables principales:  
* Peso
* Talla
* IMC
* Consumo de tabaco
* Consumo de alcohol

Archivo: _**madre_dgp.csv**_  
  
**Historia clínica:** Contiene los diagnósticos procedentes de distintas fuentes clínicas:  
* OMI: Diagnósticos registrados relacionados con diabetes mellitus, hipertensión, diabetes gestacional, hipertensión gestacional, preeclampsia y eclampsia. Archivo: _**madre_diag_omi.csv**_  
* CMBD: Diagnósticos codificados relacionados con el embarazo y otras patologías. Archivo: _**madre_diag_cmbd.csv**_  
*  Confirmación de embarazo: Registra eventos relacionados con la confirmación del embarazo. Archivo: _**madre_diag_embarazo.csv**_  
* Test de embarazo: Resultados positivos de pruebas de embarazo. Archivo: _**madre_test_positivo.csv**_  
  
### Información del recién nacido  
**NEOSOFT:** Contiene la información neonatal obtenida después del parto donde cada registro corresponde a un recién nacido.  
Variables principales:  
* Edad gestacional
* Peso al nacimiento
* Talla
* Perímetro craneal
* Tipo de parto
* Malformaciones
* Muerte neonatal  
  
Archivo: _**hijo_neosoft.csv**_  
  
**Base de Datos de Usuarios (BDU):** Contiene información demográfica y administrativa del recién nacido.  
Variables principales:  
* País de nacimiento
* Nacionalidad
* TSI
* ZBS
* Índice de privación  
  
Archivo: _**hijo_demograficos.csv**_  
  
**Historia clínica:** Incluye los diagnósticos registrados durante los primeros meses de vida del recién nacido. Archivo: _**hijo_diag_omi.csv**_  
  
---  
  
## Herramientas    
| Herramienta | Función dentro del proyecto        |
| ----------- | ---------------------------------- |
| Draw.io     | Diseño del modelo Entidad-Relación |
| R           | Desarrollo del proceso ETL         |
| RStudio     | Entorno de desarrollo              |
| Git         | Control de versiones               |
| GitHub      | Repositorio del proyecto           |
| GitHub Wiki | Documentación técnica              |
    
