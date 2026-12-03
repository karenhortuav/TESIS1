# Objetivos

1. Identificar las principales barreras de acceso al transporte público en los asentamientos humanos de desarrollo incompleto de Cali.

2. Describir las condiciones de accesibilidad de los habitantes de los asentamientos humanos de desarrollo incompleto y su relación con la ubicación de los principales centros laborales en la ciudad.
  
3. Explorar patrones espaciales que influyen en el acceso a las oportunidades laborales de los habitantes de los asentamientos humanos de desarrollo incompleto de Cali según sus niveles de accesibilidad al transporte público y su proximidad a los centros de empleo. 


# Bitácora del proyecto

## Proyecto
DISPARIDADES ESPACIALES EN LA ACCESIBILIDAD A LAS OPORTUNIDADES LABORALES: UN ANÁLISIS DE LAS BARRERAS DE ACCESO AL TRANSPORTE PÚBLICO EN LOS ASENTAMIENTOS HUMANOS DE DESARROLLO INCOMPLETO DE CALI

## Objetivo de la bitácora
Registrar de manera cronológica los avances metodológicos, decisiones tomadas, insumos utilizados, dificultades encontradas y actividades pendientes del proyecto, con el propósito de garantizar trazabilidad y reproducibilidad del proceso de investigación.

---

# Estado actual del proyecto

Actualmente se ha avanzado en la delimitación preliminar de clusters de AHDI, evaluación de su representatividad poblacional y habitacional, cálculo de pesos poblacionales, generación de centroides ponderados, acotamiento espacial de los clusters y validación de los puntos de origen que serán utilizados posteriormente en las simulaciones de accesibilidad.

El trabajo actual se concentra en consolidar las unidades espaciales definitivas y los puntos de origen que representarán a los asentamientos en los análisis posteriores de origen-destino.

---

# 1. Preparación y depuración de la información espacial

## Qué se hizo

Se trabajó inicialmente con la capa AHDI_Union, correspondiente a la integración espacial de los asentamientos humanos de desarrollo incompleto con información territorial y sociodemográfica.

Durante la revisión de los registros se identificaron duplicados, por lo que se realizó una depuración de la base.

Universo inicial:
191 registros de AHDI.

Universo depurado:
188 AHDI únicos.

La capa depurada constituye actualmente el universo de referencia del estudio.

## Resultado

- AHDI totales depurados: 188
- Población total: 164.463 habitantes
- Viviendas totales: 61.665

## Estado
Finalizado.

---

# 2. Construcción preliminar de clusters

## Qué se hizo

La capa de AHDI fue transformada a puntos mediante Feature To Point para permitir análisis de distribución espacial.

Posteriormente se utilizó un criterio basado en la concentración de viviendas para identificar asentamientos con mayor densidad residencial relativa.

Sobre los asentamientos seleccionados se aplicaron elipses de desviación estándar, agrupadas territorialmente, con el propósito de identificar patrones de concentración y orientación espacial.

Las elipses se relacionaron posteriormente con la capa de barrios de Cali. Los barrios asociados fueron seleccionados, exportados y disueltos espacialmente.

Mediante Multipart To Singlepart se separaron las agrupaciones espacialmente independientes.

## Resultado

Se obtuvieron inicialmente 8 clusters territoriales.

## Estado
Finalizado como construcción preliminar.

## Observación

Los clusters fueron posteriormente sometidos a procesos adicionales de validación y ajuste, por lo cual los 8 clusters iniciales no necesariamente equivalen a las unidades finales utilizadas como puntos de origen.

---

# 3. Evaluación de representatividad

## Qué se hizo

Se comparó el universo depurado de 188 AHDI con los asentamientos incorporados en el proceso de clusterización.

AHDI incluidos:
106.

AHDI excluidos:
82.

Se calcularon población y viviendas para cada grupo mediante Summary Statistics.

## Resultados

| Grupo | N° AHDI | Población | % población | Viviendas | % viviendas |
|---|---:|---:|---:|---:|---:|
| Total | 188 | 164.463 | 100 % | 61.665 | 100 % |
| Incluidos | 106 | 125.601 | 76,37 % | 47.451 | 76,95 % |
| Excluidos | 82 | 38.862 | 23,63 % | 14.214 | 23,05 % |

Aunque los 106 AHDI representan el 56,38 % del número total de asentamientos, concentran aproximadamente tres cuartas partes de la población y de las viviendas del universo analizado.

## Estado
Finalizado.

---

# 4. Clasificación de asentamientos incluidos y excluidos

## Qué se hizo

Se generó una capa de control denominada AHDI_188_estado_cluster.

Se creó el campo ESTADO_CL para diferenciar los AHDI incluidos y excluidos.

La clasificación definitiva se realizó mediante identificadores únicos de los AHDI, evitando depender exclusivamente de relaciones espaciales que podían seleccionar polígonos vecinos por contacto o pequeños traslapes.

## Resultado

- Incluidos: 106 AHDI
- Excluidos: 82 AHDI

## Estado
Finalizado.

---

# 5. Pesos poblacionales

## Qué se hizo

Para los 106 AHDI incorporados en los clusters se calcularon tres indicadores de participación poblacional:

PESO_CL:
peso del AHDI respecto a la población total de su cluster.

PESO_106:
peso del AHDI respecto a los 125.601 habitantes correspondientes a los 106 AHDI seleccionados.

PESO_188:
peso del AHDI respecto a los 164.463 habitantes del universo depurado.

Se verificaron los resultados mediante Summary Statistics.

## Control de calidad

La suma de PESO_CL dentro de cada cluster fue igual a 100 %.

La suma global de PESO_106 fue igual a 100 %.

La suma global de PESO_188 para los AHDI incluidos corresponde aproximadamente al 76,37 % de la población total del universo.

## Estado
Finalizado.

---

# 6. Identificación de AHDI representativos por cluster

## Qué se hizo

Los asentamientos fueron ordenados mediante:

1. ID_CLUSTER ascendente.
2. PESO_CL descendente.

Posteriormente se creó el campo RANK_CL para establecer la posición poblacional de cada AHDI dentro de su cluster.

Esto permitió identificar los AHDI con mayor participación poblacional dentro de cada agrupación.

## Resultado

Se generaron capas con los principales AHDI de cada cluster para facilitar la interpretación espacial y poblacional.

## Estado
Finalizado.

---

# 7. Centroides ponderados por población

## Qué se hizo

Los polígonos de AHDI fueron convertidos a puntos internos mediante Feature To Point.

