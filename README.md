# 🐘 SQL con Northwind — Guía de prácticas

Material para aprender SQL desde cero hasta JOINs y agregaciones, usando la base de datos de ejemplo **Northwind** (una empresa ficticia de venta de alimentos).

## 📁 Contenido del repo

| Archivo | Qué es |
|---|---|
| `practica-northwind-sql.md` | La hoja de ejercicios (8 niveles de dificultad creciente) |
| `practica-northwind-sql-soluciones.md` | Las soluciones (¡intentá primero sin mirar!) |
| `northwind.sql` | El script que crea las tablas y carga los datos |
| `esquema-northwind.mmd` | El diagrama del esquema en Mermaid |
| `README.md` | Esta guía |

## 🧭 Hoja de ruta

1. [Paso 1 — Levantar PostgreSQL](#paso-1--levantar-postgresql)
2. [Paso 2 — Instalar DBeaver](#paso-2--instalar-dbeaver)
3. [Paso 3 — Conectar DBeaver](#paso-3--conectar-dbeaver)
4. [Paso 4 — Crear la base y cargar los datos](#paso-4--crear-la-base-y-cargar-los-datos)
5. [Paso 5 — Hacer los ejercicios](#paso-5--hacer-los-ejercicios)
6. [Paso 6 — Ver el esquema (Mermaid)](#paso-6--ver-el-esquema-mermaid)

---

## Paso 1 — Instalar PostgreSQL (Windows)

DBeaver es solo el "visor" (el cliente): necesita un servidor PostgreSQL detrás. En Windows se instala con el instalador oficial:

1. Bajá el instalador de [postgresql.org/download/windows](https://www.postgresql.org/download/windows/) (la versión más reciente para Windows x86-64).
2. Ejecutalo y seguí el asistente (Next, Next...).
3. En el paso que pide **password**, poné una contraseña para el usuario `postgres` — **guardala bien**, la vas a usar en DBeaver.
4. Dejá el puerto por defecto (`5432`) y terminá la instalación.

> 💡 Alternativa solo si algún día usás Docker: `docker run -d --name postgres-practicas -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=tu_password -p 5432:5432 postgres:14`

## Paso 2 — Instalar DBeaver

Descargá **DBeaver Community** desde [dbeaver.io/download](https://dbeaver.io/download/). Es gratis y funciona en Windows, macOS y Linux. Instalación: siguiente, siguiente, listo.

## Paso 3 — Conectar DBeaver

1. Abrí DBeaver → botón **Nueva conexión** (icono de enchufe ⚡ o `Ctrl + Shift + N`).
2. Elegí **PostgreSQL** → *Next*.
3. Completá:
   - **Host:** `localhost`
   - **Puerto:** `5432`
   - **Usuario:** `postgres`
   - **Contraseña:** la que configuraste en el Paso 1
4. *Test Connection* → debería decir que todo OK. Después *Finish*.
5. Vas a ver la conexión en el panel izquierdo.

## Paso 4 — Crear la base y cargar los datos

1. En DBeaver, click derecho sobre la conexión → **Create** → **Database** → nombre: `northwind` → OK.
2. Descargá el archivo `northwind.sql` de este repo (botón *Download raw file*).
3. En DBeaver: **File** → **Open File** → elegí `northwind.sql`.
4. Asegurate de que arriba a la derecha del editor esté seleccionada la base **northwind**.
5. Ejecutá con el botón ▶ (o `Alt + X`). Se crean las tablas y se cargan los datos.
6. Refrescá la conexión (F5) y explorá `northwind → Schemas → public → Tables`.

✅ Para comprobar que quedó bien, ejecutá esto en un Query Tool nuevo:

```sql
SELECT COUNT(*) FROM products;
```

Si te da `77`, está todo listo.

## Paso 5 — Hacer los ejercicios

1. Abrí `practica-northwind-sql.md` (GitHub lo muestra formateado).
2. Abrí un **Query Tool** en DBeaver: click derecho sobre la base `northwind` → **SQL Editor** → **New SQL Editor**.
3. Escribí tu consulta y ejecutala con ▶.
4. Cuando termines un nivel, compará con `practica-northwind-sql-soluciones.md`.

**Consejo:** si una consulta no te sale, dividila en partes chicas y probá cada parte por separado.

## Paso 6 — Ver el esquema (Mermaid)

El diagrama del esquema está en este mismo README, más abajo. También podés:

- Copiar el contenido de `esquema-northwind.mmd` y pegarlo en [mermaid.live](https://mermaid.live) para verlo renderizado con más detalle.
- Instalar la extensión **Mermaid** en tu editor (VS Code: "Markdown Preview Mermaid Support") para verlo desde el archivo `.md`.

---

## 🧩 Esquema de la base

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "hace"
    EMPLOYEES ||--o{ ORDERS : "atiende"
    SHIPPERS ||--o{ ORDERS : "entrega"
    ORDERS ||--|{ ORDER_DETAILS : "contiene"
    PRODUCTS ||--o{ ORDER_DETAILS : "aparece en"
    CATEGORIES ||--o{ PRODUCTS : "clasifica"
    SUPPLIERS ||--o{ PRODUCTS : "provee"

    CUSTOMERS {
        string customer_id PK
        string company_name
        string contact_name
        string city
        string country
    }
    EMPLOYEES {
        int employee_id PK
        string first_name
        string last_name
        date hire_date
    }
    SHIPPERS {
        int shipper_id PK
        string company_name
    }
    ORDERS {
        int order_id PK
        string customer_id FK
        int employee_id FK
        int ship_via FK
        date order_date
        date required_date
        date shipped_date
    }
    ORDER_DETAILS {
        int order_id PK,FK
        int product_id PK,FK
        double unit_price
        int quantity
        double discount
    }
    PRODUCTS {
        int product_id PK
        int supplier_id FK
        int category_id FK
        string product_name
        double unit_price
        int units_in_stock
    }
    CATEGORIES {
        int category_id PK
        string category_name
    }
    SUPPLIERS {
        int supplier_id PK
        string company_name
        string country
    }
```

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

**Clave para entender el negocio:** los clientes hacen pedidos, los empleados los atienden, los transportistas los entregan, y cada pedido contiene productos (a través de `order_details`). Los productos se clasifican en categorías y vienen de proveedores.

---

## 📚 Orden de estudio recomendado

| Nivel | Tema | Base para |
|---|---|---|
| 1 | SELECT, WHERE, ORDER BY | Todo lo demás |
| 2 | Operadores: AND, OR, IN, BETWEEN, LIKE, NULL | Filtrar bien |
| 3 | Agregados: COUNT, SUM, AVG, MIN, MAX | Resumir datos |
| 4 | Funciones de texto, fecha y números | Transformar datos |
| 5 | GROUP BY y HAVING | Agrupar y filtrar grupos |
| 6 | JOINs | Combinar tablas |
| 7 | Retos combinados | Entrevistas técnicas |
| 8 | Window functions (bonus) | Lo que viene después |

¡Éxitos y a practicar! 🚀