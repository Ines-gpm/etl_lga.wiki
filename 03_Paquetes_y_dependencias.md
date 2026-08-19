## Objetivo  
  
En este apartado se describen las principales librerías utilizadas durante el desarrollo del proyecto, agrupadas según la fase del flujo de trabajo en la que estén implicadas.  
  
La separación por funcionalidades facilita el mantenimiento del código y permite identificar rápidamente las dependencias necesarias en cada etapa del proyecto.  
 
## Entorno de desarrollo  
* **Lenguaje:** R (Versión 4.5)  
* **IDE:** RStudio Desktop  
* **Control de versiones:** GitHub, Git y Fork (como interfaz gráfica)  
  
---  
  
## Gestión de dependencias  
  
Todas las dependencias se cargan desde el script `00_config.R`, que se ejecuta al inicio del flujo de trabajo. De esta manera, se evita repetir llamadas a `library()` en el resto de scripts.  
  
Para cada paquete se comprueba si está instalado y, en caso contrario, se instala automáticamente y posteriormente se carga en la sesión de trabajo.  
  
---  
  
## Paquetes empleados  
Las librerías se presentan agrupadas según su uso principal dentro del flujo de trabajo. Sin embargo, algunas dependencias se reutilizan en diferentes etapas del proyecto.  
  
Por ejemplo, **tidyverse** constituye la base de la manipulación de datos a lo largo de todo el proceso ETL y del análisis, mientras que **gtsummary** se emplea tanto para la elaboración de tablas descriptivas como para la presentación de los resultados de los modelos estadísticos.  
  
### 1. Construcción de entidades (ETL)  
  
Estas librerías se emplean para la lectura de datos, limpieza, transformación y generación de las entidades definidas en el modelo E/R.  
  
| Paquete | Función principal |
|----------|-------------------|
| **tidyverse** | Manipulación de datos (`dplyr`), importación/exportación (`readr`), transformación (`tidyr`) y utilidades del flujo ETL |
| **janitor** | Limpieza y estandarización de nombres de variables | 
| **here** | Establecer de forma robusta las rutas relativas del proyecto |  
  
**Funcionalidades principales:**

- Lectura de archivos CSV
- Limpieza de nombres de variables
- Conversión de tipos de datos
- Manipulación de fechas (mediante **lubridate**, incluido en tidyverse)
- Filtrado y transformación de registros
- Eliminación de duplicados
- Construcción de identificadores
- Uniones entre tablas (`joins`)
- Exportación de las entidades transformadas  
  
### 2. Análisis de calidad (QA)  
  
Estas librerías se emplearán para verificar la calidad de las tablas transformadas antes de realizar cualquier análisis.  
  
| Paquete | Función principal |
|----------|-------------------|
| **skimr** | Resúmenes automáticos de variables y estadísticos descriptivos |
| **naniar** | Exploración y resumen de valores perdidos |
| **rmarkdown** | Generación automática de informes HTML de control de calidad |
 
  
**Funcionalidades principales:**  
* Comprobación de dimensiones y estructura de las tablas  
* Verificación de tipos de variables  
* Identificación de valores perdidos (NA)  
* Detección de registros duplicados  
* Comprobación de unicidad de claves primarias  
* Comprobación de integridad referencial entre entidades  
* Validación de rangos biológicamente plausibles  
* Representación gráfica de distribuciones y detección visual de anomalías
  
### 3. Análisis descriptivo  
Estas librerías se emplean para obtener una descripción inicial de la cohorte y resumir las principales variables del estudio.  
  
| Paquete | Función principal |
|----------|-------------------|
| **gtsummary** | Elaboración de tablas descriptivas y tablas resumen |
| **gt** | Formato y presentación de tablas |
| **broom** | Conversión de resultados estadísticos a formato tidy |
| **scales** | Formato de porcentajes, escalas y etiquetas |  
  
**Funcionalidades principales:**  
* Descripción de la cohorte de estudio
* Distribución de variables continuas
* Distribución de variables categóricas
* Comparación entre grupos
* Exportación de tablas  
  
### 4. Análisis de sensibilidad   
Estas librerías permiten realizar análisis de sensibilidad mediante técnicas de emparejamiento por propensity score.  
  
| Paquete | Función principal |
|----------|-------------------|
| **MatchIt** | Emparejamiento mediante propensity score |
| **cobalt** | Evaluación del balance entre grupos tras el emparejamiento |  
  
**Funcionalidades principales:**  
- Estimación de propensity score
- Emparejamiento entre grupos
- Evaluación del equilibrio de covariables
- Diagnóstico gráfico del balance  
  
### 5. Diagnóstico y evaluación de modelos  
Estas librerías se emplean para evaluar el ajuste y el rendimiento de los modelos de regresión.  
  
| Paquete | Función principal |
|----------|-------------------|
| **car** | Diagnóstico de colinealidad (`vif()`) |
| **pscl** | Cálculo de pseudo R² |
| **ResourceSelection** | Test de Hosmer-Lemeshow |
| **pROC** | Curvas ROC y cálculo del AUC |  
  
**Funcionalidades principales:**  
- Evaluación de multicolinealidad
- Bondad de ajuste
- Evaluación de la calibración
- Capacidad discriminativa del modelo mediante curvas ROC 
  
