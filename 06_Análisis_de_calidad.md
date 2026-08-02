## Objetivo

Una vez finalizado el proceso de transformación de las distintas fuentes de información, se llevó a cabo un control de calidad (*QA*) con el objetivo de garantizar que todas las entidades del modelo relacional presentaran una estructura consistente, información íntegra y valores plausibles antes de la construcción del dataset analítico.

Las comprobaciones se realizaron de forma independiente para cada entidad y posteriormente a nivel global del modelo, verificando tanto la calidad interna de cada tabla como la integridad referencial entre ellas.

---

## Metodología general

Todas las entidades fueron sometidas al mismo conjunto de verificaciones, adaptando únicamente las comprobaciones de consistencia a las características específicas de cada una.

En términos generales, el control de calidad incluyó las siguientes etapas:

1. **Verificación estructural**
   - Número de registros y variables
   - Tipos de datos
   - Estructura general de la entidad

2. **Evaluación de completitud**
   - Identificación de valores perdidos (NA)
   - Resumen descriptivo de todas las variables

3. **Integridad de las claves**
   - Unicidad de la clave primaria
   - Detección de registros completamente duplicados

4. **Distribución de variables**
   - Variables categóricas mediante tablas de frecuencias
   - Variables continuas mediante histogramas y boxplots

5. **Evaluación de normalidad**
   - Test de Shapiro-Wilk
   - Inspección visual mediante gráficos QQ-Plot

6. **Detección de valores atípicos**
   - Identificación mediante el criterio del rango intercuartílico (IQR)

7. **Comprobaciones de consistencia**
   - Rangos biológicamente plausibles
   - Relaciones lógicas entre variables
   - Consistencia temporal
   - Restricciones específicas de cada entidad

---

## Control de calidad por entidades

### MADRE

La entidad **MADRE** contiene la información demográfica básica de cada mujer incluida en el estudio.

Además de las verificaciones generales descritas anteriormente, se realizaron comprobaciones específicas sobre:

- plausibilidad de la talla
- plausibilidad del año de nacimiento
- existencia de nacionalidad registrada  
  
Estas comprobaciones permiten detectar posibles errores de codificación o registros incompletos que puedan afectar a variables demográficas utilizadas posteriormente en los análisis.

### EMBARAZO

La entidad **EMBARAZO** constituye el núcleo del modelo de datos y contiene la mayor parte de las variables clínicas relacionadas con la gestación.

Además del control general, se verificó específicamente:

- coherencia entre peso inicial, peso final y ganancia de peso
- plausibilidad del IMC inicial y final
- rango de edad materna
- coherencia entre número de embarazos, abortos y nacimientos previos
- consistencia temporal entre la Fecha de Última Regla (FUR) y la fecha del parto
- duración biológicamente plausible de la gestación

Estas comprobaciones permiten identificar inconsistencias clínicas y errores derivados del proceso de transformación.

### HIJO

La entidad **HIJO** recoge las variables neonatales correspondientes a cada recién nacido.

Además del procedimiento estándar de QA, se revisó la plausibilidad clínica de:

- peso al nacimiento
- talla
- perímetro craneal
- edad gestacional
- relación entre edad gestacional y peso al nacimiento
- presencia de malformaciones

También se comprobó la distribución temporal de las fechas de nacimiento para detectar posibles anomalías.

### SITUACION_ADMIN_MADRE

Esta entidad contiene la información administrativa anual de cada madre.

Además de las verificaciones comunes, se comprobó:

- rango temporal de los años administrativos
- existencia de información para TSI, ZBS e índice de privación
- unicidad del registro para cada combinación **madre-año**

### SITUACION_ADMIN_HIJO

La entidad administrativa del recién nacido fue sometida al mismo procedimiento de validación.

Las comprobaciones específicas incluyeron:

- ausencia de valores vacíos en TSI, ZBS e índice de privación
- existencia de un único registro administrativo por hijo

### DIAGNOSTICO

La entidad **DIAGNOSTICO** integra la información clínica procedente de diferentes fuentes asistenciales.

Además de las comprobaciones generales, se verificó:

- distribución de diagnósticos según tipo de paciente
- distribución por origen de la información
- correspondencia entre tipo de paciente y fuente de datos
- existencia de códigos diagnósticos válidos
- ausencia de diagnósticos duplicados para un mismo paciente en la misma fecha
- coherencia temporal de las fechas de diagnóstico

### USO_SERVICIO

Esta entidad resume la utilización de recursos sanitarios durante el embarazo.

Las comprobaciones específicas incluyeron:

- distribución del número de visitas prenatales
- utilización de atención primaria
- utilización hospitalaria
- identificación de embarazos sin ninguna visita registrada
- detección de recuentos negativos
- identificación de valores extremadamente elevados que pudieran corresponder a errores de agregación

---

## Validaciones globales del modelo relacional

Una vez verificada la calidad individual de cada entidad, se realizaron comprobaciones sobre el conjunto del modelo para garantizar su coherencia relacional.

### Integridad referencial

Se verificó que todas las claves foráneas hicieran referencia a registros existentes en sus respectivas entidades principales.

En particular, se comprobó que:

- todos los embarazos pertenecieran a una madre existente
- todos los hijos estuvieran asociados a un embarazo válido
- toda la información administrativa estuviera asociada a su correspondiente madre o hijo
- todos los registros de utilización sanitaria pertenecieran a un embarazo existente
- todos los diagnósticos correspondieran a pacientes presentes en el modelo

Estas verificaciones se realizaron mediante operaciones `anti_join()`.

### Cardinalidades

Se evaluó que las relaciones entre entidades respetaran las cardinalidades definidas durante el diseño del modelo E/R.

En concreto se revisó:

- número de embarazos por madre
- número de hijos por embarazo
- número de diagnósticos registrados por paciente

Estas comprobaciones permiten detectar posibles duplicaciones o errores de agregación.

### Consistencia temporal

Se realizaron validaciones temporales entre distintas entidades del modelo.

Entre ellas:

- ausencia de embarazos con FUR posterior a la fecha del parto
- inexistencia de recién nacidos cuya fecha de nacimiento fuera anterior al inicio del embarazo

### Claves foráneas obligatorias

Finalmente se verificó que todas las claves foráneas obligatorias estuvieran correctamente informadas y no presentaran valores ausentes.

Se comprobó la presencia de:

- `id_madre` en EMBARAZO
- `id_embarazo` en HIJO
- `id_madre` en SITUACION_ADMIN_MADRE
- `id_hijo` en SITUACION_ADMIN_HIJO
- `id_embarazo` en USO_SERVICIO

---

## Resumen del control de calidad

El proceso de control de calidad permitió verificar de forma sistemática la integridad, consistencia y plausibilidad de todas las entidades que conforman el modelo relacional.

Las comprobaciones abarcaron tanto aspectos estructurales como clínicos y temporales, incluyendo la validación de claves primarias, integridad referencial, distribuciones de variables, valores atípicos y reglas de consistencia específicas para cada entidad.

La aplicación de este procedimiento garantiza que los datos transformados presentan un nivel de calidad adecuado para la construcción del dataset analítico y para el desarrollo de los análisis estadísticos posteriores.