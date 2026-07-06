## Objetivo  
  
En este apartado se describen las principales librerías utilizadas durante el desarrollo del proyecto, agrupadas según la fase del flujo de trabajo en la que estén implicadas.  
  
La separación por funcionalidades facilita el mantenimiento del código y permite identificar rápidamente las dependencias necesarias en cada etapa del proyecto.  
 
## Entorno de desarrollo  
* **Lenguaje:** R (Versión 4.5)  
* **IDE:** RStudio Desktop  
* **Control de versiones:** GitHub, Git y Fork (como interfaz gráfica)  
  
## Gestión de dependencias  
  
Todas las dependendias se cargarán desde el script `00_config.R`, evitando repetir llamadas a `library()` en el resto de scripts.  
  
Cada script del directorio `R\` contiene únicamente el código necesario para construir la entidad correspondiente del modelo E/R.  
  
## Paquetes empleados  
  
### 1. Construcción de entidades (ETL)  
  
Estas librerías se emplearán para la lectura de datos, limpieza, transformación y generación de las entidades definidas en el modelo E/R.  
  
| Paquete | Función principal |
|----------|-------------------|
| **readr** | Lectura y escritura de archivos CSV |
| **tidyverse** | Manipulación de datos (`dplyr`), joins, transformaciones (`tidyr`) y funciones auxiliares para el proceso ETL |
| **janitor** | Limpieza de nombres de variables y utilidades para depuración de datos |
| **lubridate** | Conversión y manipulación de fechas |  
  
**Funcionalidades principales:**

- Lectura de las fuentes originales
- Limpieza de nombres de variables
- Conversión de tipos de datos
- Eliminación de duplicados
- Transformación de variables
- Construcción de identificadores
- Joins entre entidades
- Exportación de las tablas finales del modelo E/R  
 
### 2. Análisis descriptivo  
  
PENDIENTE  
  
### 3. Visualización de datos   
  
PENDIENTE  
  
### 4. Modelos de regresión  
  
PENDIENTE  
  