Posteriormente se utilizó Mean Center con:

Campo de peso:
población del AHDI.

Campo de caso:
ID_CLUSTER.

El procedimiento permitió obtener un centroide ponderado por población para cada cluster.

## Objetivo

Evitar que la ubicación representativa del cluster dependiera únicamente de su geometría y permitir que los asentamientos con mayor población ejercieran mayor influencia sobre la localización del centro.

## Resultado

Se obtuvo una primera capa de centroides ponderados para los clusters.

## Problema identificado

Durante la validación espacial se observó que algunos centroides quedaban alejados de parte de los asentamientos que representaban e incluso, en determinados casos, podían localizarse en áreas poco adecuadas para ser utilizadas como punto de origen.

Esto generó un nuevo problema metodológico:

¿es válido asumir que toda la población de un cluster inicia su desplazamiento desde un único centroide cuando algunos asentamientos están considerablemente alejados de dicho punto?

## Estado
Finalizado como alternativa inicial, pero posteriormente ajustado.

---

# 8. Acotamiento espacial de los clusters

## Qué se hizo

Se evaluó la continuidad espacial de los clusters mediante Dissolve sin entidades multiparte.

Posteriormente se aplicó:

Buffer +50 m
seguido de
Buffer -50 m

disolviendo las entidades por ID_CLUSTER.

El procedimiento buscó conectar asentamientos próximos sin generar delimitaciones excesivamente amplias.

Posteriormente se utilizaron Multipart To Singlepart y Summary Statistics para evaluar fragmentación y cambios de área.

## Resultados generales

Los clusters 1, 2, 3, 5 y 8 presentaron cambios de área inferiores al 10 %.

Los clusters 6 y 7 presentaron incrementos cercanos al 14-15 %.

El cluster 4 presentó el mayor cambio, aproximadamente 28,51 %.

Los clusters 4, 6 y 7 fueron revisados visualmente.

También se revisaron zonas con presencia de cuerpos de agua, especialmente el entorno de la Laguna del Pondaje, evitando incorporar artificialmente áreas sin presencia efectiva de AHDI.

## Estado
Finalizado.

---

# 9. Alternativas evaluadas para representar los puntos de origen

Durante el proceso se identificaron diferentes alternativas para representar espacialmente los clusters.

## Alternativa 1. Centroide geométrico

Representa únicamente la geometría del cluster.

Ventaja:
procedimiento simple.

Limitación:
puede quedar alejado de las zonas con mayor población o incluso en espacios que no corresponden a asentamientos.

## Alternativa 2. Centroide ponderado por población

Considera la distribución poblacional de los AHDI.

Ventaja:
los asentamientos con mayor población tienen mayor influencia en la ubicación del punto.

Limitación:
cuando el cluster presenta alta dispersión espacial, un único centroide puede seguir estando demasiado alejado de algunos asentamientos.

## Alternativa 3. Punto de origen ajustado mediante criterio de proximidad

Se estableció una distancia euclidiana de referencia de 750 m.

Se generaron buffers de 750 m alrededor de los asentamientos y se identificaron zonas de superposición.

El punto de origen ajustado fue ubicado dentro de una zona que permitiera minimizar las distancias respecto a los asentamientos representados.

## Alternativa 4. Subdivisión de clusters espacialmente dispersos

Cuando un único punto no permitió cumplir el criterio de proximidad, el cluster fue subdividido en agrupaciones territoriales menores.

Esta alternativa fue necesaria para los clusters 4 y 6.

---

# 10. Validación de puntos de origen

## Qué se hizo

Se utilizó Generate Near Table para calcular la distancia entre cada punto de origen ajustado y todos los AHDI que representaba.

Método:
Planar.

Unidad:
metros.

Criterio:
distancia máxima deseable de 750 m.

## Primera validación

Los clusters 2, 5, 7 y 8 pudieron representarse mediante un único punto ajustado.

Los clusters 4 y 6 presentaron distancias superiores al criterio establecido.

## Decisión metodológica

Cluster 4:
se subdividió en 4A, 4B y 4C.

Cluster 6:
se subdividió en 6A, 6B y 6C.

Se generaron nuevos puntos de origen y se repitió la validación.

## Validación final

| Unidad | Distancia máxima aproximada |
|---|---:|
| 2 | 664,82 m |
| 4A | 271,99 m |
| 4B | 658,27 m |
| 4C | 421,75 m |
| 5 | 443,62 m |
| 6A | 577,72 m |
| 6B | 590,59 m |
| 6C | 361,54 m |
| 7 | 582,59 m |
| 8 | 200,81 m |

Todas las unidades evaluadas quedaron por debajo de 750 m.

## Estado
Estado: cerrado mediante decisión metodológica.
Inicialmente se identificó como dificultad la definición de puntos de origen representativos para clusters espacialmente extensos. Se evaluaron centroides ponderados por población, puntos ajustados mediante un criterio máximo de 750 m y subdivisiones internas de los clusters 4 y 6. Aunque estas estrategias permitieron corregir las distancias entre los puntos y los AHDI asociados, en reunión posterior con la dirección del proyecto se decidió no utilizar los clusters de AHDI como unidad geográfica definitiva. Se estableció el asentamiento como unidad principal de análisis, reservando la escala de manzana para indicadores de conectividad interna y utilizando el asentamiento como origen para los análisis de accesibilidad hacia los centros de empleo.

Decisión vigente:
- Unidad geográfica principal: AHDI/asentamiento.
- Escala desagregada para conectividad: manzana.
- Accesibilidad: asentamiento → centros/subcentros de empleo.
- Clusters de AHDI: alternativa metodológica evaluada, no adoptada como unidad final.

---

# 11. Estado metodológico actual

Actualmente se cuenta con:

- universo depurado de AHDI;
- clasificación de incluidos y excluidos;
- evaluación de representatividad;
- clusters preliminares;
- pesos poblacionales;
- centroides ponderados;
- delimitaciones acotadas;
- puntos de origen ajustados;
- subclusters para las agrupaciones espacialmente dispersas;
- tablas de validación de distancias.

La siguiente fase consiste en consolidar definitivamente las unidades de origen para incorporarlas a las simulaciones de accesibilidad origen-destino.

---

# 12. Cuellos de botella actuales

## Justificación de criterios

Se requiere fortalecer la sustentación bibliográfica o técnica de algunos parámetros utilizados, especialmente:

- criterio de representatividad;
- buffer de 50 m utilizado para el acotamiento;
- criterio de proximidad de 750 m para los puntos de origen.

