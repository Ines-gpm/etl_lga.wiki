## Objetivo  
  
En este apartado se describen las principales librerías utilizadas durante el desarrollo del proyecto, agrupadas según la fase del flujo de trabajo en la que estén implicadas.  
  
La separación por funcionalidades facilita el mantenimiento del código y permite identificar rápidamente las dependencias necesarias en cada etapa del proyecto.  
 
## Entorno de desarrollo  
* **Lenguaje:** R (Versión 4.5)  
* **IDE:** RStudio Desktop  
* **Control de versiones:** GitHub, Git y Fork (como interfaz gráfica)  
  
## Gestión de dependencias  
  
Todas las dependencias se cargarán desde el script `00_config.R`, que se ejecuta al inicio del flujo de trabajo. De esta manera, se evita repetir llamadas a `library()` en el resto de scripts.  
  
Para cada paquete se comprueba si está instalado y en caso contrario, se instala automáticamente y posteriormente se carga en la sesión de trabajo.  
  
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
  
### 2. Análisis de calidad (QA)  
  
Estas librerías se emplearán para verificar la calidad de las tablas transformadas antes de realizar cualquier análisis.  
  
| Paquete | Función principal |
|----------|-------------------|
| **tidyverse** | Manipulación de datos y generación de gráficos exploratorios |
| **skimr** | Resumen automático de variables y estadísticos descriptivos |
| **naniar** | Detección y resumen de valores perdidos |
| **lubridate** | Conversión y validación de variables temporales |  
  
**Funcionalidades principales: **  
* Comprobación de dimensiones y estructura de las tablas  
* Verificación de tipos de variables  
* Identificación de valores perdidos (NA)  
* Detección de registros duplicados  
* Validación de claves primarias  
* Comprobación de integridad referencial entre entidades  
* Identificar valores fuera de un rango  
* Representación gráfica de distribuciones y detección visual de anomalías
  
### 3. Análisis descriptivo  
  
PENDIENTE   
  
### 4. Visualización de datos   
  
PENDIENTE  
  
### 5. Modelos de regresión  
  
PENDIENTE  
  
