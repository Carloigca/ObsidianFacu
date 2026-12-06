### **1. HAVING vs. WHERE**

#### **¿Cómo y cuándo se usan?**

- **`WHERE`**: Se utiliza para **filtrar filas o tuplas individuales** antes de que se realice cualquier tipo de agrupación o cálculo resumen. Se aplica sobre las condiciones directas de las columnas de las tablas.
- **`HAVING`**: Se utiliza para **filtrar grupos de filas** resultantes después de haber aplicado una cláusula `GROUP BY`. Se emplea cuando la condición de descarte depende de un cálculo colectivo o resumen (por ejemplo, mostrar solo aquellos doctores que atienden a más de cinco pacientes).

#### **Diferencias principales**

1. **Momento de ejecución en el motor:**  
    En el orden lógico de procesamiento de una consulta SQL:
    - **`WHERE`** se evalúa en el paso 2 (justo después del `FROM`), descartando las filas que no cumplen el criterio.
    - **`HAVING`** se evalúa en el paso 5 (después del `GROUP BY` y del cálculo de las funciones de agregación), descartando grupos completos.
2. **Uso de Funciones de Agregación:**
    - **No se pueden usar funciones de agregación en la cláusula `WHERE`** (es un error común escribir `WHERE COUNT(*) > 1`).
    - En la cláusula **`HAVING` sí es obligatorio o habitual usarlas** para condicionar los grupos (por ejemplo, `HAVING COUNT(id_ejemplo) > 1`).
3. **Propósito:**
    - `WHERE` filtra registros base.
    - `HAVING` filtra métricas consolidadas por grupo.

---

### **2. GROUP BY vs. ORDER BY**

#### **¿Cómo y cuándo se usan?**

- **`GROUP BY`**: Se utiliza para **agrupar y consolidar filas que comparten valores comunes** en uno o más atributos. Su principal escenario de uso es cuando se necesita calcular métricas o totales parciales por cada categoría o entidad (por ejemplo, agrupar las citas por cada `patient_id` para obtener el total de visitas de cada uno).
- **`ORDER BY`**: Se utiliza para **ordenar la presentación final de los resultados** de la consulta. Permite ordenar por una o más columnas en sentido ascendente (`ASC`, por defecto) o descendente (`DESC`). **Debe ser la última cláusula de la sentencia `SELECT`**.

#### **Diferencias principales**

- **Cantidad de tuplas resultantes:**
    - `GROUP BY` **reduce la cantidad de filas**, ya que colapsa múltiples registros en una única fila representativa por cada grupo.
    - `ORDER BY` **no altera ni reduce las filas**, simplemente cambia el orden visual en el que se presentan al usuario.
- **Impacto en las columnas proyectadas:**
    - En `GROUP BY` existe una regla estricta: **las columnas que aparecen en el `SELECT` deben figurar en la cláusula `GROUP BY`**, salvo que se encuentren dentro de una función de agregación.
    - En `ORDER BY` puedes ordenar por cualquier campo del resultado sin restringir el resto de las columnas.
- **Ubicación en el ciclo de ejecución:**  
    `GROUP BY` se procesa tempranamente para armar los lotes de datos y aplicar funciones de grupo, mientras que `ORDER BY` es el **último paso de ejecución** de toda la consulta.

---

### **3. JOIN vs. INNER JOIN**

#### **¿Cómo y cuándo se usan?**

Ambas opciones forman parte de las sentencias para **obtener datos a partir del cruce de dos o más tablas**:

- **`JOIN` (Cartesiano):**  
    En el material de la cátedra se explica que la cláusula **`JOIN` a secas (sin condición de enlace) realiza un producto cartesiano** entre las dos tablas, combinando cada tupla de la primera tabla con todas las tuplas de la segunda. Sintácticamente es equivalente a separar las dos tablas con una **coma (`,`) en la cláusula `FROM`** sin `WHERE`:
    
    ```
    SELECT * FROM tabla1 JOIN tabla2;
    -- Equivale a:
    SELECT * FROM tabla1, tabla2;
    ```
    