## Consolidación de unidades finales

Debe definirse y documentarse de manera definitiva qué unidades serán utilizadas en las simulaciones posteriores y cuál será su nomenclatura final.

## Reproducibilidad

Existen varias capas intermedias generadas durante los ensayos metodológicos. Se requiere identificar cuáles corresponden a productos definitivos y cuáles deben conservarse únicamente como evidencia del proceso.

## Análisis origen-destino

Está pendiente integrar los puntos de origen definitivos con la información de destinos y posteriormente desarrollar los indicadores de accesibilidad.

## Literatura

Debe consolidarse en un archivo independiente la revisión bibliográfica realizada, indicando para cada documento:

Referencia.
Objetivo.
Metodología.
Indicadores utilizados.
Escala de análisis.
Datos utilizados.
Aporte específico al proyecto.
Limitaciones.

## 08 de octubre de 2026 – Preparación de la prueba piloto de accesibilidad

### Actividades realizadas

Durante la jornada se avanzó en la preparación de la prueba piloto para la simulación de viajes entre los AHDI y los centros de empleo.

En primer lugar, se definió una muestra piloto de 19 AHDI a partir de la capa maestra de 188 asentamientos. La selección se realizó buscando representatividad espacial y cobertura territorial, evitando concentrar todos los casos en una misma zona de la ciudad. Para algunas comunas con distribución espacial dispersa se seleccionó más de un asentamiento representativo.

Los 19 AHDI seleccionados fueron exportados como una capa independiente y posteriormente convertidos a puntos mediante la herramienta `Feature To Point`, garantizando que cada punto se ubicara dentro del polígono del asentamiento.

A cada punto de origen se le calcularon coordenadas geográficas en el sistema WGS 1984 (EPSG:4326), obteniendo los campos de latitud y longitud necesarios para su posterior utilización en las simulaciones mediante Google Maps.

### Centros de empleo

A partir de la revisión de la tesis de Nicolás se identificaron los seis centros de empleo utilizados como destinos en el análisis de accesibilidad:

- Versalles
- Industrial
- San Fernando Nuevo
- Departamental
- El Gran Limonar
- Ciudad Campestre

Debido a que no se cuenta actualmente con el archivo original `CENTROS DE EMPLEOS.xlsx` (no sabemos si existe) utilizado en dicha investigación, se construyó de manera provisional una capa con estos seis centros de empleo.

Los barrios correspondientes fueron seleccionados en ArcGIS Pro y convertidos a puntos representativos mediante `Feature To Point`. Posteriormente se calcularon sus coordenadas geográficas en WGS 1984.

Esta capa se considera provisional y deberá validarse con el director, principalmente para confirmar si los puntos utilizados originalmente corresponden a centroides de los barrios, puntos interiores o a una localización definida mediante otro criterio relacionado con la concentración de empleo.

### Preparación de los archivos para la simulación

Se exportaron a formato `.xlsx` las siguientes tablas:

- `ORIGENES_AHDI_PILOTO_19.xlsx`
- `CENTROS_EMPLEO_6_PROVISIONALES.xlsx`

Los archivos fueron cargados en Google Drive y conectados correctamente con Google Colab.

En Colab se verificó la lectura de ambas bases:

- 19 registros correspondientes a los AHDI piloto.
- 6 registros correspondientes a los centros de empleo.

Posteriormente se construyeron tablas simplificadas para la simulación con la siguiente estructura:

**Orígenes:**
- ID_AHDI
- AHDI
- Latitud
- Longitud

**Destinos:**
- Id_Centro
- Centro_Empleo
- Latitud
- Longitud

Se verificó que los 19 AHDI y los 6 centros contaran con coordenadas válidas.

### Construcción de la matriz origen-destino

A partir de los 19 AHDI piloto y los 6 centros de empleo se generaron todas las combinaciones posibles de origen y destino:

19 AHDI × 6 centros de empleo = 114 pares origen-destino.

Se creó una matriz base con los campos:

- ID_AHDI
- Nombre del AHDI
- Latitud de origen
- Longitud de origen
- ID del centro de empleo
- Nombre del centro de empleo
- Latitud de destino
- Longitud de destino

Esta matriz queda preparada para incorporar posteriormente los tiempos de desplazamiento obtenidos mediante la API de Google Maps.

### Revisión del código

Se revisó el código suministrado por el director (`Código_28-09-2026`) y se identificó que fue diseñado originalmente para trabajar con barrios como origen y centros de empleo como destino.

Para el presente estudio será necesario adaptarlo para utilizar AHDI como unidades de origen.

También se identificó que el código actualizado trabaja con diferentes franjas horarias y contempla simulaciones en transporte público y vehículo particular.

### Dificultades y aspectos pendientes

El principal aspecto pendiente para ejecutar la simulación corresponde al acceso a la API de Google Maps.

Actualmente no se cuenta con una API Key propia ni se conoce si existe un proyecto de Google Maps Platform disponible dentro del grupo de investigación.

También está pendiente confirmar si existe el archivo original `CENTROS DE EMPLEOS.xlsx` utilizado en la tesis de Nicolás o si los seis centros deben ser reconstruidos a partir de la información espacial y laboral disponible.

### Preguntas para la próxima reunión

1. Confirmar si existe el archivo original `CENTROS DE EMPLEOS.xlsx` utilizado en la tesis de Nicolás.
2. Confirmar el criterio espacial utilizado para definir el punto representativo de cada centro de empleo.
3. Definir si se utilizará una API Key del grupo de investigación o si será necesario crear un proyecto propio en Google Maps Platform.
4. Confirmar si la prueba piloto debe ejecutarse utilizando el código actualizado con diferentes franjas horarias o si debe adaptarse el código empleado originalmente por Nicolás.
5. Confirmar qué variables de tiempo deben conservarse para el posterior cálculo del indicador de accesibilidad.

### Estado actual

La prueba piloto se encuentra preparada hasta la construcción de la matriz origen-destino.

Actualmente se dispone de:

- 19 AHDI piloto espacialmente distribuidos.
- 19 puntos de origen con coordenadas geográficas.
- 6 centros de empleo provisionales con coordenadas geográficas.
- 114 pares origen-destino preparados para simulación.
- Archivos de entrada organizados en formato Excel.
- Código cargado y entorno de trabajo preparado en Google Colab.

El siguiente paso será validar los centros de empleo y el acceso a la API de Google Maps para realizar las primeras simulaciones de viaje.

## 29 de octubre de 2026 – Preparación de centroides de barrio y unidades de manzana para el análisis de conectividad

