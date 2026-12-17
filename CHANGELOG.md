# Changelog

All notable changes to Dbcube binaries will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v2.1.6] - 2026-12-17

Una condición sin valor ahora da error en vez de desaparecer. Actualiza en todas
las bases: antes, un valor que faltaba podía hacer que `delete()` vaciara la
tabla. Solo cambia el query-engine; el schema-engine sigue en v2.1.2.

### Query Engine
#### Fixed
- En PostgreSQL, MySQL y SQLite, un `where` con valor `undefined`, `null` o una
  lista vacía se descartaba y la consulta corría sin él:
  `where('id', '=', undefined).delete()` borraba todas las filas. Ahora `where`,
  `orWhere` y `having` dan error en ese caso, también dentro de grupos y de
  transacciones.
- Un `update()` o `delete()` cuyo WHERE queda sin condiciones (por ejemplo un
  `whereGroup()` vacío) da error en vez de afectar a todas las filas.
- MongoDB tiene las mismas comprobaciones, salvo `where(col, '=', null)`, que allí
  es válido: coincide con campos nulos o ausentes.

#### Changed
- Un filtro opcional escrito como `where('status', '=', req.query.status)` ahora
  falla si falta el valor. Agrega la condición solo cuando haya valor, y usa
  `whereNull()` para comparar con NULL.

## [v2.1.5] - 2026-12-17

Corrección de seguridad para MongoDB: los datos del request ya no pueden actuar
como operador. Actualiza si usas Dbcube con MongoDB. Solo cambia el query-engine;
el schema-engine sigue en v2.1.2.

### Query Engine
#### Security
- Un objeto como `{ "$ne": null }` en un valor de `where()` actuaba como operador
  y podía hacer coincidir cualquier documento. Ahora los operadores dentro de
  valores, listas y objetos anidados dan error, y la igualdad usa `$eq`.
- `$where` y `$expr` como nombre de columna se ejecutaban en el servidor. Ahora se
  rechazan en `where()`, `orderBy()` y `sum/avg/max/min`.
- Los valores que devuelve el motor (`$oid`, fechas, números, binarios) siguen
  sirviendo en la consulta siguiente: `where('_id', '=', fila._id)`.

#### Changed
- Pasar un operador a propósito, por ejemplo `where('age', '=', { $gt: 30 })`,
  ahora da error. Usa los operadores del builder o `raw()`.

## [v2.1.4] - 2026-12-17

Corrección de seguridad: un nombre de columna ya no puede inyectar SQL. Actualiza
si tu aplicación pasa alguna vez un nombre de columna que viene del request (un
filtro de búsqueda, una columna de orden). Solo cambia el query-engine; el
schema-engine sigue en v2.1.2.

### Query Engine
#### Security
- Los nombres de columna con `(` o espacios se copiaban crudos al SQL en WHERE,
  HAVING, ORDER BY, GROUP BY y JOIN ON, así que `where(filtro.nombre, '=', valor)`
  con un nombre como `(SELECT ...)` ejecutaba una subconsulta. Ahora esas columnas
  van siempre entre comillas, parte por parte, y lo que no es una columna llega
  como un nombre que la base rechaza. Los valores ya iban como parámetros.
- Los agregados simples que documenta `having()` (`COUNT(*)`, `SUM(tabla.col)`,
  `COUNT(DISTINCT col)`) siguen funcionando, con un patrón estricto y el
  argumento también entre comillas.
- El tipo y el operador de los JOIN, y la dirección de ORDER BY, se validan en el
  motor contra una lista fija.
- SQLite usa backticks: con comillas dobles, un nombre desconocido se leía como
  texto y no daba error.

#### Changed
- Pasar una expresión SQL como columna de WHERE, ORDER BY o GROUP BY (por ejemplo
  `where('LOWER(email)', ...)`) ahora da error de columna desconocida. Para eso,
  usa `db.raw()` con parámetros. `select()` y `selectRaw()` siguen aceptando
  expresiones: no los armes con datos del request.

## [v2.1.3] - 2026-12-14

