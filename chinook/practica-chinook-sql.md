# 🎵 Hoja de prácticas SQL — Base de datos Chinook (SQLite)

Práctica progresiva para aprender SQL desde cero hasta JOINs y agregaciones, usando **Chinook**: una tienda ficticia de música (artistas, álbumes, canciones, clientes y facturas).

> 💡 **¿Qué es SQLite?** No es un servidor: es un archivo `.db` que se abre directo. No hay que instalar nada — DBeaver lo abre como una conexión más.

## Cómo usar esta guía

- Abrí `chinook.db` en DBeaver: **Nueva conexión** → **SQLite** → *Path* → elegí el archivo → *Finish*.
- Abrí el editor SQL y ejecutá cada ejercicio.
- **No mires las soluciones** hasta intentarlo por tu cuenta.

## Esquema de la base (tablas principales)

| Tabla | Qué contiene |
|---|---|
| `Artist` | Artistas musicales |
| `Album` | Álbumes |
| `Track` | Canciones (con precio y duración) |
| `Genre` | Géneros musicales |
| `MediaType` | Tipos de archivo |
| `Playlist` / `PlaylistTrack` | Listas de reproducción |
| `Customer` | Clientes |
| `Employee` | Empleados (soporte) |
| `Invoice` | Facturas |
| `InvoiceLine` | Detalle de cada factura (qué canción, cuánto) |

Datos: 275 artistas, 347 álbumes, 3.503 canciones, 59 clientes, 412 facturas.

---

## Nivel 1 — Primeros pasos (SELECT, WHERE, ORDER BY)

**Objetivo:** leer datos de una tabla y filtrar.

1. Mostrá **todas** las columnas de `Track`.
2. Mostrá solo `Name` y `Milliseconds` de `Track`.
3. Mostrá `Name` y `UnitPrice` de las canciones que cuesten **más de 0.99**.
4. Mostrá `Name` y `UnitPrice` de las canciones, ordenadas de la **más cara a la más barata**.
5. Mostrá `FirstName`, `LastName` y `Country` de los clientes de **USA**.
6. Mostrá `FirstName`, `LastName` y `City` de los clientes ordenados por país y luego ciudad.
7. Mostrá las primeras **5** canciones de `Track`.

---

## Nivel 2 — Filtros con operadores (AND, OR, IN, BETWEEN, LIKE, NULL)

**Objetivo:** combinar condiciones de filtrado.

1. Canciones con precio **entre 0.99 y 1.99** (`BETWEEN`).
2. Canciones cuyo `GenreId` sea **1, 2 o 3** (`IN`).
3. Clientes de **USA, Canada o Brazil**.
4. Canciones cuyo nombre **empiece con "The"** (`LIKE`).
5. Canciones **sin compositor** (`Composer IS NULL`).
6. Clientes **sin empresa** (`Company IS NULL`).
7. Canciones de más de 5 minutos (`Milliseconds > 300000`) **y** que cuesten más de 0.99.

---

## Nivel 3 — Agregados simples (COUNT, SUM, AVG, MIN, MAX, DISTINCT)

**Objetivo:** hacer cuentas sobre todos los datos.

1. ¿Cuántas canciones hay en total?
2. ¿Cuántos géneros distintos tienen canciones? (`COUNT(DISTINCT GenreId)`)
3. ¿Cuál es el **precio promedio** de las canciones?
4. ¿Cuál es la canción **más barata** y la **más cara**? (dos funciones en un SELECT)
5. ¿Cuánto suman **todas las facturas**? (`SUM(Total)` en `Invoice`)
6. ¿Cuántas facturas hay en total?
7. Listá los países distintos de los clientes, ordenados alfabéticamente.

---

## Nivel 4 — Funciones de texto, fecha y números

**Objetivo:** transformar y calcular valores.

> ⚠️ **Diferencias con PostgreSQL:** en SQLite no existe `EXTRACT` ni `CONCAT`. Se usa `strftime` para fechas y `||` para concatenar.