### Objetivo de la sesión

Preparar los insumos espaciales requeridos para iniciar el análisis de conectividad desde las manzanas que conforman los AHDI hacia los centroides de barrio utilizados previamente en las simulaciones de accesibilidad.

### Actividades realizadas

#### 1. Identificación de barrios con AHDI

Se partió de la capa `AHDI_MAESTRA_188`.

Mediante `Summary Statistics` se identificaron inicialmente 67 denominaciones de barrio asociadas a los 188 AHDI.

Como verificación del agrupamiento, se realizó un resumen adicional sobre el campo `FREQUENCY`. La suma obtenida fue de **188 AHDI**, confirmando que los 67 grupos barriales incluían la totalidad de los asentamientos de la capa maestra.

Posteriormente se incorporó al proyecto la tabla `BARRIOS-ESTRATO` de la información suministrada por Santiago, con el propósito de contrastar los nombres de barrio y establecer una posible relación con los 67 barrios identificados. Debido a restricciones de lectura directa del archivo Excel en ArcGIS Pro, la hoja fue convertida a formato CSV y posteriormente exportada a la geodatabase del proyecto para continuar con los cruces y validaciones.

El cruce inicial por nombre con la base de Santiago presentó diferencias de nomenclatura, por lo que se decidió realizar una validación espacial con la capa oficial de barrios.

#### 2. Validación espacial de barrios

Se utilizó `Spatial Join` entre los AHDI y la capa oficial de barrios.

Resultados:

- 146 AHDI con correspondencia directa mediante intersección.
- 42 AHDI sin correspondencia directa.

Los 42 casos se analizaron por comuna/corregimiento:

- 39 correspondían a corregimientos.
- 3 correspondían a zonas urbanas.

Casos urbanos resueltos:

- El 30 → Brisas de Mayo.
- Jarillón Floralia Río Cali → Ciudadela Floralia.
- Jarillón Floralia Río Cauca → Paso del Comercio.

Para Jarillón Floralia Río Cali se utilizó `Generate Near Table` restringiendo la búsqueda a barrios de Comuna 06. Ciudadela Floralia resultó ser el barrio más cercano, con una distancia aproximada de 14,77 m.

Resultado final:

- 149 AHDI urbanos con barrio validado.
- 39 AHDI de corregimientos separados para revisión metodológica posterior.

#### 3. Consolidación de barrios

Mediante `Summary Statistics` se identificaron:

**54 barrios oficiales** asociados a los 149 AHDI urbanos.

Se creó el campo `ID_BARRIO_KEY` para homologar códigos de barrio entre las diferentes fuentes.

El Join con `BARRIOS_ESTRATO_SANTIAGO` produjo:

**0 de 54 barrios sin correspondencia.**

#### 4. Filtrado de la matriz de Santiago

Se preparó la hoja `SIMULACION-HANSEN` para su uso en ArcGIS.

Después de limpiar encabezados y exportar a la geodatabase se obtuvieron:

**2.172 registros válidos.**

Se filtró la matriz utilizando los 54 barrios validados.

Resultado:

**54 barrios × 6 centros de empleo = 324 registros.**

Tabla generada:

`SIMULACION_HANSEN_AHDI_324`

#### 5. Obtención de coordenadas únicas por barrio

Se utilizó `Summary Statistics` para consolidar las seis filas de cada barrio.

Resultado:

**54 registros únicos.**

Cada registro conservó:

- ID del barrio.
- Nombre del barrio.
- Latitud del origen.
- Longitud del origen.

La frecuencia fue igual a 6 para todos los barrios, confirmando la presencia de los seis centros de empleo.

Tabla resultante:

`Centroides_Barrios_AHDI_54_tabla`

#### 6. Creación de centroides de barrio

Las coordenadas fueron convertidas a campos Double.

Se utilizó `XY Table To Point`:

- X = longitud.
- Y = latitud.
- Sistema = WGS 1984.

Capa resultante:

`Centroides_Barrios_AHDI_54`

Posteriormente fue proyectada a:

**MAGNA Cali Valle del Cauca 2009**

Capa:

`Centroides_Barrios_AHDI_54_MAGNA`

#### 7. Selección de manzanas asociadas a los AHDI

Se utilizó la capa `vulnerabilidad`, compuesta por 13.151 manzanas.

Se realizó `Select By Location` utilizando como criterio que el centro de la manzana estuviera dentro de un AHDI urbano.

Resultado:

**1.240 manzanas seleccionadas.**

Capa:

`Manzanas_AHDI_149`

Posteriormente se realizó un `Spatial Join` con los AHDI para incorporar los identificadores de asentamiento y barrio.

Validación:

**0 de 1.240 manzanas con ID_AHDI nulo.**

#### 8. Generación de puntos de manzana

Se utilizó `Feature To Point` con la opción `Inside`.

Resultado:

**1.240 puntos de manzana.**

Capa:

`Puntos_Manzanas_AHDI_1240`

Posteriormente se realizó un `Join Field` con los 54 centroides de barrio.

Se incorporaron:

- `ID_BARRIO_KEY`
- `BARRIO_VAL`
- `LAT_DBL`
- `LON_DBL`
- `X_CENTRO`
- `Y_CENTRO`

Validación:

**0 de 1.240 puntos sin centroide asociado.**

### Estructura espacial obtenida

La información queda organizada de la siguiente manera:

`Manzana → AHDI → Barrio validado → Centroide de barrio`

Esta estructura constituye el insumo base para el análisis de conectividad.

### Cuello de botella / aspecto pendiente

Actualmente no se dispone de una red previamente definida para realizar el análisis de conectividad.

Se identificó en IDESC una capa de `Jerarquización vial` con aproximadamente 24.930 segmentos de polilínea y campos como:

- `tipo_via`
- `estado_act`
- `nombre`

La capa incluye vías existentes y proyectadas.

Antes de continuar es necesario validar con el director:

1. Si esta capa debe utilizarse como base de la red.
2. Si existe una capa vial o Network Dataset previamente preparado.
3. Si el análisis debe representar movilidad peatonal, vial o ambas.
4. Si deben utilizarse únicamente vías con estado `EXISTENTE`.
5. Qué atributos y restricciones requiere la red para los indicadores de conectividad.

### Próximo paso

Validar la fuente de red vial y, una vez definida, preparar el Network Dataset o estructura de red necesaria para calcular las métricas de conectividad entre las 1.240 manzanas y los 54 centroides de barrio.