SQL crudo con `?` y `$1` en todas las bases, y el motor deja de imprimir su
banner de inserción masiva en la salida de tu aplicación. Solo cambia el
query-engine; el schema-engine sigue en v2.1.2.

### Query Engine
#### Fixed
- `db.raw()` con placeholders `?` fallaba en PostgreSQL (desde la migración a
  `tokio-postgres` el SQL llegaba tal cual y PostgreSQL solo entiende `$n`); con
  `$n` fallaba en MySQL y SQLite. Ahora el motor reescribe los placeholders al
  estilo nativo de cada base, en consultas sueltas y dentro de transacciones:
  `?` → `$1, $2…` en PostgreSQL y `$n` → `?` en MySQL/SQLite, reordenando y
  repitiendo parámetros por índice. No toca cadenas, `$tag$…$tag$` ni
  comentarios, ni los operadores jsonb `?|` y `?&`.
- Las inserciones masivas imprimían `TURBO INSERT` en stdout en cada llamada;
  ahora esos mensajes solo salen con logs detallados.

## [v2.1.2] - 2026-12-10

Conexiones bajo demanda: un proceso sin tráfico ya no retiene conexiones, y una
conexión que cierra el servidor o la red se reemplaza sola en vez de dejar el
proceso dando `connection closed` hasta reiniciarlo (lo que, reinicio tras
reinicio, acababa agotando `max_connections`).

### Query Engine
#### Changed
- `minConnections` pasa a `0` por defecto (antes 2; SQLite 1) e
  `idleTimeoutMs` a `60000` (antes 1 h), en todos los motores. `idleTimeoutMs`
  se mantiene siempre por debajo de `sessionIdleTimeoutMs`.
- PostgreSQL: las conexiones compartidas se abren al necesitarlas (se reutiliza
  la libre y se abre otra solo si todas están ocupadas, hasta `maxConnections`)
  y se cierran tras `idleTimeoutMs` sin uso, también en el pool de
  transacciones. Se elimina el ping de keep-alive.
- PostgreSQL: se respeta el `application_name` de la URL (`<nombre>` y
  `<nombre>-tx`); sin él, `dbcube` / `dbcube-tx` como antes.
- MongoDB: `minConnections`, `maxConnections` e `idleTimeoutMs` se aplican al
  pool del driver.

#### Fixed
- PostgreSQL: una conexión compartida cerrada por el servidor, un proxy o la red
  se quedaba en el pool para siempre; ahora se reemplaza en la siguiente query.
- PostgreSQL: `minConnections`, `idleTimeoutMs` y `acquireTimeoutMs` se
  ignoraban.
- PostgreSQL: TCP keepalive (30 s / 10 s / 3 reintentos) para detectar en ~1 min
  un servidor o red caídos.

### Schema Engine
#### Fixed
- Las conexiones a PostgreSQL llevan nombre (`dbcube-schema`, o el
  `application_name` de la URL) y el pool se limita a 2 conexiones.

## [v2.1.0] - 2026-09-12

Primer release del stack **Data + AI**: los motores pasan a entender columnas
vectoriales. Recoge además todo lo de las líneas v1.1.2, v1.1.3 y v2.0.0, que
se construyeron pero nunca llegaron a publicarse, y los arreglos que salieron
al aplicar un esquema real de producción sobre PostgreSQL.

### Query Engine
#### Added
- `sessionIdleTimeoutMs`: las conexiones huérfanas se reciclan en lugar de
  acumularse (el caso que rompía contenedores en crash-loop). Por defecto
  300000 ms; en PostgreSQL se aplica como `SET idle_session_timeout`, y un ping
  periódico (timeout/3) mantiene vivas las sesiones en uso.

#### Note
- El motor no necesitó cambios para lo vectorial: los embeddings viajan por el
  camino `raw()` de siempre con casts `$n::text::vector`.

### Schema Engine
#### Added
- Tipos de columna `vector` y `blob` en `.cube`. Una columna `vector` se
  materializa en PostgreSQL como `vector(<dimension>)`, precedida de
  `CREATE EXTENSION IF NOT EXISTS vector` y seguida de un índice ANN
  (`hnsw` por defecto, o `ivfflat`) con la opclass derivada de la métrica:
  cosine → `vector_cosine_ops`, euclidean → `vector_l2_ops`,
  dotProduct → `vector_ip_ops`.