1. Mostrá los nombres de artistas **en mayúsculas** (`UPPER`).
2. Mostrá el nombre completo de cada cliente juntando `FirstName` y `LastName` (**`||`**).
3. Mostrá el **año** de cada factura (`strftime('%Y', InvoiceDate)`).
4. ¿Cuántas facturas se hicieron en el año **2024**?
5. Mostrá el precio promedio de las canciones **redondeado a 2 decimales** (`ROUND`).
6. Mostrá `FirstName` y la empresa del cliente, pero si no tiene empresa que diga `'Sin empresa'` (`COALESCE`).
7. Mostrá las canciones cuyo nombre tenga **más de 40 caracteres** (`LENGTH`).

---

## Nivel 5 — GROUP BY y HAVING

**Objetivo:** agrupar datos y filtrar grupos.

1. ¿Cuántas canciones hay **por género**? (`COUNT(*)` agrupado por `GenreId`).
2. ¿Cuánto se **facturó por cliente**? (`SUM(Total)` agrupado por `CustomerId` en `Invoice`).
3. ¿Cuál es la **duración promedio** de las canciones por género? (`AVG(Milliseconds)`).
4. ¿Cuántas facturas tiene **cada cliente**?
5. ¿Cuántas canciones hay **por tipo de medio**? (`MediaTypeId`).
6. Géneros que tengan **más de 100 canciones** (`HAVING`).
7. Clientes con **más de 5 facturas** (`HAVING`).
8. Los **5 países con más clientes** (agrupá, contá, ordená, limitá).

---

## Nivel 6 — JOINs (INNER, LEFT)

**Objetivo:** combinar datos de varias tablas.

1. Cada álbum **con su artista** (`Album` + `Artist`).
2. Cada canción **con su álbum** (`Track` + `Album`).
3. Cada canción **con su género** (`Track` + `Genre`).
4. Cada factura **con el nombre del cliente** (`Invoice` + `Customer`).
5. Cada línea de factura **con el nombre de la canción** (`InvoiceLine` + `Track`).
6. Artistas que **no tienen álbumes** (usá `LEFT JOIN` y buscá los que no matchean).
7. **JOIN de 3 tablas:** cada línea de factura con el nombre de la canción **y su álbum**.
8. **JOIN de 3 tablas:** cada factura con su cliente **y el empleado de soporte** (`Invoice` + `Customer` + `Employee`).

---

## Nivel 7 — Retos combinados (JOIN + GROUP BY + HAVING)

**Objetivo:** juntar todo lo aprendido.

1. **Ingresos por género** (sumá `UnitPrice * Quantity` de `InvoiceLine`, uniendo con `Track` y `Genre`).
2. **Top 5 canciones más vendidas** por cantidad total (`SUM(Quantity)`).
3. **Ventas por año** (agrupá con `strftime('%Y', InvoiceDate)` y sumá el total).
4. Clientes con **más de 6 facturas** (JOIN + GROUP BY + HAVING + orden).
5. **Ingresos por país del cliente** (3 tablas: `Customer` + `Invoice` + `InvoiceLine`).
6. Canciones que **nunca fueron vendidas** (LEFT JOIN + `IS NULL`).
7. El **álbum que más ingresos generó** (4 tablas: `InvoiceLine` + `Track` + `Album`).
8. El cliente que **más dinero gastó en total**.

---

## Nivel 8 — Bonus: window functions (opcional)

**Objetivo:** un adelanto de lo que viene después.

1. Numerá las canciones ordenadas por precio (`ROW_NUMBER()`).
2. Ranking de las canciones más caras (`RANK()`).
3. Porcentaje que representa cada canción dentro del total de precios (`SUM(UnitPrice) OVER ()`).

---

### Consejos finales

- **SQLite es más flexible** que PostgreSQL con los tipos: no te asustes si acepta cosas raras, es parte de su diseño.
- Probá variantes: cambiá `INNER JOIN` por `LEFT JOIN` y mirá cómo cambia el resultado.
- Cuando termines, compará esta hoja con la de Northwind: el SQL es casi el mismo, solo cambian los nombres de tablas y algunas funciones de fecha.
- Si te quedás trabado, los errores de SQLite te dicen exactamente dónde está el problema.