**Actualización de bitácora: corrección de centroides y pruebas piloto de acceso peatonal - 27/11/2026**

# Bitácora metodológica — Revisión territorial y análisis de acceso peatonal

**Periodo:** posterior a la reunión del 6 de noviembre de 2026, con corte al 27 de noviembre de 2026.  
**Estado:** revisión territorial y pruebas piloto realizadas; análisis general pendiente.

## 1. Objetivo de la etapa

Atender las observaciones del director relacionadas con la ubicación de los centroides barriales respecto a los asentamientos humanos de desarrollo incompleto (AHDI), revisar la correspondencia espacial entre asentamientos, barrios y manzanas, y evaluar la viabilidad de utilizar la red vial HERE de 2016 para estimar el acceso desde las manzanas hasta los centroides barriales mediante Network Analyst de ArcGIS Pro.

## 2. Revisión de la clasificación territorial de los AHDI

Se revisó la clasificación inicial de los 188 AHDI, que comprendía 149 asentamientos urbanos y 39 pertenecientes a corregimientos sin asignación a un barrio urbano. Mediante la intersección con los polígonos oficiales de barrios se calculó el porcentaje de cobertura barrial de cada asentamiento:

`Cobertura barrial (%) = (Área del AHDI cubierta por barrios / Área total del AHDI) × 100`

Se identificaron 11 asentamientos registrados administrativamente en corregimientos y con una cobertura barrial inferior al 5 %. Se revisaron visualmente sus geometrías para comprobar el carácter marginal de las intersecciones. El 5 % se empleó como criterio preliminar de revisión, complementado con la información administrativa y cartográfica, no como regla general de clasificación.

Como resultado, se reclasificaron los 11 casos y se consolidó nuevamente el universo de estudio:

| Clasificación | Inicial | Corregida |
| --- | ---: | ---: |
| AHDI urbanos | 149 | 138 |
| AHDI de corregimientos | 39 | 50 |
| Total | 188 | 188 |

Se verificó la unicidad del campo `ID_AHDI` mediante un resumen de estadísticas. Se obtuvieron 188 identificadores y no se detectaron duplicados ni identificadores nulos en las verificaciones realizadas.

**Productos:** `AHDI_11_corregimientos_interseccion_marginal`, `AHDI_138_urbanos_corregidos`, `AHDI_50_corregimientos`, `AHDI_188_clasificacion_corregida` y `Verificacion_ID_AHDI_188`.

### 2.1. AHDI urbanos sin intersección directa con barrios

Tres de los 138 AHDI urbanos no presentaron intersección directa con los polígonos barriales. Se conservaron en el conjunto urbano y se estableció una asociación operativa mediante proximidad espacial, considerando también la coherencia administrativa.

| AHDI | Barrio asociado | Código | Distancia mínima entre geometrías (m) |
| --- | --- | --- | ---: |
| El 30 (`AHDI_052`) | Brisas de Mayo | 2006 | 4,89 |
| Jarillón Floralia Río Cali (`AHDI_076`) | Ciudadela Floralia | 0610 | 14,77 |
| Jarillón Floralia Río Cauca (`AHDI_182`) | Paso del Comercio | 0603 | 1,70 |

En el segundo caso, el barrio más cercano sin restricción administrativa era Brisas de Los Álamos (7,16 m), perteneciente a otra comuna. Se conservó Ciudadela Floralia por corresponder a la comuna 06 del asentamiento. Estas asociaciones no constituyen intersecciones ni modificaciones de los límites administrativos.

**Productos:** `AHDI_3_urbanos_sin_barrio`, `Distancia_3_AHDI_Barrio_Cercano` y `AHDI_3_urbanos_con_barrio_cercano`.

## 3. Revisión de los centroides barriales

A partir de la observación del director, se identificaron visualmente diez casos en los que la representación de los centroides requería revisión. Para determinar si la inconsistencia estaba relacionada con su estimación, se utilizó la herramienta **Feature To Point (Entidad a punto)** sobre los 339 registros de la capa `Barrios`, con dos configuraciones:

- Centroide geométrico: opción `Inside` desactivada.
- Punto interior: opción `Inside` activada, para garantizar la ubicación dentro del polígono correspondiente.

Se obtuvieron 339 puntos con cada configuración y se compararon con la capa inicial de 54 centroides de Santiago. En Mario Correa Rengifo, los dos puntos generados en ArcGIS presentaron ubicaciones próximas. Al consultar las coordenadas originales de Santiago, se comprobó que su punto también estaba dentro del barrio y cerca de ambos puntos.

La revisión permitió establecer que, en este caso, la inconsistencia no se debía al método de estimación del centroide, sino a que el barrio no estaba incluido en la selección inicial. Por esta razón, se optó por conservar las coordenadas originales de Santiago y corregir la selección de barrios, evitando modificar los puntos asociados a sus simulaciones previas de accesibilidad.

**Productos:** `Centroides_Barrios_Geometrico` y `Centroides_Barrios_Inside`.  
**Referencia de comparación:** `Centroides_Barrios_AHDI_54_MAGNA`.

## 4. Corrección de la relación espacial AHDI–barrio

Se realizó una intersección espacial (**Intersect**) entre `AHDI_138_urbanos_corregidos` y `Barrios`, permitiendo conservar múltiples relaciones entre un asentamiento y los barrios que intersecta. Se obtuvieron 222 registros de intersección correspondientes a 135 AHDI; los tres restantes corresponden a los casos de proximidad descritos anteriormente.

En la revisión de atributos se distinguieron los campos heredados de la asignación anterior (`id_barrio`, `barrio`) de los campos generados por la intersección (`id_barrio_1`, `barrio_1`), que tenían alias iguales. Se utilizaron estos últimos para calcular `ID_BARRIO_FIN` y `BARRIO_FIN` en la capa de intersecciones.

Mediante **Summary Statistics (Resumen de estadísticas)**, agrupando por los códigos y nombres corregidos, se identificaron 78 barrios con intersección espacial. La comparación con la selección inicial arrojó:

| Resultado | Barrios |
| --- | ---: |
| Selección inicial | 54 |
| Presentes en ambas selecciones | 51 |
| Nuevos barrios identificados | 27 |
| Barrios de la selección inicial ausentes en la nueva | 3 |
| Selección corregida de candidatos | 78 |

Los tres barrios asociados por proximidad ya están contenidos en los 78 registros. La nueva selección conserva incluso intersecciones marginales, por lo que los 78 se consideran destinos candidatos y no necesariamente destinos definitivos.

