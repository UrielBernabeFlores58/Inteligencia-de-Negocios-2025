# Topicos SQL

 ```sql
-- BUSCA SI EXISTE LA BASE DE DATOS, SI NO LA CREA
IF NOT EXISTS (SELECT name FROM sys.databases WHERE name = N'miniBD')
BEGIN
	CREATE DATABASE miniBD
	COLLATE Latin1_General_100_CI_AS_SC_UTF8;
END
GO

USE miniBD;
GO

-- CREACION DE TABLAS
IF OBJECT_ID ('cliente', 'U') IS NOT NULL DROP TABLE cliente;
CREATE TABLE cliente(
	IdCliente INT NOT NULL, 
	NombreCliente NVARCHAR(200),
	Edad INT, 
	Ciudad NVARCHAR(200),
	CONSTRAINT pk_cliente
	PRIMARY KEY (idcliente)
);
GO

IF OBJECT_ID ('producto', 'U') IS NOT NULL DROP TABLE producto;
CREATE TABLE producto(
	Idproducto INT PRIMARY KEY,
	NombreProducto NVARCHAR(200),
	Categoria NVARCHAR(200),
	Precio DECIMAL(12,2)
);
GO

SELECT * FROM cliente

-- INSERCCION DE REGISTROS --

INSERT INTO cliente 
VALUES(1, 'Ana Torres', 25, 'Ciudad de M�xico');

INSERT INTO cliente(IdCliente, NombreCliente, Edad, Ciudad)
VALUES(2, 'Luis Perez', 34, 'Guadalajara');

INSERT INTO cliente (IdCliente, Edad, NombreCliente, Ciudad)
VALUES (3, 29, 'Soyla Vaca', NULL);

INSERT INTO cliente(IdCliente, NombreCliente, Edad)
VALUES (4, 'Natacha', 41);

INSERT INTO cliente(IdCliente, NombreCliente, Edad, Ciudad)
VALUES (5, 'Sofia Lopez', 19, 'Chapulguacan'),
	   (6, 'Laura Hernandez', 38, NULL),
	   (7, 'Victor Trujillo', 25, 'Zacualtipan');

GO

CREATE OR ALTER PROCEDURE sp_add_customer
	@id INT,
	@nombre NVARCHAR(100),
	@edad INT,
	@ciudad NVARCHAR(100)
AS 
BEGIN
	INSERT INTO cliente(IdCliente, NombreCliente, Edad, Ciudad)
	VALUES(@id, @nombre, @edad, @ciudad);
END;
GO

EXEC sp_add_customer 8,'Carlos Ruiz', 41, 'Monterrey';
EXEC sp_add_customer 9,'Jose Angel Perez', 74, 'Salte si Puedes';

SELECT COUNT(*) AS [Numero de Clientes] FROM cliente;

-- Mostrar todos los clientes ordenados por edad de menor a mayor
SELECT UPPER (NombreCliente) AS [Cliente], 
Edad, 
UPPER(Ciudad) AS Ciudad
FROM cliente ORDER BY Edad DESC;

-- Listar los clientes que viven en Guadalajara
SELECT UPPER (NombreCliente) AS [Cliente], 
Edad, 
UPPER(Ciudad) AS Ciudad
FROM cliente
WHERE Ciudad = 'Guadalajara'

-- Listar los clientes con una edad mayor o igual a 30
SELECT UPPER (NombreCliente) AS [Cliente], 
Edad, 
UPPER(Ciudad) AS Ciudad
FROM cliente
WHERE Edad >= 30;

-- Listar los clientes cuya ciudad sea nula
SELECT UPPER (NombreCliente) AS [Cliente], 
Edad, 
UPPER(Ciudad) AS Ciudad
FROM cliente 
WHERE Ciudad IS NULL

-- Remplazar en la consulta las ciudades nulas por la palabra 
-- DESCONOCIDA sin modificar los datos originales
SELECT UPPER (NombreCliente) AS [Cliente], 
Edad, 
ISNULL(UPPER (Ciudad), 'DESCONOCIDO') AS [Ciudad]
FROM cliente;

-- Selecciona los clientes que tengan edad entre 20 y 35
-- y que vivan en Puebla o Monterrey
SELECT UPPER (NombreCliente) AS [Cliente], 
Edad, 
UPPER(Ciudad) AS Ciudad
FROM cliente
WHERE Edad BETWEEN 20 AND 35 
AND Ciudad IN ('Guadalajara','Chapulguacan');

/*
=================== ACTUALIZACION DE DATOS ========================
*/

SELECT * FROM cliente

UPDATE cliente
SET Ciudad = 'Xochitlan'
WHERE IdCliente = 5;

UPDATE cliente
SET Ciudad = 'Sin Ciudad'
WHERE Ciudad IS NULL;

UPDATE cliente 
SET Edad = 30
WHERE IdCliente BETWEEN 3 AND 6;

UPDATE cliente
SET Ciudad = 'Metropoli'
WHERE Ciudad IN ('Ciudad de M�xico', 'Guadalajara', 'Monterrey');

UPDATE cliente
SET NombreCliente = 'Juan Perez',
	Edad = 27,
	Ciudad = 'Ciudad Gotica'
WHERE IdCliente = 2;

-- DONDE EL NOMBRE EMPIECE CON 'A'
UPDATE cliente
SET NombreCliente = 'Cliente Premium'
WHERE NombreCliente LIKE 'A%';

-- DONDE EL NOMBRE TENGA 'er' --
UPDATE cliente 
SET NombreCliente = 'Silver Customer'
WHERE NombreCliente LIKE '%er%';

UPDATE cliente
SET Edad = (Edad * 2)
WHERE Edad >= 30 AND Ciudad = 'Metropoli';

/*
=================== ELIMINAR DATOS ========================
*/

SELECT * FROM cliente

DELETE FROM cliente
WHERE Edad BETWEEN 25 AND 30;

-- ELIMINA DONDE EL NOMBRE TERMINE CON 'r' --
DELETE cliente
WHERE NombreCliente LIKE '%r';

DELETE FROM cliente;

-- ELIMINA TODOS LOS REGISTRO SOLO SI LA TABLA NO TIENE RELACION CON OTRA --
TRUNCATE TABLE cliente;
GO
/*
=================== STORE PROCEDURES DE UPDATE, DELETE Y SELECT ========================
*/

-- MODIFICA LOS DATOS POR ID
CREATE OR ALTER PROCEDURE sp_update_customers
	@id INT,
	@nombre NVARCHAR(100),
	@edad INT,
	@ciudad NVARCHAR(100)
AS
BEGIN
	UPDATE cliente 
	SET NombreCliente = @nombre,
		Edad = @edad,
		Ciudad = @ciudad
	WHERE IdCliente = @id;
END;
GO

EXEC sp_update_customers 
7, 'Benito Kano', 24, 'Lima los Pies'

EXEC sp_update_customers 
@ciudad = 'Martinez de la Torre', 
@edad = 56, @id = 3, 
@nombre = 'Toribio Trompudo';


-- EJERCICIO COMPLETO DONDE SE PUEDA INSERTAR DATOS EN UNA TABLA
-- PRINCIPAL (encabezado) Y UNA TABNLA DETALLE UTILIZANDO UN SP

-- TABLA PRINCIPAL
CREATE TABLE Ventas(
	IdVenta INT IDENTITY(1,1) PRIMARY KEY,
	FechaVenta DATETIME NOT NULL DEFAULT GETDATE(),
	Cliente NVARCHAR(100) NOT NULL,
	Total DECIMAL(10,2) NULL
);
GO

-- TABLA DETALLE
CREATE TABLE DetalleVenta(
	IdDetalle INT IDENTITY(1,1) PRIMARY KEY,
	IdVenta INT NOT NULL,
	Producto NVARCHAR(100) NOT NULL,
	Cantidad INT NOT NULL,
	Precio DECIMAL(10,2) NOT NULL,
	CONSTRAINT pk_detalle_venta
	FOREIGN KEY (IdVenta)
	REFERENCES Ventas(IdVenta)
);
GO

-- CREAR UN TIPO DE TABLE (TABLE TYPE)
-- Este tipo de table servira como estructurea para enviar los 
-- detalles al sp

CREATE TYPE TipoDetalleVentas AS TABLE(
	Producto NVARCHAR(100),
	Cantidad INT,
	Precio DECIMAL(10,2)
);
GO

-- CEAR EL STORE PROCEDURE

-- EL SP INSERTARA EL ENCABEZADO Y LUEGO TODOS LOS DETALLES UTILIZANDO EN TIPO DE TABLA TYPE

CREATE OR ALTER PROCEDURE InsertarVentaConDetalle
	@Cliente NVARCHAR(100),
	@Detalles TipoDetalleVentas READONLY
AS 
BEGIN 
	SET NOCOUNT ON;

	DECLARE @IdVenta INT;

	BEGIN TRY
		BEGIN TRANSACTION;
		-- Insertar en la tabla decimal 
		INSERT INTO Ventas(Cliente)
		VALUES(@Cliente);

		-- Obtener el ID recien generado
		SET @IdVenta = SCOPE_IDENTITY();

		-- Insertar los detalles(tabla detalles)
		INSERT INTO DetalleVenta(IdVenta, Producto, Cantidad, Precio)
		SELECT @IdVenta, producto, cantidad, precio 
		FROM @Detalles

		-- Calcular el total de venta 
		UPDATE Ventas
		SET Total = (SELECT SUM(Cantidad * Precio) FROM @Detalles)
		WHERE IdVenta = @IdVenta;

		COMMIT TRANSACTION;
END TRY
BEGIN CATCH
	ROLLBACK TRANSACTION
	THROW;
END CATCH
END;
GO

-- Ejecutar el SP con datos de prueba

-- Declarar una variable tipo tabla
DECLARE @MisDetalles AS TipoDetalleVentas

-- Insertar productos en el Type Table
INSERT INTO @MisDetalles(Producto, Cantidad, Precio)
VALUES
('Laptop', 1, 15000),
('Mouse', 2, 300),
('Teclado', 1, 500),
('Pantalla', 5, 4500);

-- Ejecutar el SP
EXEC InsertarVentaConDetalle @Cliente = 'Uriel Edgar', @Detalles=@MisDetalles
GO

SELECT * FROM Ventas;
SELECT * FROM DetalleVenta;
 ```

