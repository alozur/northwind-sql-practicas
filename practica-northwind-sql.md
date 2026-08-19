# 🐘 Hoja de prácticas SQL — Base de datos Northwind

Práctica progresiva para aprender SQL desde cero hasta consultas avanzadas con JOIN y GROUP BY.

## Cómo usar esta guía

- Conectate a la base `northwind` desde **DBeaver**.
- Abrí el **editor SQL** de DBeaver y ejecutá cada ejercicio.
- **No mires las soluciones** (`practica-northwind-sql-soluciones.md`) hasta intentar el ejercicio por tu cuenta.
- Tip: si una consulta no te sale, dividila en partes más chicas y probá cada parte.

## Esquema de la base (tablas principales)

| Tabla | Qué contiene |
|---|---|
| `customers` | Clientes (empresas) |
| `products` | Productos |
| `categories` | Categorías de productos |
| `suppliers` | Proveedores |
| `orders` | Pedidos |
| `order_details` | Detalle de cada pedido (producto, cantidad, precio) |
| `employees` | Empleados |
| `shippers` | Transportistas |

## Esquema visual (Mermaid)

Este diagrama muestra cómo se relacionan las tablas. Podés verlo renderizado en [mermaid.live](https://mermaid.live) pegando este código, o en `esquema-northwind.mmd`:

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "hace"
    EMPLOYEES ||--o{ ORDERS : "atiende"
    SHIPPERS ||--o{ ORDERS : "entrega"
    ORDERS ||--|{ ORDER_DETAILS : "contiene"
    PRODUCTS ||--o{ ORDER_DETAILS : "aparece en"
    CATEGORIES ||--o{ PRODUCTS : "clasifica"
    SUPPLIERS ||--o{ PRODUCTS : "provee"
```

Lectura rápida: `||--o{` significa "uno a muchos" (un cliente hace MUCHOS pedidos). La relación entre `ORDERS` y `PRODUCTS` pasa por la tabla puente `ORDER_DETAILS`.

### Leyenda de conectores (notación crow's foot)

| Conector | Nombre | Significado | Dónde aparece |
|---|---|---|---|
| `||` | Exactamente uno | Uno y solo uno (obligatorio) | Lado izquierdo de todas las relaciones |
| `o{` | Cero o más | Muchos, puede ser ninguno | Lado derecho de la mayoría de las relaciones |
| `|{` | Uno o más | Al menos uno (obligatorio) | `ORDERS` → `ORDER_DETAILS` |
| `o|` | Cero o uno | Opcional | No se usa en este esquema |
| `||--o{` | Uno a muchos | Una fila de A se relaciona con MUCHAS de B (cero o más) | `CUSTOMERS`→`ORDERS`, `EMPLOYEES`→`ORDERS`, `SHIPPERS`→`ORDERS`, `PRODUCTS`→`ORDER_DETAILS`, `CATEGORIES`→`PRODUCTS`, `SUPPLIERS`→`PRODUCTS` |
| `||--|{` | Uno a uno o más | Una fila de A se relaciona con AL MENOS UNA de B | `ORDERS`→`ORDER_DETAILS` — un pedido tiene al menos un detalle |
| `}o--o{` | Muchos a muchos | Se resuelve con una tabla puente | `ORDERS` ↔ `PRODUCTS` a través de `ORDER_DETAILS` |

---

## Nivel 1 — Primeros pasos (SELECT, WHERE, ORDER BY)

**Objetivo:** leer datos de una tabla y filtrar.

1. Mostrá **todas** las columnas de la tabla `products`.
2. Mostrá solo `product_name` y `unit_price` de `products`.
3. Mostrá el nombre y precio de los productos que cuesten **más de 20**.
4. Mostrá nombre y precio de los productos, ordenados del **más caro al más barato**.
5. Mostrá `company_name` y `country` de los clientes de **España**.
6. Mostrá `company_name` y `city` de los clientes ordenados primero por país y luego por ciudad.
7. Mostrá las primeras **5** filas de `customers`.

---

## Nivel 2 — Filtros con operadores (AND, OR, IN, BETWEEN, LIKE, NULL)

**Objetivo:** combinar condiciones de filtrado.

1. Productos con precio **entre 10 y 20** (usá `BETWEEN`).
2. Productos cuya `category_id` sea **1, 2 o 3** (usá `IN`).
3. Clientes de **España, Francia o Italia**.
4. Productos cuyo nombre **empiece con "Ch"** (usá `LIKE`).
5. Productos que estén **agotados** (`units_in_stock = 0`).
6. Clientes que **no tengan región** (`region IS NULL`).
7. Pedidos que **aún no se hayan enviado** (`shipped_date IS NULL`).
8. Productos con precio mayor a 15 **Y** stock menor a 30.

---

## Nivel 3 — Agregados simples (COUNT, SUM, AVG, MIN, MAX, DISTINCT)

**Objetivo:** hacer cuentas sobre todos los datos de una tabla.

1. ¿Cuántos productos hay en total?
2. ¿Cuántos países distintos tienen clientes?
3. ¿Cuál es el **precio promedio** de los productos?
4. ¿Cuál es el producto **más barato** y el **más caro**? (dos funciones en un SELECT)
5. ¿Cuántas unidades de stock hay **en total**?
6. ¿Cuántos pedidos no se han enviado?
7. Listá los países distintos de los clientes, ordenados alfabéticamente.

---

## Nivel 4 — Funciones de texto, fecha y números

**Objetivo:** transformar y calcular valores.

1. Mostrá el nombre de los clientes **en mayúsculas** (`UPPER`).
2. Mostrá el nombre completo de cada empleado juntando `first_name` y `last_name` (usá `CONCAT`).
3. Mostrá el **año** de cada pedido (`EXTRACT(YEAR FROM order_date)`).
4. ¿Cuántos pedidos se hicieron en el año **1997**?
5. Mostrá el precio promedio de los productos **redondeado a 2 decimales** (`ROUND`).
6. Mostrá `company_name` y la región, pero si no tiene región que diga `'Sin región'` (usá `COALESCE`).
7. Mostrá los productos cuyo nombre tenga **más de 20 caracteres** (`LENGTH`).

---

## Nivel 5 — GROUP BY y HAVING

**Objetivo:** agrupar datos y filtrar grupos.

1. ¿Cuántos productos hay **por categoría**? (agrupá por `category_id` y contá).
2. ¿Cuántas unidades en stock hay **por proveedor**? (`SUM(units_in_stock)` agrupado por `supplier_id`).
3. ¿Cuál es el **precio promedio** por categoría?
4. ¿Cuántos pedidos atendió **cada empleado**? (agrupá por `employee_id` en `orders`).
5. ¿Cuántos pedidos se enviaron a **cada país**? (`ship_country`).
6. Categorías que tengan **más de 5 productos** (usá `HAVING`).
7. Proveedores con **más de 200 unidades** de stock total (usá `HAVING` con `SUM`).
8. Los **5 clientes con más pedidos** (agrupá, contá, ordená, limitá).

---

## Nivel 6 — JOINs (INNER, LEFT)

**Objetivo:** combinar datos de varias tablas.

1. Nombre del producto **con su categoría** (`products` + `categories`).
2. Nombre del producto **con su proveedor** (`products` + `suppliers`).
3. Cada pedido **con el nombre de la empresa cliente** (`orders` + `customers`).
4. Cada pedido **con el nombre completo del empleado** que lo atendió (`orders` + `employees`).
5. Cada línea de `order_details` **con el nombre del producto** (`order_details` + `products`).
6. Clientes que **nunca hicieron pedidos** (usá `LEFT JOIN` y buscá los que no matchean).
7. **JOIN de 3 tablas:** mostrá el pedido con su cliente y el nombre de los productos que incluye.
8. **JOIN de 4 tablas:** pedido + cliente + empleado + transportista (`shippers`).

---

## Nivel 7 — Retos combinados (JOIN + GROUP BY + HAVING)

**Objetivo:** juntar todo lo aprendido. Son los ejercicios que se ven en entrevistas.

1. **Total vendido por categoría** (sumá `unit_price * quantity` de `order_details`, uniendo con `products` y `categories`).
2. **Top 5 productos más vendidos** por cantidad total (`SUM(quantity)`).
3. **Ventas por mes** (agrupá por año y mes con `EXTRACT`, sumá el importe de `order_details`).
4. Clientes con **más de 10 pedidos** (JOIN + GROUP BY + HAVING + orden).
5. **Ingresos generados por cada empleado** (JOIN de `orders` + `order_details`, agrupado por empleado).
6. Productos que **nunca fueron pedidos** (LEFT JOIN + `IS NULL`).
7. **Ventas por país del cliente** (3 tablas: `customers` + `orders` + `order_details`).
8. El empleado que **más dinero generó en 1997** (todas las herramientas juntas).

---

## Nivel 8 — Bonus: window functions (opcional)

**Objetivo:** un adelanto de lo que viene después. Si te resulta difícil, volvé a repasar los niveles anteriores.

1. Numerá los productos ordenados por precio (`ROW_NUMBER()`).
2. Ranking de los productos más caros (`RANK()`).
3. Porcentaje de stock de cada producto respecto del total (funciones de ventana con `SUM(...) OVER ()`).

---

### Consejos finales

- **Leé los errores**: PostgreSQL te dice la línea y el motivo. Es parte del aprendizaje.
- **Probá variantes**: cambiá `INNER JOIN` por `LEFT JOIN` y mirá cómo cambia el resultado. Eso te enseña más que 10 ejercicios.
- **Explicá en voz alta** qué hace cada parte de tu consulta: si no podés explicarlo, todavía no lo entendiste.
- Cuando termines la hoja, buscate datasets reales y aplicá lo mismo. SQL no se aprende mirando: se aprende consultando.