**Productos:** `AHDI_138_Barrios_Intersecciones` y `Resumen_Barrios_Interseccion_Corregido`.

## 5. Recuperación de los centroides originales de Santiago

Se cruzaron los códigos de los 78 barrios con `SIMULACION_HANSEN_SANTIAGO_GDB` mediante **Join Field (Campo de unión)**. Se recuperaron 468 registros (78 barrios × 6 centros de empleo). Se consolidaron las coordenadas de origen mediante un resumen estadístico por barrio, tomando una latitud y una longitud por grupo de seis simulaciones, bajo el supuesto de que comparten el mismo origen.

Las coordenadas se convirtieron a tipo Double y se generaron los puntos mediante **XY Table To Point**, usando longitud como X, latitud como Y y WGS 1984 (EPSG:4326). Posteriormente se proyectaron a MAGNA Cali Valle del Cauca 2009, utilizando la transformación `MAGNA_To_WGS_1984_1`.

La revisión visual posterior de los diez casos mostró los siguientes resultados:

| Caso de revisión | Resultado observado |
| --- | --- |
| Prados del Sur – Mario Correa Rengifo | Se recuperó el punto de Mario Correa Rengifo. |
| Las Orquídeas | Ausente en la nueva selección; el AHDI relacionado fue reclasificado como corregimiento. |
| Desepaz Invicali | Ausente en la nueva selección; el AHDI relacionado fue reclasificado como corregimiento. |
| Planta de Tratamiento | Se recuperó Puerto Mallarino. |
| Petecuy Tercera Etapa | Se recuperaron Petecuy Primera Etapa y Jorge Eliécer Gaitán. |
| Urbanización Calimio | Se recuperó Petecuy Segunda Etapa. |
| Ciudadela Floralia | Se conservaron los puntos de Ciudadela Floralia y Paso del Comercio. |
| Menga | Se recuperó El Bosque. |
| Santa Mónica | Ausente en la nueva selección; Bataclán fue reclasificado como corregimiento. |
| Sector Altos de Santa Isabel | Se conservaron los puntos de Sector Altos de Santa Isabel y Belén. |

**Productos:** `SIMULACION_HANSEN_AHDI_468`, `Centroides_Barrios_AHDI_78_tabla`, `Centroides_Barrios_AHDI_78` y `Centroides_Barrios_AHDI_78_MAGNA`.

## 6. Preparación de los puntos de manzana

A partir de la capa inicial `Puntos_Manzanas_AHDI_1240` se obtuvo un conjunto de 1.189 puntos asociados a los AHDI del conjunto urbano corregido. Se realizó una asignación espacial directa de los puntos a los barrios oficiales, complementando los casos sin intersección con las asociaciones por proximidad previamente establecidas.

Se verificó que no quedaran códigos barriales finales nulos y se obtuvo un resumen preliminar de 44 barrios asociados a los puntos de manzana. La diferencia entre estos 44 barrios y los 78 barrios candidatos responde a que una intersección de polígonos no implica necesariamente la presencia de un punto de manzana en el barrio. La correspondencia de los códigos barriales de los 1.189 puntos con los destinos de Santiago aún debe validarse antes del procesamiento general.

**Productos:** `Puntos_Manzanas_AHDI_1189_urbano`, `Puntos_Manzanas_1189_BarrioOficial` y `Resumen_Barrios_Manzanas_1189`.

## 7. Caracterización de la red vial y configuración del análisis

Se revisó la geodatabase `RoutingColombiaHERE_FGDB_2016_Q4.gdb`, proporcionada por el director. Se comprobó que contiene el Network Dataset `RoutingApplication_2016_Q4_ND` previamente construido, con cobertura nacional, 2.375.146 ejes y 868.394 cruces de red. Su sistema de referencia es WGS 1984 (EPSG:4326).

No se recortó ni reconstruyó la red; se delimitó el análisis mediante los orígenes y destinos de Cali. Se corrigió la organización de las carpetas de la geodatabase para habilitar su uso en Network Analyst, conservando la información original.

Los atributos de costo identificados fueron `Meters`, `Minutes_Car` y `Minutes_Pedestrian`. El evaluador peatonal utiliza la expresión `Meters / 50` en ambos sentidos de los segmentos, equivalente a una velocidad constante de 50 m/min (3 km/h). También se identificó la restricción `Walking`, que prohíbe los segmentos cuyo atributo `RestrictPedestrians` es igual a `Y`.

Dado que la red no dispone de modos de viaje preconfigurados, se definió un modo personalizado en las capas de análisis:

| Parámetro | Configuración piloto |
| --- | --- |
| Modo | `Peatonal_AHDI` |
| Tipo | A pie |
| Impedancia y costo de tiempo | `Minutes_Pedestrian` |
| Costo acumulado de distancia | `Meters` |
| Restricción activa | `Walking` |
| Demás restricciones | Desactivadas |
| Jerarquía vial | Desactivada |
| Cambios de sentido | Todo |
| Tolerancia de búsqueda | 100 m |
| Fuente de localización | `Streets` — Shape |
| Ajustar a la red / reubicación automática | Desactivados |

La tolerancia de 100 m se adoptó como criterio preliminar para la localización de los puntos, no como umbral definitivo de acceso peatonal.

## 8. Pruebas piloto del análisis de acceso

Se seleccionó Alto Nápoles (código 1898) como caso piloto, utilizando los puntos de `Puntos_Manzanas_1189_BarrioOficial` y el centroide original de Santiago en `Centroides_Barrios_AHDI_78_MAGNA`.

### 8.1. Prueba 1A: recorrido peatonal mediante Ruta (1 origen – 1 destino)

Se cargaron una manzana como primera parada y el centroide barrial como segunda parada, utilizando **Add Locations (Agregar ubicaciones)**. Ambos puntos presentaron estado `Aceptar` y se localizaron a 21,613148 m y 7,133166 m de la red, respectivamente.

Se resolvió la ruta con geometría de salida a lo largo de la red y se obtuvo un recorrido visualmente coherente con los segmentos viales del sector.

| Indicador | Resultado |
| --- | ---: |
| Paradas | 2 |
| Recorridos | 1 |
| `Total_Meters` (m) | 312,285653 |
| `Total_Minutes_Pedestrian` (min) | 6,245713 |

**Producto:** `Ruta_Piloto_Alto_Napoles` (subcapas `Paradas` y `Rutas`).

### 8.2. Prueba 1B: matriz de coste origen-destino (1 origen – 1 destino)