## Funciones Integradas
 
 | Función                               | Descripción                          Ejemplo                                            |
| ------------------------------------- | ------------------------------------------------ | -------------------------------------------------- |
| `LEN(cadena)`                         | Longitud del texto (sin contar espacios finales) | `LEN('SQL Server ') → 10`                          |
| `LTRIM(cadena)`                       | Elimina espacios a la izquierda                  | `'  Hola' → 'Hola'`                                |
| `RTRIM(cadena)`                       | Elimina espacios a la derecha                    | `'Hola  ' → 'Hola'`                                |
| `LOWER(cadena)`                       | Convierte a minúsculas                           | `'HOLA' → 'hola'`                                  |
| `UPPER(cadena)`                       | Convierte a mayúsculas                           | `'hola' → 'HOLA'`                                  |
| `SUBSTRING(cadena, inicio, longitud)` | Extrae una parte del texto                       | `SUBSTRING('SQLServer', 4, 6) → 'Server'`          |
| `LEFT(cadena, n)`                     | Devuelve los primeros *n* caracteres             | `LEFT('SQLServer', 3) → 'SQL'`                     |
| `RIGHT(cadena, n)`                    | Devuelve los últimos *n* caracteres              | `RIGHT('SQLServer', 6) → 'Server'`                 |
| `CHARINDEX(subcadena, cadena)`        | Devuelve la posición de una subcadena            | `CHARINDEX('S', 'SQL Server') → 1`                 |
| `REPLACE(cadena, buscar, reemplazo)`  | Reemplaza texto                                  | `REPLACE('SQL 2022', '2022', '2025') → 'SQL 2025'` |
| `REVERSE(cadena)`                     | Invierte el texto                                | `REVERSE('SQL') → 'LQS'`                           |
| `CONCAT(val1, val2, ...)`             | Une varios valores en una sola cadena            | `CONCAT('Cliente ', Nombre)`                       |
| `CONCAT_WS(sep, val1, val2, ...)`     | Une valores con un separador                     | `CONCAT_WS('-', 'MX', '001') → 'MX-001'`           |
 
