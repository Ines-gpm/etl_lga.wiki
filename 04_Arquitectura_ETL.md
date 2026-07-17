## Objetivo  
Este apartado describe la arquitectura del proceso ETL desarrollado para integrar las distintas fuentes de información utilizadas en el estudio. Se documentan las fases de extracción, transformación y carga, así como el flujo de datos seguido hasta obtener el modelo relacional final.  
  
## Arquitectura general  
El proceso ETL sigue una arquitectura secuencial donde múltiples fuentes de información independientes se integran progresivamente hasta construir un único modelo de datos.  
  
<img width="700" height="225" alt="Arquitectura_basica drawio" src="https://github.com/user-attachments/assets/1f31a774-787a-428d-812b-3a27d996dad3" />
  
Cada entidad del modelo se construye de forma independiente, reutilizando fuentes necesarias y aplicando posteriormente las relaciones definidas del modelo E/R.  
  
La ejecución completa del proceso ETL se realiza mediante un script principal (`Main.R`), que ejecuta secuencialmente cada uno de los scripts responsables de construir las distintas entidades del modelo. Esta organización facilita la reproducibilidad del proceso y garantiza que las dependencias entre entidades se resuelvan en el orden correcto.  
  
## Fuentes de datos  
  
| Archivo | Fuente | Utilización |
| ------- | ------ | ----------- |
| madre_cartilla.csv | Cartilla embarazo | EMBARAZO, MADRE |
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
* Identificación y tratamiento de valores perdidos  
* Detección de valores extremos mediante una inspección de distribuciones  
* Sustitución de valores claramente erróneos por valores ausente  
* Propagación de la FUR dentro de un mismo embarazo
  
### Conversión de tipos  
Las variables se convierten al tipo de dato adecuado para facilitar su tratamiento. Las principales conversiones son:  
* Conversión de fechas a objetos `Date`  
* Conversión de variables numéricas almacenadas como texto  
* Variables categóricas  
  
### Estandarización
* Nombres de variables en snake_case  
* Fechas en formato ISO 8601 (YYYYMMDD)  
* Renombrado de variables  
* Unidades de medida consitentes  
* Nomenclatura homogénea de identificadores (*id_*)  
  
### Variables derivadas  
Durante el proceso ETL se generan variables que no existen explicitamente en las fuentes originales. Entre ellas destacan:  
* Identificadores artificiales  
* Reconstrucción cronológica de embarazos  
* Asociación embarazo-parto
* Peso inicial y final del embarazo  
* Ganancia de peso durante el embarazo  
* IMC inicial y final  
* Número de visitas por embarazo  
* Año administrativo asociado al embarazo  
* Año de inicio del embarazo  
* Fecha de nacimiento reconstruida  
  
### Reconstrucción de embarazos y asociación embarazo-parto-hijo  
Las fuentes de información originales no contienen un identificador único que permita relacionar de forma directa cada embarazo con el parto correspondiente y con los recién nacidos asociados.

Por este motivo, fue necesario desarrollar un procedimiento de reconstrucción cronológica capaz de identificar cada episodio gestacional y vincularlo posteriormente con el parto y los hijos registrados en las diferentes bases de datos.

El resultado de este proceso es una tabla auxiliar denominada **`embarazos_aux`**, utilizada posteriormente durante la construcción de las entidades **EMBARAZO**, **HIJO**, **USO_SERVICIO** y **SITUACION_ADMIN_MADRE**.  
  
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

En primer lugar se realiza la limpieza y estandarización de todas las fuentes implicadas:

- Conversión de nombres mediante `clean_names()`
- Eliminación de registros duplicados
- Conversión de fechas al tipo `Date`
- Filtrado de madres pertenecientes a la población de estudio

2. **Propagación de la FUR**

En la cartilla de la madre la **Fecha de Última Regla (FUR)** suele registrarse únicamente durante la primera visita del embarazo.

Para evitar que un mismo embarazo quede dividido en varios episodios independientes, este valor se propaga al resto de visitas correspondientes a la misma madre mediante:
- Orden cronológico de visitas
- Propagación descendente (`fill()`)

