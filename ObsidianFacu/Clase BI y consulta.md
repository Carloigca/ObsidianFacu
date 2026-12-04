#clase 

---
## Clase BI, modelo estrella y data Warehouse
Warehouse es una BD. Las BD siguen las formas normales, evitan redundancia, anomalías, generar inconsistencias. Tiene una estructura prearmada, diseñada y ordenada. Un formato. 
DataLake: Se guarda todo en el formato que venga, y ahí se comienza a buscar información. 

Buscan mostrar el nivel mas bajo de información de la forma más eficiente. Siempre se quiere ver datos agrupados (cantidades totales, límites, etc)
No tengo el nivel más bajo de la información, sino el más bajo necesario para calcular y mostrar la información (No se tiene el registro de cada venta(dato), sino que se tiene un registro con el resultado de hacer un cálculo con todas las ventas)
Se llama modelo estrella xq tiene distintos elementos:
- Dimensiones. Define desde qué perspectiva se calcula una métrica. Por ejemplo un rango de fechas, o sino tmb un tipo de producto. Son filtros (no planos xq tienen jerarquías) que se aplican de forma automática. 
- Jerarquías. Son un nivel más agrupado para ver un producto. Ordenando los niveles de la jerarquía, tenemos producto, sub-categoría, categoría. 
  Podemos hacer drilldown(bajar un nivel) o rollup(subir un nivel) para ver detalles de cada categoría. 
- Medidas/Métricas. KPI. Son las métricas q queremos evaluar, el resultado final (?) 

Todas las dimensiones con sus jerarquías apuntan a  las métricas/medidas. De ahí la ==forma de estrella== (?)

La ==fuente de información== del data warehouse es el conjunto de fuentes de datos (Que puede ser una BD transaccional común). Pueden ser distintos archivos, distintas DB, etc. 
ETL = Proceso de Transformación y Carga del DataWarehouse. 
Al igual que con las BD, se deben hacer backups de los DW. 
Arquitectónicamente tenemos distintos niveles:
- Primero las bases de datos transaccionales y/o archivos que son las fuentes
- Staging: Es una copia de la BD original, con el mismo formato, pero no se copia todo, sino que copia desde un timestamp(fecha) en adelante. Se copia sin gastar tiempo, y se trabaja con esa copia. Se registran los cambios en las fuentes, q deben ser llevados al DW (DataWarehouse). 
- El ETL: donde se hace la transformación de los datos
- DW (Data Warehouse) 


---
### Tarea
HACER EL VIDEO DEL SISTEMA

No es necesario usar la capa Staging.
Podemos crear un rol nuevo o asignar todo al Admin. todos los calculos y limpieza de datos se tienen q hacer en ETL, por si se quiere migrar a otra plataforma. Eso garantiza q exista la metrica en la capa de visualización cuando se hacen cambios. 
Tenemos q hacer una carga de datos generales, para q los gráficos tengan sentido general. Los podemos agregar mediante transacciones o como sea
Tenemos q hacer el diseño del modelo estralla, pasarlo al DW, pasatlo al ETL.
Nosotros decidimos qué métricas queremos mostrar. 

Modelo fisico: el DW
Modelo logico: 
Visualización: la armamos sobre la visualización

La idea es q en la defensa, vendamos los 3 modelos, la visualización principalmente.
Oracle, Apache, Google, tienen sus propias librerías. 
Tenemos el DW como una base Postgre, y powerBI puede usar esa misma base, Mati dijo que se puede. Hay dos opciones:
- Se pueden copiar todos los datos en PowerBI
- Hacer una conexión

Al entrar en PowerBI vamos a poder cargar el PowerBI.
ObtenerDatos>Excel,CSV,etc

Tenemos distintas vistas: Vista de visualización, de datos, y de la tabla de métricas(o tabla de hechos). 
Podemos arrastrar las medidas ya hechas para dentro de la visualización. Dentro de la visualización, podemos meter estilos (cambiar tamaños, colores, etc)
A las visualizaciones podemos agregarles filtros (efectos, segmentos, etc)