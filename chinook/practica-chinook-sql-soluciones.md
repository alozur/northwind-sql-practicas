# 🎵 Soluciones — Hoja de prácticas SQL Chinook (SQLite)

> ⚠️ **Intentá los ejercicios primero** antes de mirar esta hoja. Copiar soluciones sin entenderlas no enseña nada.

---

## Nivel 1 — Primeros pasos

1. Todas las columnas de Track:
```sql
SELECT * FROM Track;
```

2. Nombre y duración:
```sql
SELECT Name, Milliseconds FROM Track;
```

3. Canciones que cuestan más de 0.99:
```sql
SELECT Name, UnitPrice FROM Track
WHERE UnitPrice > 0.99;
```

4. Ordenadas de la más cara a la más barata:
```sql
SELECT Name, UnitPrice FROM Track
ORDER BY UnitPrice DESC;
```

5. Clientes de USA:
```sql
SELECT FirstName, LastName, Country FROM Customer
WHERE Country = 'USA';
```

6. Clientes ordenados por país y ciudad:
```sql
SELECT FirstName, LastName, City FROM Customer
ORDER BY Country, City;
```

7. Primeras 5 canciones:
```sql
SELECT * FROM Track LIMIT 5;
```

---

## Nivel 2 — Filtros con operadores

1. Precio entre 0.99 y 1.99:
```sql
SELECT Name, UnitPrice FROM Track
WHERE UnitPrice BETWEEN 0.99 AND 1.99;
```

2. Géneros 1, 2 o 3:
```sql
SELECT Name, GenreId FROM Track
WHERE GenreId IN (1, 2, 3);
```

3. Clientes de USA, Canada o Brazil:
```sql
SELECT FirstName, LastName, Country FROM Customer
WHERE Country IN ('USA', 'Canada', 'Brazil');
```

4. Nombres que empiezan con "The":
```sql
SELECT Name FROM Track
WHERE Name LIKE 'The%';
```

5. Canciones sin compositor:
```sql
SELECT Name, Composer FROM Track
WHERE Composer IS NULL;
```

6. Clientes sin empresa:
```sql
SELECT FirstName, LastName, Company FROM Customer
WHERE Company IS NULL;
```

7. Más de 5 minutos Y más caras que 0.99:
```sql
SELECT Name, Milliseconds, UnitPrice FROM Track
WHERE Milliseconds > 300000 AND UnitPrice > 0.99;
```

---

## Nivel 3 — Agregados simples

1. Total de canciones:
```sql
SELECT COUNT(*) FROM Track;
```

2. Géneros distintos:
```sql
SELECT COUNT(DISTINCT GenreId) FROM Track;
```

3. Precio promedio:
```sql
SELECT AVG(UnitPrice) FROM Track;
```

4. Canción más barata y más cara:
```sql
SELECT MIN(UnitPrice), MAX(UnitPrice) FROM Track;
```

5. Suma de todas las facturas:
```sql
SELECT SUM(Total) FROM Invoice;
```

6. Total de facturas:
```sql
SELECT COUNT(*) FROM Invoice;
```

7. Países distintos de los clientes:
```sql
SELECT DISTINCT Country FROM Customer
ORDER BY Country;
```

---

## Nivel 4 — Funciones de texto, fecha y números

1. Nombres de artistas en mayúsculas:
```sql
SELECT UPPER(Name) FROM Artist;
```

2. Nombre completo de clientes (con `||`, la forma de concatenar en SQLite):
```sql
SELECT FirstName || ' ' || LastName FROM Customer;
```

3. Año de cada factura:
```sql
SELECT InvoiceId, strftime('%Y', InvoiceDate) FROM Invoice;
```

4. Facturas del año 2024:
```sql
SELECT COUNT(*) FROM Invoice
WHERE strftime('%Y', InvoiceDate) = '2024';
```

5. Precio promedio redondeado:
```sql
SELECT ROUND(AVG(UnitPrice), 2) FROM Track;
```

6. Empresa con valor por defecto:
```sql
SELECT FirstName, COALESCE(Company, 'Sin empresa') FROM Customer;
```

7. Canciones con nombre de más de 40 caracteres:
```sql
SELECT Name, LENGTH(Name) FROM Track
WHERE LENGTH(Name) > 40;
```

---

## Nivel 5 — GROUP BY y HAVING

1. Canciones por género:
```sql
SELECT GenreId, COUNT(*) FROM Track
GROUP BY GenreId;
```

2. Facturado por cliente:
```sql
SELECT CustomerId, SUM(Total) FROM Invoice
GROUP BY CustomerId;
```

3. Duración promedio por género:
```sql
SELECT GenreId, AVG(Milliseconds) FROM Track
GROUP BY GenreId;
```

4. Facturas por cliente:
```sql
SELECT CustomerId, COUNT(*) FROM Invoice
GROUP BY CustomerId;
```

5. Canciones por tipo de medio:
```sql
SELECT MediaTypeId, COUNT(*) FROM Track
GROUP BY MediaTypeId;
```

6. Géneros con más de 100 canciones:
```sql
SELECT GenreId, COUNT(*) FROM Track
GROUP BY GenreId
HAVING COUNT(*) > 100;
```

7. Clientes con más de 5 facturas:
```sql
SELECT CustomerId, COUNT(*) FROM Invoice
GROUP BY CustomerId
HAVING COUNT(*) > 5;
```

8. Top 5 países con más clientes:
```sql
SELECT Country, COUNT(*) AS clientes FROM Customer
GROUP BY Country
ORDER BY clientes DESC
LIMIT 5;
```

---

## Nivel 6 — JOINs