3. **Identificación de la primera visita**

Cuando la FUR no está disponible, se calcula la fecha correspondiente a la primera visita registrada para dicho embarazo. Esta fecha servirá posteriormente como referencia temporal.

4. **Construcción de la fecha de referencia**

Cada embarazo queda representado mediante una única fecha de referencia:

- Si existe FUR, se utiliza ésta.
- En caso contrario, se utiliza la fecha de la primera visita registrada.

De esta forma, todos los embarazos disponen de una referencia cronológica única.

5. **Identificación de los embarazos**

Cada combinación formada por el identificador de la madre y la fecha de referencia se considera un embarazo diferente.  
A cada embarazo se le asigna un identificador artificial (`id_embarazo`) que será utilizado posteriormente como clave primaria de la entidad **EMBARAZO**.

6. **Reconstrucción cronológica de los partos**

La información neonatal contiene un registro por recién nacido. Cuando existen gestaciones múltiples (gemelos o trillizos), varios registros corresponden realmente al mismo parto.

Para evitar duplicidades:
- Se obtiene una única fecha de parto por embarazo.
- Se conserva un único registro para cada combinación madre-fecha de parto.

7. **Asociación embarazo-parto**

Cada embarazo reconstruido se relaciona con el parto cuya fecha presenta la menor distancia temporal respecto a la fecha de referencia calculada anteriormente. Esta estrategia permite asociar correctamente ambos eventos incluso cuando existen varios embarazos registrados para una misma madre.

8. **Fecha de inicio del embarazo**

Finalmente se calcula la fecha de inicio utilizada por el resto de entidades. Se aplica el siguiente criterio:  
- Si existe FUR, ésta se considera la fecha de inicio.
- Si la FUR no está disponible, la fecha de inicio se aproxima restando nueve meses a la fecha del parto.

#### Tabla auxiliar generada

El procedimiento genera la tabla auxiliar **`embarazos_aux`**, que no forma parte del modelo entidad-relación final puesto que su única finalidad es facilitar la construcción del resto de entidades.

Las principales variables generadas son:

| Variable | Descripción |
|----------|-------------|
| `id_embarazo` | Identificador artificial del embarazo |
| `id_madre` | Identificador de la madre |
| `fecha_inicio` | Fecha estimada de inicio del embarazo |
| `fecha_referencia` | Fecha utilizada para reconstruir el episodio gestacional |
| `fecha_parto` | Fecha del parto asociada al embarazo |
| `tipo_parto` | Tipo de parto asociado |  
  
### Controles de calidad  
Antes de generar cada entidad, se realizaron distintas comprobaciones de calidad para verificar la consistencia de los datos. Entre ellas se incluyen:  
* Comprobación de claves primarias duplicadas
* Comprobación de claves foráneas
* Verificación del número de registros antes y después de cada transformación
* Comprobación de cardinalidades entre entidades
* Inspección de valores extremos mediante histogramas y diagramas de caja  
* Verificación de rangos clínicamente plausibles  
  
Estas validaciones permiten detectar errores de integración antes de la construcción del modelo final.  
  
## Fase 3: Carga  
### Construcción de entidades  
Cada entidad se exporta como un archivo CSV independiente que constituye la entrada para las fases posteriores del análisis estadístico y modelos de regresión.  
  
| Script | Entidad generada |
| ------ | ---------------- |
| 01_build_madre.R | MADRE |
| 02_build_embarazo.R | EMBARAZO |
| 03_build_hijo.R | HIJO |
| 04_build_situacion_admin_madre.R | SITUACION_ADMIN_MADRE |
| 05_build_situacion_admin_hijo.R | SITUACION_ADMIN_HIJO |
| 06_build_diagnostico.R | DIAGNOSTICO |
| 07_build_uso_servicio.R | USO_SERVICIO |  
  
### Relaciones  
Una vez construidas todas las entidades, las relaciones definidas en el modelo entidad-relacion se establecen mediante los identificadores primarios y claves foráneas correspondientes.  