- **`INNER JOIN` (Natural / Con condición):**  
    Se utiliza para realizar una combinación estricta donde **solo se conservan aquellas tuplas que tienen correspondencia exacta en ambas tablas** bajo una condición de vinculación. Sintácticamente se escribe con la cláusula explícita **`ON`** indicando las claves de enlace:
    
    ```
    SELECT *
    FROM tabla1 INNER JOIN tabla2
    ON tabla1.id_ejemplo = tabla2.id_ejemplo;
    ```
    
    En la cátedra se destaca que esto también se puede expresar mediante el producto cartesiano tradicional con una coma en el `FROM`, trasladando la igualdad al `WHERE`:
    
    ```
    SELECT *
    FROM tabla1, tabla2
    WHERE tabla1.id_ejemplo = tabla2.id_ejemplo;
    ```
    

#### **Diferencias principales**

- **`JOIN` sin condición:** Genera un producto cartesiano que multiplica la cantidad de registros de ambas tablas, produciendo tuplas desvinculadas.
- **`INNER JOIN ... ON`:** Actúa como una intersección lógica filtrada; descarta las tuplas que no coinciden en ambos extremos y mantiene únicamente los pares verdaderamente relacionados. _(A diferencia de `LEFT JOIN` o `RIGHT JOIN`, donde además se agregan las filas sin correspondencia de la tabla izquierda o derecha completadas con valores nulos)_.

---

### **4. Funciones de Agregación**

#### **¿Qué son y cómo se usan?**

Las funciones de agregación (o funciones de grupo) toman un conjunto de valores de una columna en múltiples filas y **retornan un único valor resumen escalar**. Suelen utilizarse directamente en el `SELECT` acompañando al `GROUP BY` o sobre la totalidad de la tabla si no hay agrupamiento.

#### **Las 5 funciones principales según tus fuentes:**

1. **`COUNT()`**: Cuenta la **cantidad de tuplas resultantes** o registros que cumplen una condición.
    - _Ejemplo:_ `COUNT(patient_id)` para saber cuántas citas se registraron.
2. **`SUM()`**: Se aplica exclusivamente sobre atributos numéricos y **realiza la suma matemática** de todos los valores del grupo.
    - _Ejemplo:_ calcular el monto total recaudado por servicios o facturas.
3. **`AVG()`**: Se aplica sobre atributos numéricos y **retorna el promedio** de la cuenta de los valores.
    - _Ejemplo:_ determinar la tarifa media o el promedio de edad.
4. **`MIN()`**: Retorna el **elemento más chico** dentro de las tuplas para ese atributo.
    - _Ejemplo:_ encontrar la fecha de ingreso más antigua o el precio mínimo.
5. **`MAX()`**: Retorna el **elemento más grande** dentro de las tuplas para ese atributo.
    - _Ejemplo:_ obtener el salario más alto o la última cita médica registrada.

---

### **Resumen: Orden de ejecución de una consulta completa**

Para visualizar cómo interactúan todos estos elementos juntos, la cátedra define el siguiente **orden de ejecución paso a paso**:

1. **`FROM`**: Se toma la fuente de datos (y se resuelven los `JOIN`s).
2. **`WHERE`**: Se excluyen las filas individuales que no cumplen la condición.
3. **`GROUP BY`**: Se arman los grupos de acuerdo a las columnas indicadas.
4. **`SELECT`**: Se calculan las funciones de agregación para cada grupo formado.
5. **`HAVING`**: Se excluyen los grupos que no cumplen la condición de agregación.
6. **`ORDER BY`**: Se ordenan los resultados finales para su visualización.

---

💡 Si querés, podemos armar una consulta de ejemplo que integre todas estas cláusulas a la vez (con un `INNER JOIN`, un `GROUP BY`, una condición de `HAVING` y un `ORDER BY`) sobre el esquema del hospital del TP4.