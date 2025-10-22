
#  Actividad de Evaluación: Funciones SQL

**Alumno:** Uriel Bernabe Flores  
**Materia:** Base de Datos  
**Fecha:** 09 de octubre de 2025  
**Matricula** 22300205  
**Profesor Asignado** Jose Luis Herrera Gallardo


---

## Objetivo

El alumno elaborará un documento que muestre el uso teórico y práctico de las principales **funciones SQL** en **SQL Server**, incluyendo:
- Funciones de cadenas  
- Funciones de fechas  
- Control de valores nulos  
- Uso de `MERGE`  
- Uso de `CASE`  

---

## 1. Funciones de Cadenas

### Explicación Teórica
Las **funciones de cadenas** permiten manipular y transformar valores de texto. Son muy útiles para limpiar, unir o extraer información específica dentro de un `VARCHAR` o `CHAR`.

###  Sintaxis General
```sql
SELECT FUNCION_CADENA(expresión, parámetros_opcionales);
````

### Ejemplo Práctico

```sql
SELECT 
    UPPER('sql server') AS Mayusculas,
    LOWER('BASE DE DATOS') AS Minusculas,
    LEN('Hola Mundo') AS Longitud,
    SUBSTRING('BaseDeDatos', 5, 2) AS Subcadena,
    CONCAT('Hola', ' ', 'SQL') AS Concatenacion;
```

###  Resultado

| Mayusculas | Minusculas    | Longitud | Subcadena | Concatenacion |
| ---------- | ------------- | -------- | --------- | ------------- |
| SQL SERVER | base de datos | 10       | De        | Hola SQL      |

---

##  2. Funciones de Fechas

###  Explicación Teórica

Estas funciones se usan para obtener, calcular o formatear valores de tipo **DATE** , **DATETIME** o **SMALLDATETIME**.

###  Sintaxis General

```sql
SELECT FUNCION_FECHA(fecha, parámetro);
```

### Ejemplo Práctico

```sql
SELECT 
    GETDATE() AS FechaActual,
    YEAR(GETDATE()) AS Año,
    MONTH(GETDATE()) AS Mes,
    DAY(GETDATE()) AS Dia,
    DATEADD(DAY, 10, GETDATE()) AS FechaMas10Dias;
```

### Resultado

| FechaActual         | Año  | Mes | Dia | FechaMas10Dias      |
| ------------------- | ---- | --- | --- | ------------------- |
| 2025-10-09 17:00:00 | 2025 | 10  | 09  | 2025-10-19 17:00:00 |

---

## 3. Control de Valores Nulos

### Explicación Teórica

Los valores `NULL` representan la **ausencia de datos**. SQL ofrece funciones para tratarlos, como `ISNULL()` o `COALESCE()`.

### Sintaxis General

```sql
SELECT ISNULL(campo, valor_por_defecto);
SELECT COALESCE(valor1, valor2, valor3);
```

###  Ejemplo Práctico

```sql
CREATE TABLE Clientes (
    ID INT,
    Nombre VARCHAR(50),
    Correo VARCHAR(50)
);

INSERT INTO Clientes VALUES 
(1, 'Ana', 'ana@mail.com'),
(2, 'Luis', NULL),
(3, 'Carlos', NULL);

SELECT 
    Nombre,
    ISNULL(Correo, 'Sin correo registrado') AS Correo
FROM Clientes;
```

###  Resultado

| Nombre | Correo                              |
| ------ | ----------------------------------- |
| Ana    | [ana@mail.com](mailto:ana@mail.com) |
| Luis   | Sin correo registrado               |
| Carlos | Sin correo registrado               |

---

##  4. Uso de `MERGE`

### Explicación Teórica

La instrucción `MERGE` combina las operaciones `INSERT`, `UPDATE` y `DELETE` en una sola sentencia. Se usa para **sincronizar datos entre tablas**.

###  Sintaxis General

```sql
MERGE tabla_destino AS T
USING tabla_origen AS S
ON (T.id = S.id)
WHEN MATCHED THEN
    UPDATE SET T.columna = S.columna
WHEN NOT MATCHED THEN
    INSERT (columna) VALUES (S.columna);
```

###  Ejemplo Práctico

```sql
CREATE TABLE Productos (
    ID INT PRIMARY KEY,
    Nombre VARCHAR(50),
    Precio DECIMAL(10,2)
);

CREATE TABLE ProductosNuevos (
    ID INT,
    Nombre VARCHAR(50),
    Precio DECIMAL(10,2)
);

MERGE Productos AS P
USING ProductosNuevos AS N
ON (P.ID = N.ID)
WHEN MATCHED THEN
    UPDATE SET P.Precio = N.Precio
WHEN NOT MATCHED THEN
    INSERT (ID, Nombre, Precio)
    VALUES (N.ID, N.Nombre, N.Precio);
```

###  Resultado

| Acción      | Producto | Precio |
| ----------- | -------- | ------ |
| Actualizado | Teclado  | 450.00 |
| Insertado   | Mouse    | 250.00 |

---

##  5. Uso de `CASE`

###  Explicación Teórica

El comando `CASE` permite crear condiciones lógicas dentro de una consulta SQL. Es similar a un **if-else**.

###  Sintaxis General

```sql
SELECT 
    CASE 
        WHEN condición THEN resultado
        ELSE valor_por_defecto
    END AS alias;
```

###  Ejemplo Práctico

```sql
SELECT 
    Nombre,
    Precio,
    CASE 
        WHEN Precio >= 1000 THEN 'Caro'
        WHEN Precio BETWEEN 500 AND 999 THEN 'Medio'
        ELSE 'Barato'
    END AS Categoria
FROM Productos;
```

###  Resultado

| Nombre  | Precio | Categoria |
| ------- | ------ | --------- |
| Laptop  | 15000  | Caro      |
| Teclado | 450    | Barato    |
| Mouse   | 250    | Barato    |

---

##  Conclusión

Las funciones SQL permiten **automatizar cálculos, formatear resultados y manejar datos complejos** de manera eficiente.
Dominar funciones como las de **cadena, fecha, nulos, MERGE y CASE** mejora significativamente la capacidad para construir consultas profesionales y optimizadas.