## Funciones de Fecha
| Función                               | Descripción                        |
| ------------------------------------- | ---------------------------------- |
| `GETDATE()`                           | Devuelve la fecha y hora actual    |
| `DATEADD(intervalo, cantidad, fecha)` | Suma o resta unidades de tiempo    |
| `DATEDIFF(intervalo, fecha1, fecha2)` | Calcula la diferencia entre fechas |

```sql
-- Funciones de Fecha

USE NORTHWND

GO
SELECT 
	OrderDate, 
	GETDATE(),
	DATEADD(DAY,10,OrderDate) AS [FechaMas10Dias],
	DATEPART(QUARTER,OrderDate) AS [Trimestre],
	DATENAME(MONTH, OrderDate) AS [MesConNombre],
	DATEPART(MONTH, OrderDate) AS [MesConNumero],
	DATENAME(WEEKDAY,OrderDate) AS [NombreDIA],
	DATEDIFF(DAY,OrderDate,GETDATE()) AS [DiasTranscurridos],
	DATEDIFF(YEAR,OrderDate,GETDATE()) AS [A♫osTranscurridos],
	DATEDIFF(YEAR,'2004-06-17',GETDATE()) AS [EdadPEPE]
FROM Orders
```

## Manejo de valores Nulos
| Función                                 | Descripción                                 | Ejemplo                                                     |
| --------------------------------------- | ------------------------------------------- | ----------------------------------------------------------- |
| `ISNULL(expresión, valor)`              | Reemplaza `NULL` por un valor definido.     | `SELECT ISNULL(phone, 'Sin teléfono');`                     |
| `COALESCE(expresión1, expresión2, ...)` | Devuelve el primer valor no nulo.           | `SELECT COALESCE(email, secondary_email, 'No disponible');` |
| `NULLIF(expresión1, expresión2)`        | Devuelve `NULL` si los valores son iguales. | `SELECT NULLIF(salary, 0);`