Se repitió el análisis mediante **OD Cost Matrix**, conservando los mismos puntos, ubicaciones sobre la red, impedancia, restricciones y tolerancia de búsqueda. No se estableció valor límite ni número máximo de destinos y se acumuló el atributo `Meters`.

| Indicador | Ruta | Matriz OD |
| --- | ---: | ---: |
| Distancia sobre la red (m) | 312,285653 | 312,285653 |
| Tiempo peatonal (min) | 6,245713 | 6,245713 |

Los resultados coincidieron con la precisión mostrada en ArcGIS. La matriz OD representa la relación entre los puntos mediante líneas rectas, pero los costos se calculan sobre la red. Por ello, la distancia del recorrido debe obtenerse de `Total_Meters`, no de `Shape_Length`.

**Producto:** primera ejecución de `Matriz de coste OD`. La evidencia de esta ejecución se conserva en las capturas de pantalla, dado que la capa fue reutilizada en la siguiente prueba.

### 8.3. Prueba 2: matriz OD con múltiples orígenes (28 manzanas – 1 destino)

Se amplió el análisis a las 28 manzanas asociadas a Alto Nápoles, manteniendo el mismo centroide barrial como destino y la configuración peatonal anterior. Se utilizó `COD_DANE` para identificar las manzanas en el campo `Name` de los orígenes.

Las 28 manzanas se localizaron correctamente sobre la red, con distancias de localización entre 4,97 y 32,52 m. Al resolver la matriz se obtuvieron los 28 registros esperados, es decir, todas las manzanas evaluadas presentaron conexión con el destino.

| Indicador | Resultado |
| --- | ---: |
| Orígenes | 28 |
| Destinos | 1 |
| Relaciones OD obtenidas | 28 |
| Proporción de conexiones exitosas | 100 % |
| Distancia mínima sobre la red (m) | 76,40 |
| Distancia máxima sobre la red (m) | 1.282,95 |
| Tiempo mínimo estimado (min) | 1,53 |
| Tiempo máximo estimado (min) | 25,66 |

Se observaron diferencias en el acceso local al centroide barrial entre las manzanas de Alto Nápoles. Estos resultados son preliminares y no representan todavía las condiciones de acceso de todos los AHDI urbanos.

**Producto:** `Matriz de coste OD` (segunda ejecución; nombre propuesto para conservarla: `Matriz_OD_Piloto_Alto_Napoles`), con las subcapas `Orígenes`, `Destinos` y `Líneas`.

## 9. Estado actual, limitaciones y actividades pendientes

Las pruebas piloto permitieron comprobar la viabilidad operativa del análisis peatonal con la red de 2016 para los puntos evaluados y la consistencia entre los costos de Ruta y OD. No se ha ejecutado aún la matriz general.

Las principales limitaciones son la antigüedad de la red vial, la posible ausencia de vías o conexiones peatonales dentro de algunos AHDI, la velocidad constante de caminata y la ausencia de ajustes explícitos por pendiente o calidad de infraestructura peatonal. Las distancias entre los puntos originales y su localización en la red no se incluyen automáticamente en los costos de recorrido. Asimismo, el tiempo peatonal se deriva directamente de la distancia, por lo que ambas variables no constituyen medidas independientes bajo esta configuración.

**Siguiente etapa:**

1. Verificar la correspondencia entre los códigos barriales de las 1.189 manzanas y los 78 centroides candidatos, incluyendo los casos de proximidad y posibles códigos heredados.
2. Definir, junto con el director, el tratamiento de las intersecciones marginales y el alcance de los 50 AHDI de corregimientos. Confirmar también la pertinencia de la tolerancia de 100 m y el supuesto de velocidad peatonal.
3. Ejecutar la matriz OD general, conservando para cada manzana la relación con su centroide barrial correspondiente y no necesariamente con el más cercano. Identificar ubicaciones no localizadas y destinos no alcanzables.
4. Evaluar las áreas de servicio bajo umbrales de tiempo previamente definidos y la cobertura de la red en las zonas de estudio.
5. Integrar los resultados de acceso local con la información de accesibilidad hacia los centros de empleo calculada por Santiago, para su posterior análisis exploratorio espacial.

La correspondencia definitiva manzana–barrio–centroide constituye el principal aspecto pendiente antes de escalar el análisis. Se conservarán las capas de respaldo y la evidencia cartográfica de las pruebas realizadas para garantizar la trazabilidad de las decisiones metodológicas.

# Construcción y validación de la matriz OD general – Accesibilidad peatonal de los AHDI

**Fecha:** 03 de diciembre de 2026  
**Software:** ArcGIS Pro  
**Etapa:** Construcción de matriz origen-destino (OD) y validación de resultados.

## 1. Objetivo

Construir una matriz de coste origen-destino (OD) que permita calcular las distancias y los tiempos de desplazamiento peatonal entre las 1.189 manzanas representadas mediante centroides y los 78 centroides de barrio definidos como destinos.

El propósito es obtener las relaciones de accesibilidad de cada manzana hacia los diferentes destinos, utilizando la red de transporte y el modo de viaje peatonal configurado para el proyecto.

## 2. Preparación de los datos de entrada

Se identificaron y verificaron las capas necesarias para construir la matriz:

**Orígenes:**
- Capa: `Puntos_Manzanas_1189_BarrioOficial`.
- Cantidad: 1.189 puntos.
- Representan los centroides de las manzanas seleccionadas para el análisis.

**Destinos:**
- Capa: `Centroides_Barrios_AHDI_78_MAGNA`.
- Cantidad: 78 puntos.
- Representan los centroides de los barrios definidos como destinos.

**Dataset de red:**
- `RoutingApplication_2016_Q4_ND`.

Se verificó la disponibilidad de los puntos y su correspondencia con la red de transporte.

## 3. Configuración del modo de viaje

Se utilizó el modo de viaje personalizado `Peatonal_AHDI`, configurado sobre el dataset de red.

Los principales parámetros establecidos fueron:

- Tipo de desplazamiento: caminata.
- Impedancia: `Minutes_Pedestrian`.
- Coste de distancia: `Meters`.
- Atributos acumulados: `Meters` y `Minutes_Pedestrian`.
- Geometría de salida: líneas rectas.

La configuración permitió calcular tanto la distancia recorrida sobre la red como el tiempo estimado de desplazamiento peatonal.

**Nota:** La geometría de salida se configuró como líneas rectas para representar las relaciones entre los puntos. Estas líneas no corresponden al trazado real de las calles; los costes de distancia y tiempo sí se calculan sobre la red.

