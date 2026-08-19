# 🐘 Soluciones — Hoja de prácticas SQL Northwind

> ⚠️ **Intentá los ejercicios primero** antes de mirar esta hoja. Copiar soluciones sin entenderlas no enseña nada.

---

## Nivel 1 — Primeros pasos

1. Todas las columnas de products:
```sql
SELECT * FROM products;
```

2. Nombre y precio:
```sql
SELECT product_name, unit_price FROM products;
```

3. Productos que cuestan más de 20:
```sql
SELECT product_name, unit_price FROM products
WHERE unit_price > 20;
```

4. Ordenados del más caro al más barato:
```sql
SELECT product_name, unit_price FROM products
ORDER BY unit_price DESC;
```

5. Clientes de España:
```sql
SELECT company_name, country FROM customers
WHERE country = 'Spain';
```

6. Clientes ordenados por país y ciudad:
```sql
SELECT company_name, city FROM customers
ORDER BY country, city;
```

7. Primeras 5 filas de customers:
```sql
SELECT * FROM customers LIMIT 5;
```

---

## Nivel 2 — Filtros con operadores

1. Precio entre 10 y 20:
```sql
SELECT product_name, unit_price FROM products
WHERE unit_price BETWEEN 10 AND 20;
```

2. Categoría 1, 2 o 3:
```sql
SELECT product_name, category_id FROM products
WHERE category_id IN (1, 2, 3);
```

3. Clientes de España, Francia o Italia:
```sql
SELECT company_name, country FROM customers
WHERE country IN ('Spain', 'France', 'Italy');
```

4. Nombres que empiezan con "Ch":
```sql
SELECT product_name FROM products
WHERE product_name LIKE 'Ch%';
```

5. Productos agotados:
```sql
SELECT product_name, units_in_stock FROM products
WHERE units_in_stock = 0;
```

6. Clientes sin región:
```sql
SELECT company_name, region FROM customers
WHERE region IS NULL;
```

7. Pedidos sin enviar:
```sql
SELECT order_id, shipped_date FROM orders
WHERE shipped_date IS NULL;
```

8. Precio mayor a 15 Y stock menor a 30:
```sql
SELECT product_name, unit_price, units_in_stock FROM products
WHERE unit_price > 15 AND units_in_stock < 30;
```

---

## Nivel 3 — Agregados simples

1. Total de productos:
```sql
SELECT COUNT(*) FROM products;
```

2. Países distintos:
```sql
SELECT COUNT(DISTINCT country) FROM customers;
```

3. Precio promedio:
```sql
SELECT AVG(unit_price) FROM products;
```

4. Producto más barato y más caro:
```sql
SELECT MIN(unit_price), MAX(unit_price) FROM products;
```

5. Stock total:
```sql
SELECT SUM(units_in_stock) FROM products;
```

6. Pedidos sin enviar:
```sql
SELECT COUNT(*) FROM orders
WHERE shipped_date IS NULL;
```

7. Países distintos ordenados:
```sql
SELECT DISTINCT country FROM customers
ORDER BY country;
```

---

## Nivel 4 — Funciones de texto, fecha y números

1. Nombres en mayúsculas:
```sql
SELECT UPPER(company_name) FROM customers;
```

2. Nombre completo de empleados:
```sql
SELECT CONCAT(first_name, ' ', last_name) FROM employees;
```
(Alternativa: `SELECT first_name || ' ' || last_name FROM employees;`)

3. Año de cada pedido:
```sql
SELECT order_id, EXTRACT(YEAR FROM order_date) FROM orders;
```

4. Pedidos de 1997:
```sql
SELECT COUNT(*) FROM orders
WHERE EXTRACT(YEAR FROM order_date) = 1997;
```

5. Precio promedio redondeado:
```sql
SELECT ROUND(AVG(unit_price), 2) FROM products;
```

6. Región con valor por defecto:
```sql
SELECT company_name, COALESCE(region, 'Sin región') FROM customers;
```

7. Productos con nombre de más de 20 caracteres:
```sql
SELECT product_name, LENGTH(product_name) FROM products
WHERE LENGTH(product_name) > 20;
```

---

## Nivel 5 — GROUP BY y HAVING

1. Productos por categoría:
```sql
SELECT category_id, COUNT(*) FROM products
GROUP BY category_id;
```

2. Stock total por proveedor:
```sql
SELECT supplier_id, SUM(units_in_stock) FROM products
GROUP BY supplier_id;
```

3. Precio promedio por categoría:
```sql
SELECT category_id, AVG(unit_price) FROM products
GROUP BY category_id;
```

4. Pedidos por empleado:
```sql
SELECT employee_id, COUNT(*) FROM orders
GROUP BY employee_id;
```

5. Pedidos por país de envío:
```sql
SELECT ship_country, COUNT(*) FROM orders
GROUP BY ship_country;
```

6. Categorías con más de 5 productos:
```sql
SELECT category_id, COUNT(*) FROM products
GROUP BY category_id
HAVING COUNT(*) > 5;
```

7. Proveedores con más de 200 unidades de stock:
```sql
SELECT supplier_id, SUM(units_in_stock) FROM products
GROUP BY supplier_id
HAVING SUM(units_in_stock) > 200;
```