```sql
-- Manejo de valores Nulos

USE miniBD

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName NVARCHAR(50),
    LastName NVARCHAR(50),
    Email NVARCHAR(100),
    SecondaryEmail NVARCHAR(100),
    Phone NVARCHAR(20),
    Salary DECIMAL(10,2),
    Bonus DECIMAL(10,2)
);

INSERT INTO Employees (EmployeeID, FirstName, LastName, Email, SecondaryEmail, Phone, Salary, Bonus)
VALUES (1, 'Ana', 'Lopez', 'ana.lopez@empresa.com',NULL,'555-2345', 12000, 100),
       (2, 'Carlos', 'Ramirez', NULL, 'c.ramirez@empresa.com', NULL, 9500, NULL),
       (3, 'Laura', 'Gomez', NULL, NULL, '555-8900', 0, 500),
       (4, 'Jorge', 'Diaz', 'jorge.diaz@empresa.com', NULL, NULL, 15000, 0);

-- Ejecucion 1 - ISNULL

--Mostrar el nombre completo del empleado junto con su numero de telefono.
--sino tiene telefono, mostrar el texto 'No disponible'

SELECT 
	CONCAT(FirstName,' ',LastName) AS [FullName],
	ISNULL(Phone,'No disponible')
FROM Employees;

-- Ejercicio 2 . Mostrar el nombre del empleado y su correo de contacto
SELECT CONCAT(FirstName, ' ', LastName) AS [Nombre Completo], 
email, 
secondaryEmail,
COALESCE(email, secondaryEmail, 'Sin Correo') AS [Correo Contacto]
from Employees

-- Ejercicio 3. NULLIF
-- Mostrar el nombre del empleado, su salario y el resultado de 
-- NULLIF(salary, 0) para detectar quien tiene salario cero 

SELECT CONCAT(FirstName, ' ', LastName) AS [Nombre Completo],
	Salary, 
	NULLIF(Salary, 0) AS [Salario Evaluable]
FROM Employees;

-- Evita error de division por cero
SELECT FirstName, 
Bonus,
(Bonus/NULLIF(Salary, 0)) AS [Bonus Salario]
FROM Employees;
```

## Expresiones Condicionales Case

Permite crear condiciones dentro de una consulta

Sintaxis:

```sql
CASE  
	WHEN Conducion1 THEn resultado1  
	WHEN Conducion2 THEn resultado2  
	ELSE resultado_por_defecto
END
```