1. Álbum con su artista:
```sql
SELECT al.Title, ar.Name
FROM Album al
JOIN Artist ar ON al.ArtistId = ar.ArtistId;
```

2. Canción con su álbum:
```sql
SELECT t.Name, al.Title
FROM Track t
JOIN Album al ON t.AlbumId = al.AlbumId;
```

3. Canción con su género:
```sql
SELECT t.Name, g.Name AS genero
FROM Track t
JOIN Genre g ON t.GenreId = g.GenreId;
```

4. Factura con nombre del cliente:
```sql
SELECT i.InvoiceId, c.FirstName || ' ' || c.LastName AS cliente
FROM Invoice i
JOIN Customer c ON i.CustomerId = c.CustomerId;
```

5. Línea de factura con nombre de canción:
```sql
SELECT il.InvoiceLineId, t.Name
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId;
```

6. Artistas que no tienen álbumes:
```sql
SELECT ar.Name
FROM Artist ar
LEFT JOIN Album al ON ar.ArtistId = al.ArtistId
WHERE al.AlbumId IS NULL;
```

7. JOIN de 3 tablas (línea de factura + canción + álbum):
```sql
SELECT il.InvoiceLineId, t.Name, al.Title
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId
JOIN Album al ON t.AlbumId = al.AlbumId;
```

8. JOIN de 3 tablas (factura + cliente + empleado de soporte):
```sql
SELECT i.InvoiceId,
       c.FirstName || ' ' || c.LastName AS cliente,
       e.FirstName || ' ' || e.LastName AS soporte
FROM Invoice i
JOIN Customer c ON i.CustomerId = c.CustomerId
JOIN Employee e ON c.SupportRepId = e.EmployeeId;
```

---

## Nivel 7 — Retos combinados

1. Ingresos por género:
```sql
SELECT g.Name AS genero,
       SUM(il.UnitPrice * il.Quantity) AS ingresos
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId
JOIN Genre g ON t.GenreId = g.GenreId
GROUP BY g.Name
ORDER BY ingresos DESC;
```

2. Top 5 canciones más vendidas:
```sql
SELECT t.Name, SUM(il.Quantity) AS cantidad
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId
GROUP BY t.Name
ORDER BY cantidad DESC
LIMIT 5;
```

3. Ventas por año:
```sql
SELECT strftime('%Y', i.InvoiceDate) AS anio,
       SUM(i.Total) AS ventas
FROM Invoice i
GROUP BY strftime('%Y', i.InvoiceDate)
ORDER BY anio;
```

4. Clientes con más de 6 facturas:
```sql
SELECT c.FirstName || ' ' || c.LastName AS cliente,
       COUNT(i.InvoiceId) AS facturas
FROM Customer c
JOIN Invoice i ON c.CustomerId = i.CustomerId
GROUP BY c.CustomerId
HAVING COUNT(i.InvoiceId) > 6
ORDER BY facturas DESC;
```

5. Ingresos por país del cliente:
```sql
SELECT c.Country,
       SUM(il.UnitPrice * il.Quantity) AS ingresos
FROM Customer c
JOIN Invoice i ON c.CustomerId = i.CustomerId
JOIN InvoiceLine il ON i.InvoiceId = il.InvoiceId
GROUP BY c.Country
ORDER BY ingresos DESC;
```

6. Canciones nunca vendidas:
```sql
SELECT t.Name
FROM Track t
LEFT JOIN InvoiceLine il ON t.TrackId = il.TrackId
WHERE il.TrackId IS NULL;
```

7. Álbum que más ingresos generó:
```sql
SELECT al.Title,
       SUM(il.UnitPrice * il.Quantity) AS ingresos
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId
JOIN Album al ON t.AlbumId = al.AlbumId
GROUP BY al.Title
ORDER BY ingresos DESC
LIMIT 1;
```

8. Cliente que más gastó:
```sql
SELECT c.FirstName || ' ' || c.LastName AS cliente,
       SUM(i.Total) AS gasto_total
FROM Customer c
JOIN Invoice i ON c.CustomerId = i.CustomerId
GROUP BY c.CustomerId
ORDER BY gasto_total DESC
LIMIT 1;
```

---

## Nivel 8 — Bonus: window functions

1. Numerar canciones por precio:
```sql
SELECT Name, UnitPrice,
       ROW_NUMBER() OVER (ORDER BY UnitPrice DESC)
FROM Track;
```

2. Ranking de canciones más caras:
```sql
SELECT Name, UnitPrice,
       RANK() OVER (ORDER BY UnitPrice DESC)
FROM Track;
```

3. Porcentaje de cada canción sobre el total de precios:
```sql
SELECT Name, UnitPrice,
       ROUND(UnitPrice * 100.0 / SUM(UnitPrice) OVER (), 2) AS porcentaje
FROM Track
ORDER BY porcentaje DESC;
```

---

## Notas útiles

- Las alias (`t`, `al`, `ar`, `g`, `il`, `i`, `c`, `e`) hacen las consultas más cortas. Elegí una letra por tabla y usala siempre igual.
- En SQLite la concatenación es con `||` (no existe `CONCAT`).
- Para fechas se usa `strftime('%Y', fecha)` en vez de `EXTRACT(YEAR FROM fecha)`.
- `LEFT JOIN` conserva TODAS las filas de la tabla izquierda aunque no tengan match; por eso sirve para encontrar "los que no tienen nada".
- En `GROUP BY` solo podés seleccionar columnas agrupadas o funciones de agregado (`COUNT`, `SUM`, `AVG`...).
- `HAVING` filtra grupos; `WHERE` filtra filas antes de agrupar.