8. Top 5 clientes con más pedidos:
```sql
SELECT customer_id, COUNT(*) AS pedidos FROM orders
GROUP BY customer_id
ORDER BY pedidos DESC
LIMIT 5;
```

---

## Nivel 6 — JOINs

1. Producto con su categoría:
```sql
SELECT p.product_name, c.category_name
FROM products p
JOIN categories c ON p.category_id = c.category_id;
```

2. Producto con su proveedor:
```sql
SELECT p.product_name, s.company_name
FROM products p
JOIN suppliers s ON p.supplier_id = s.supplier_id;
```

3. Pedido con empresa cliente:
```sql
SELECT o.order_id, c.company_name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id;
```

4. Pedido con empleado:
```sql
SELECT o.order_id, e.first_name, e.last_name
FROM orders o
JOIN employees e ON o.employee_id = e.employee_id;
```

5. Detalle de pedido con nombre de producto:
```sql
SELECT od.order_id, p.product_name, od.quantity
FROM order_details od
JOIN products p ON od.product_id = p.product_id;
```

6. Clientes que nunca hicieron pedidos:
```sql
SELECT c.company_name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

7. JOIN de 3 tablas (pedido + cliente + productos):
```sql
SELECT o.order_id, c.company_name, p.product_name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN order_details od ON o.order_id = od.order_id
JOIN products p ON od.product_id = p.product_id;
```

8. JOIN de 4 tablas (pedido + cliente + empleado + transportista):
```sql
SELECT o.order_id, c.company_name, e.first_name,
       s.company_name AS transportista
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN employees e ON o.employee_id = e.employee_id
JOIN shippers s ON o.ship_via = s.shipper_id;
```

---

## Nivel 7 — Retos combinados

1. Total vendido por categoría:
```sql
SELECT cat.category_name, SUM(od.unit_price * od.quantity) AS total
FROM order_details od
JOIN products p ON od.product_id = p.product_id
JOIN categories cat ON p.category_id = cat.category_id
GROUP BY cat.category_name
ORDER BY total DESC;
```

2. Top 5 productos más vendidos:
```sql
SELECT p.product_name, SUM(od.quantity) AS cantidad
FROM order_details od
JOIN products p ON od.product_id = p.product_id
GROUP BY p.product_name
ORDER BY cantidad DESC
LIMIT 5;
```

3. Ventas por mes:
```sql
SELECT EXTRACT(YEAR FROM o.order_date) AS anio,
       EXTRACT(MONTH FROM o.order_date) AS mes,
       SUM(od.unit_price * od.quantity) AS ventas
FROM orders o
JOIN order_details od ON o.order_id = od.order_id
GROUP BY anio, mes
ORDER BY anio, mes;
```

4. Clientes con más de 10 pedidos:
```sql
SELECT c.company_name, COUNT(o.order_id) AS pedidos
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.company_name
HAVING COUNT(o.order_id) > 10
ORDER BY pedidos DESC;
```

5. Ingresos por empleado:
```sql
SELECT e.first_name, e.last_name,
       SUM(od.unit_price * od.quantity) AS ingresos
FROM employees e
JOIN orders o ON e.employee_id = o.employee_id
JOIN order_details od ON o.order_id = od.order_id
GROUP BY e.employee_id
ORDER BY ingresos DESC;
```

6. Productos nunca pedidos:
```sql
SELECT p.product_name
FROM products p
LEFT JOIN order_details od ON p.product_id = od.product_id
WHERE od.product_id IS NULL;
```

7. Ventas por país del cliente:
```sql
SELECT c.country, SUM(od.unit_price * od.quantity) AS ventas
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_details od ON o.order_id = od.order_id
GROUP BY c.country
ORDER BY ventas DESC;
```

8. Empleado que más dinero generó en 1997:
```sql
SELECT e.first_name, e.last_name,
       SUM(od.unit_price * od.quantity) AS ventas
FROM employees e
JOIN orders o ON e.employee_id = o.employee_id
JOIN order_details od ON o.order_id = od.order_id
WHERE EXTRACT(YEAR FROM o.order_date) = 1997
GROUP BY e.employee_id
ORDER BY ventas DESC
LIMIT 1;
```

---

## Nivel 8 — Bonus: window functions

1. Numerar productos por precio:
```sql
SELECT product_name, unit_price,
       ROW_NUMBER() OVER (ORDER BY unit_price DESC)
FROM products;
```

2. Ranking de productos más caros:
```sql
SELECT product_name, unit_price,
       RANK() OVER (ORDER BY unit_price DESC)
FROM products;
```

3. Porcentaje de stock respecto del total:
```sql
SELECT product_name, units_in_stock,
       ROUND(units_in_stock * 100.0 / SUM(units_in_stock) OVER (), 2) AS porcentaje
FROM products
ORDER BY porcentaje DESC;
```

---

## Notas útiles

- Las alias (`p`, `c`, `o`, `od`, `e`, `s`, `cat`) son apodos para las tablas y hacen las consultas más cortas. Elijo una letra por tabla y la uso siempre igual.
- `LEFT JOIN` conserva TODAS las filas de la tabla izquierda aunque no tengan match; por eso sirve para encontrar "los que no tienen nada".
- En `GROUP BY` solo podés seleccionar las columnas agrupadas o funciones de agregado (`COUNT`, `SUM`, `AVG`...).
- `HAVING` filtra grupos; `WHERE` filtra filas antes de agrupar.