- Tabla de configuración `dbcube_vectors_config`: persiste dimensión, métrica,
  tipo de índice, columnas de origen (`from`), modelo y modo de sincronización
  por cada columna vectorial. Es lo que permite al ORM auto-embeber en
  insert/update sin que el usuario escriba el vector a mano.

#### Fixed
- **`defaultValue` en columnas boolean rompía PostgreSQL.** Se generaba
  `DEFAULT 0`, que PostgreSQL rechaza porque tiene un BOOLEAN real y no castea
  desde integer. Ahora emite `DEFAULT TRUE`/`DEFAULT FALSE` en PostgreSQL y
  mantiene `1`/`0` en MySQL y SQLite.
- **`@meta` sin `description` generaba SQL inválido.** El nombre de la tabla
  salía vacío y el motor emitía `CREATE TABLE  (...)`. `description` vuelve a
  ser opcional, las propiedades admiten cualquier orden, y un nombre ausente es
  ahora un error claro al parsear.
- `.dbcube/config.db` se crea siempre al ejecutar (antes faltaba en proyectos
  nuevos y rompía los triggers).
- Seeder de PostgreSQL, autoincrement y el orden de drop en `fresh`.

---

## [3.2.1] - 2025-12-10

### Query Engine
#### Fixed
- Fixed timestamp/datetime conversion returning null in MySQL
- Fixed timestamp/datetime conversion returning null in PostgreSQL
- Added proper chrono::NaiveDateTime and DateTime<Utc> handling

#### Changed
- Timestamps now returned in ISO format: `YYYY-MM-DD HH:MM:SS`
- UTC timestamps returned in RFC3339 format

### Schema Engine
#### Improved
- Better error messages for migration conflicts
- Enhanced foreign key constraint validation

### SQLite Engine
#### Optimized
- Performance improvements for large result sets
- Reduced memory footprint in long-running queries

---

## [3.2.0] - 2025-12-05

### Query Engine
#### Added
- Support for complex aggregations with GROUP BY
- Window functions support for PostgreSQL
- Enhanced JSON operations

### Schema Engine
#### Added
- Support for composite foreign keys
- Cascade delete/update options
- Auto-migration detection

### SQLite Engine
#### Added
- Native JSON1 extension support
- Full-text search (FTS5) integration

---

## [3.1.1] - 2025-11-20

### Query Engine
#### Fixed
- Connection pool leaks in high-concurrency scenarios
- Timeout handling for slow queries

### Schema Engine
#### Fixed
- Parser errors with special characters in table names
- Issues with nullable foreign keys

### SQLite Engine
#### Fixed
- Memory leaks in prepared statement cache
- Transaction rollback issues

---

## [3.1.0] - 2025-11-10

### Query Engine
#### Added
- Advanced aggregation functions (PERCENTILE, MEDIAN)
- Support for CTEs (Common Table Expressions)
- Improved query optimization

### Schema Engine
#### Added
- Enhanced `.table.cube` file parsing
- Support for custom constraints
- Index management

### SQLite Engine
#### Improved
- Transaction handling and ACID compliance
- Better prepared statement reuse

---

## [3.0.0] - 2025-10-25

### Query Engine
#### Added
- Initial release with MySQL, PostgreSQL, and SQLite support
- MongoDB integration
- Connection pooling with health checks
- Circuit breaker pattern for fault tolerance

### Schema Engine
#### Added
- Initial release
- Schema migration system
- Table creation from `.table.cube` files
- Foreign key management

### SQLite Engine
#### Added
- Initial release
- Full SQLite3 support
- Async query execution
- Prepared statement support

---

## Platforms Supported

All versions support the following platforms:
- Windows x64
- Windows ARM64
- Linux x64
- Linux ARM64
- macOS x64 (Intel)
- macOS ARM64 (Apple Silicon M1/M2)