```sql
-- Ejercicio 3. NULLIF
-- Mostrar el nombre del empleado, su salario y el resultado de 
-- NULLIF(salary, 0) para detectar quien tiene salario cero 

SELECT CONCAT(FirstName, ' ', LastName) AS [Nombre Completo],
	Salary, 
	NULLIF(Salary, 0) AS [Salario Evaluable]
FROM Employees;

-- Evita error de division por cero
SELECT FirstName, 
Bonus,
(Bonus/NULLIF(Salary, 0)) AS [Bonus Salario]
FROM Employees;

SELECT UPPER(CONCAT(FirstName, ' ', LastName)) AS [FULLNAME],
	ROUND(Salary, 2) AS [SALARIO],
	CASE 
		WHEN ROUND(Salary,2) >= 10000 THEN 'Alto'
		WHEN ROUND(Salary,2) BETWEEN 5000 AND 9999 THEN 'Medio'
		ELSE 'Bajo'
	END AS [Nivel Salarial]
FROM Employees;

-- Combinar funciones y CASE

-- Seleccioanr el nombre del producto, fecha de la orden, telefono
-- Nombre del Cliente en mayusculas, validar si el telefono
-- es null, poner la palabra, no disponible,
-- comprobar la fecha de la orden restando los dias de la fecha de orden
-- con respecto a la fecha de hoy, si estos dias son menores a 30 entonces,
-- mostrar la Palabra reciente y sino Antiguo, el campo debe llamarse Estado de
-- pedido, utiliza la bd northwind

USE NORTHWND

SELECT pd.ProductName AS [Producto],
o.OrderDate AS [Fecha de Orden],
UPPER(cu.CompanyName) AS [Nombre Cliente],
ISNULL(cu.Phone,'No Disponible') AS [Telefono],
FORMAT(o.OrderDate, 'U') AS [Formato Fecha],
CASE
	WHEN DATEDIFF(DAY,o.OrderDate,GETDATE()) < 30 THEN 'Reciente'
	ELSE 'Antiguo'
END AS [Estado de Pedido]
FROM Products AS pd
INNER JOIN 
[Order Details] AS od
ON pd.ProductID = od.ProductID
INNER JOIN 
Orders AS o
ON od.OrderID = o.OrderID
INNER JOIN 
Customers AS cu
ON o.CustomerID = cu.CustomerID;

-- Crear una tabla a partir de esta consulta
-- Consultas con tablas deribadas
SELECT pd.ProductName AS [Producto],
o.OrderDate AS [Fecha de Orden],
UPPER(cu.CompanyName) AS [Nombre Cliente],
ISNULL(cu.Phone,'No Disponible') AS [Telefono],
FORMAT(o.OrderDate, 'U') AS [Formato Fecha],
CASE
	WHEN DATEDIFF(DAY,o.OrderDate,GETDATE()) < 30 THEN 'Reciente'
	ELSE 'Antiguo'
END AS [Estado de Pedido]
INTO TablaFormateada
FROM Products AS pd
INNER JOIN 
[Order Details] AS od
ON pd.ProductID = od.ProductID
INNER JOIN 
Orders AS o
ON od.OrderID = o.OrderID
INNER JOIN 
Customers AS cu
ON o.CustomerID = cu.CustomerID;

-- CREAR VISTA
CREATE OR ALTER VIEW v_pedidosAntiguos
AS
SELECT [Nombre Cliente], Producto, [Estado de Pedido]
FROM TablaFormateada
WHERE [Estado de Pedido] = 'Antiguo';

SELECT * FROM v_pedidosAntiguos
SELECT * FROM TablaFormateada


-- Seleccionar el nombre completo del empleado, seleccionar el correo disponible
-- utilizando un COALESCE, comprobar si el telefono es NULL, si es asi
-- mostrar "No Disponible", validar el bonus y si es NULL obligarlo a ser cero
-- y si es cero mostrar "Sin Bono", y si es cero concatenar el bonus anteponiendo el
-- simbolo $

USE miniBD

SELECT CONCAT(FirstName, ' ', LastName) AS [Nombre Completo],
COALESCE(email, secondaryEmail, 'Sin Correo') AS [Correo Contacto],
ISNULL(Phone, 'No Disponible') AS [Telefono Contacto],
CASE
	WHEN 
FROM Employees;
```