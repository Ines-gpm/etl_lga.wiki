## Objetivo  
El estudio presenta dos objetivos principales; por un lado, evaluar si el mayor riesgo de macrosomía (el nacido pesa más de 4000g) observado en los nacidos de mujeres extranjeras comparado con nativas españolas se asocia con un peor seguimiento prenatal (considerando semanas de gestación de la primera visita y el número de consultas de seguimiento). Por otro lado, se analizará si la asociación entre un peor seguimiento durante el embarazo y el riesgo de macrosomía podría explicarse por factores médicos asociados como el incremento excesivo de peso durante el embarazo, diabetes e hipertensión gestacional.   
  

## Diseño  
  
### Participantes  
Es un estudio observacional retrospectivo, donde se incluyen todas las mujeres embarazadas entre el 1 de enero de 2028 y el 31 de diciembre de 2023, y el seguimiento se les realizó hasta el parto.  
  
### Fuentes de información  
En cuanto a la madre, tanto sus datos personales como el número de visitas y la información que se recogen en ella, se extraerán de la base de datos de la cartilla de embarazo. A su vez, los datos sociodemográficos se obtendrán de las bases de datos de usuarios (BDU) y los datos clínicos de la historia clínica electrónica.  
  
Por otro lado, los datos del nacido se recogen en la base de datos NEOSOFT y la historia clínica del mismo.  
  
Finalmente, se obtendrá como _raw data_ los siguientes archivos '.csv' de la madre y del nacido:
* madre_cartila: Contendrá todos los datos relativos a la madre y al embarazo, como fecha de visitas, embarazos/nacimientos/abortos anteriores y la fecha de última menstruación.
* madre_demográficos: Contendrá todos los datos sociodemográficos relativos a la madre, como país de nacimiento, nacionalidad, tramo de copago farmacéutico (TSI) y zona básica de salud (ZBS).
* madre_dgp: Contendrá todos los datos relativos a la madre respecto a sus hábitos, como consumo de tabaco, consumo de alcohol, talla, peso e IMC.
* madre_diag_cmbd:
* madre_diag_embarazo: 
* madre_diag_omi:
* madre_test_positivo:  

* hijo_demograficos: Contendrá todos los datos sociodemográficos relativos al nacido, como país de nacimiento, nacionalidad, tramo de copago farmacéutico (TSI) y zona básica de salud (ZBS). Automáticamente no se asignan los de la madre debido a que en ocasiones aparecen registrados en el sistema por el padre. 
* hijo_diag_omi: Contendrá todos los datos del diagnóstico relativos al nacido recogidos en los primeros tres meses desde el nacimiento.
* hijo_neosoft: Contendrá todos los datos relativos al nacido en relación con el tipo de parto, la edad gestacional, si sufre de malformaciones, el peso, talla, perímetro craneal y muerte neonatal.
 
  
## Herramientas  
* Draw.io herramienta empleada para el diagrama E/R (02_Modelo_Conceptual).
* R Studio herramienta empleada para el proceso de ETL, el análisis descriptivo y el modelo de regresión.
    

## Enlaces y referencias
  