## 4. Incorporación y validación de ubicaciones

Se incorporaron las ubicaciones a las subcapas de orígenes y destinos de la matriz OD.

Durante esta etapa se verificó el campo `Status`, obteniendo el estado `Aceptado` para todas las ubicaciones.

Resultados:

| Elemento | Registros |
|---|---:|
| Orígenes aceptados | 1.189 |
| Destinos aceptados | 78 |

También se revisó el campo `DistanceToNetworkInMeters`, que permite identificar la distancia entre las ubicaciones originales y su correspondiente ubicación ajustada a la red.

Las distancias máximas de ajuste obtenidas fueron:

- Orígenes: 123,29 m.
- Destinos: 175,34 m.

Se comprobó que todas las ubicaciones fueron aceptadas por la red y que las distancias de ajuste se encontraban dentro de la tolerancia de búsqueda establecida.

## 5. Construcción y resolución de la matriz OD

Se creó la capa de análisis de matriz de coste OD denominada:

`Matriz_OD_General_AHDI_1189_78`

Posteriormente, se incorporaron los 1.189 orígenes y los 78 destinos y se ejecutó el proceso de resolución.

El resultado fue de **92.742 relaciones origen-destino**, correspondientes a todas las combinaciones posibles entre los puntos de entrada.

El número esperado de relaciones se calculó mediante:

\[
1.189 \times 78 = 92.742
\]

### 5.1. Revisión de los resultados

Se revisó la subcapa `Líneas`, verificando los campos:

- `OriginID`
- `DestinationID`
- `DestinationRank`
- `Total_Meters`
- `Total_Minutes_Pedestrian`

Se comprobó que los campos de distancia y tiempo peatonal presentaran valores para los registros generados, sin valores nulos.

El campo `Total_Minutes_Car` permaneció nulo, dado que no corresponde al modo de desplazamiento utilizado en esta matriz.

### 5.2. Revisión de valores extremos

Se identificaron y revisaron espacialmente los registros con las distancias mínima y máxima.

**Distancia mínima:**

- Origen: 314.
- Destino: 28.
- `Total_Meters`: 0,327756 m.
- `Total_Minutes_Pedestrian`: 0,006555 min.
- Distancia de ajuste del origen: 19,09 m.
- Distancia de ajuste del destino: 17,78 m.

**Distancia máxima:**

- Origen: 1188.
- Destino: 77.
- `Total_Meters`: 19.187,782275 m.
- `Total_Minutes_Pedestrian`: 383,755645 min.
- Distancia de ajuste del origen: 15,60 m.
- Distancia de ajuste del destino: 66,37 m.

Se verificó la correspondencia espacial de ambos pares y se comprobó que los valores de tiempo y distancia mantienen una relación coherente con el evaluador peatonal configurado.

La relación observada corresponde a una velocidad de cálculo de 50 m/min, equivalente a 3 km/h. Este parámetro queda pendiente de confirmación metodológica con el director de tesis.

## 6. Validación de integridad de la matriz OD

Con el propósito de verificar que todas las relaciones origen-destino estuvieran completas y que no existieran combinaciones duplicadas, se realizaron dos procedimientos adicionales mediante herramientas de geoprocesamiento.

### 6.1. Identificación de pares origen-destino únicos

Se ejecutó la herramienta **Frecuencia (Frequency)** sobre la subcapa `Líneas`, utilizando los campos:

- `OriginID`
- `DestinationID`

Se generó la tabla:

`Frecuencia_Pares_OD`

Resultados:

- Registros generados: 92.742.
- Campo `FREQUENCY`: valor 1 en todos los registros.
- Selección mediante la expresión `FREQUENCY <> 1`: 0 registros seleccionados.

Este resultado permitió comprobar que no existen pares origen-destino duplicados.

### 6.2. Verificación de destinos asociados por origen

Posteriormente, se ejecutó la herramienta **Estadísticas de resumen (Summary Statistics)** sobre `Frecuencia_Pares_OD`.

Parámetros utilizados:

- Campo de caso: `OriginID`.
- Campo de estadísticas: `DestinationID`.
- Estadística: `COUNT`.

Se generó la tabla:

`Conteo_Destinos_por_Origen`

Resultados:

- Registros generados: 1.189.
- Cada origen presentó 78 destinos asociados.
- Campo `COUNT_DestinationID`: 78 para todos los registros.
- Selección mediante la expresión `COUNT_DestinationID <> 78`: 0 registros seleccionados.

Con esta comprobación se confirmó que todos los orígenes tienen asociadas las 78 alternativas de destino.

### 6.3. Resultado de la validación

| Indicador | Resultado |
|---|---:|
| Orígenes | 1.189 |
| Destinos | 78 |
| Relaciones origen-destino | 92.742 |
| Pares duplicados | 0 |
| Orígenes con cantidad diferente de 78 destinos | 0 |
| Destinos asociados por origen | 78 |

Se verificó la correspondencia matemática:

\[
1.189 \times 78 = 92.742
\]

Por lo tanto, la matriz presenta integridad combinatoria: todos los orígenes tienen asociadas las 78 alternativas de destino y no se identificaron pares duplicados.

## 7. Productos generados

Como resultado del procedimiento se obtuvieron:

1. `Matriz_OD_General_AHDI_1189_78`: capa de análisis de matriz OD, con sus subcapas de orígenes, destinos y líneas.
2. `Frecuencia_Pares_OD`: tabla de verificación de unicidad de las relaciones origen-destino.
3. `Conteo_Destinos_por_Origen`: tabla de verificación de la cantidad de destinos asociados a cada origen.

## 8. Estado actual y actividades pendientes

La construcción y validación de la matriz OD general se encuentra completada desde el punto de vista de la generación de relaciones y su integridad combinatoria.

Quedan pendientes de revisión y aprobación con el director de tesis los siguientes aspectos:

1. Confirmar la velocidad de desplazamiento peatonal utilizada en el evaluador de tiempo, considerando el intervalo metodológico de 3–4 km/h y las condiciones topográficas del área de estudio.
2. Validar la pertinencia de los resultados extremos de distancia y tiempo.
3. Confirmar que los 78 centroides de barrio constituyen el conjunto definitivo de destinos.
4. Definir el procedimiento posterior para utilizar las distancias y los tiempos obtenidos en el análisis de accesibilidad.

**Estado:** Matriz OD general construida, resuelta y validada en cuanto a integridad de las relaciones origen-destino. Pendiente de revisión metodológica con el director de tesis para continuar con las siguientes etapas del análisis.
