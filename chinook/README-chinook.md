# 🎵 SQL con Chinook (SQLite) — Guía de prácticas

Material para aprender SQL usando **Chinook**: una tienda ficticia de música (artistas, álbumes, canciones, clientes y facturas).

> 💡 **¿Qué diferencia hay con Northwind?** Northwind usa PostgreSQL (un servidor que hay que instalar y arrancar). Chinook usa **SQLite**: no hay servidor, es un simple archivo `chinook.db` que DBeaver abre directo. Ideal para empezar sin instalar nada.

## 📁 Contenido

| Archivo | Qué es |
|---|---|
| `chinook.db` | La base de datos SQLite lista para usar |
| `practica-chinook-sql.md` | La hoja de ejercicios (8 niveles) |
| `practica-chinook-sql-soluciones.md` | Las soluciones (¡intentá primero!) |
| `esquema-chinook.mmd` | El diagrama del esquema en Mermaid |
| `README-chinook.md` | Esta guía |

## 🧭 Hoja de ruta

### Paso 1 — Abrir la base en DBeaver

1. Descargá `chinook.db` de este repo (botón *Download raw file*).
2. En DBeaver: **Nueva conexión** → buscá **SQLite** → *Next*.
3. En *Path* / *Database file*, elegí el archivo `chinook.db` que descargaste.
4. *Finish*. Listo: no hay usuario, ni contraseña, ni servidor.

> Si el driver SQLite no aparece, DBeaver te ofrece descargarlo automáticamente la primera vez — aceptá.

### Paso 2 — Hacer los ejercicios

1. Abrí `practica-chinook-sql.md`.
2. Click derecho sobre la conexión `chinook` → **SQL Editor** → **New SQL Editor**.
3. Escribí tu consulta y ejecutala con ▶.
4. Cuando termines un nivel, compará con `practica-chinook-sql-soluciones.md`.

### Paso 3 — Ver el esquema

El diagrama está en este README, más abajo. También podés copiar `esquema-chinook.mmd` y pegarlo en [mermaid.live](https://mermaid.live).

## 🧩 Esquema de la base

```mermaid
erDiagram
    ARTIST ||--o{ ALBUM : "tiene"
    ALBUM ||--o{ TRACK : "contiene"
    MEDIATYPE ||--o{ TRACK : "define"
    GENRE ||--o{ TRACK : "clasifica"
    PLAYLIST ||--o{ PLAYLIST_TRACK : "incluye"
    TRACK ||--o{ PLAYLIST_TRACK : "aparece en"
    CUSTOMER ||--o{ INVOICE : "hace"
    INVOICE ||--|{ INVOICE_LINE : "contiene"
    TRACK ||--o{ INVOICE_LINE : "se vende en"
    EMPLOYEE ||--o{ CUSTOMER : "es soporte de"
    EMPLOYEE ||--o{ EMPLOYEE : "supervisa"

    ARTIST {
        int ArtistId PK
        string Name
    }
    ALBUM {
        int AlbumId PK
        string Title
        int ArtistId FK
    }
    TRACK {
        int TrackId PK
        string Name
        int AlbumId FK
        int MediaTypeId FK
        int GenreId FK
        string Composer
        int Milliseconds
        double UnitPrice
    }
    MEDIATYPE {
        int MediaTypeId PK
        string Name
    }
    GENRE {
        int GenreId PK
        string Name
    }
    PLAYLIST {
        int PlaylistId PK
        string Name
    }
    PLAYLIST_TRACK {
        int PlaylistId PK,FK
        int TrackId PK,FK
    }
    CUSTOMER {
        int CustomerId PK
        string FirstName
        string LastName
        string Company
        string Country
        int SupportRepId FK
    }
    EMPLOYEE {
        int EmployeeId PK
        string FirstName
        string LastName
        string Title
        int ReportsTo FK
    }
    INVOICE {
        int InvoiceId PK
        int CustomerId FK
        datetime InvoiceDate
        double Total
    }
    INVOICE_LINE {
        int InvoiceLineId PK
        int InvoiceId FK
        int TrackId FK
        double UnitPrice
        int Quantity
    }
```

**Cómo se lee (en cristiano):**

- `artist` → `album`: 1 artista → **1 o más** álbumes
- `album` → `track`: 1 álbum → **1 o más** canciones
- `mediatype` → `track`: 1 tipo de medio → **1 o más** canciones
- `genre` → `track`: 1 género → **1 o más** canciones
- `playlist` → `playlist_track`: 1 playlist → **1 o más** canciones (vía tabla puente)
- `track` → `playlist_track`: 1 canción → **1 o más** playlists (vía tabla puente)
- `customer` → `invoice`: 1 cliente → **1 o más** facturas
- `invoice` → `invoice_line`: 1 factura → **1 o más** líneas
- `track` → `invoice_line`: 1 canción → **1 o más** líneas de factura
- `employee` → `customer`: 1 empleado → **1 o más** clientes (soporte)
- `employee` → `employee`: 1 empleado → **1 o más** empleados a su cargo (`ReportsTo`)

**Clave para entender el negocio:** los artistas tienen álbumes, los álbumes tienen canciones, las canciones se venden en las facturas (a través de `invoice_line`), y los clientes las compran. Las playlists son independientes: juntan canciones sin afectar ventas.

## ⚠️ SQLite vs PostgreSQL (diferencias clave)

| Concepto | PostgreSQL | SQLite |
|---|---|---|
| Instalación | Servidor completo | Solo un archivo `.db` |
| Conexión | host + puerto + usuario + contraseña | Elegir el archivo |
| Concatenar texto | `CONCAT(a, b)` | `a \|\| b` |
| Año de una fecha | `EXTRACT(YEAR FROM fecha)` | `strftime('%Y', fecha)` |
| Tipos estrictos | Sí | Flexibles (acepta casi cualquier cosa) |

El SQL de las dos hojas de prácticas es casi idéntico: lo que aprendés en una te sirve en la otra.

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

¡Éxitos y a practicar! 🎸