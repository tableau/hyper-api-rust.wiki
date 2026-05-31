# Row Mapping: Four Forms

When querying Hyper, there are four ways to map result rows into Rust values —
from fully manual to fully automatic. Each form is a strict superset of the one
before it: start with the simplest that fits your situation.

The examples all use the same schema:

```sql
CREATE TABLE products (
    id       INT         NOT NULL,
    name     TEXT        NOT NULL,
    price    DOUBLE PRECISION NOT NULL,
    in_stock BOOLEAN     NOT NULL
)
```

---

## Form 1 — Manual streaming (lowest level)

`Connection::execute_query` returns a `Rowset` that you drain chunk by chunk.
Column access is positional (`row.get(0)`) and returns `Option<T>`.

This is the right choice when you need streaming (constant memory for huge
result sets), want to process rows without allocating a `Vec`, or are building
infrastructure that works with arbitrary schemas.

```rust
use hyperdb_api::{Connection, CreateMode, HyperProcess, Result};

fn main() -> Result<()> {
    let hyper = HyperProcess::new(None, None)?;
    let conn = Connection::new(&hyper, "products.hyper", CreateMode::DoNotCreate)?;

    let mut result = conn.execute_query(
        "SELECT id, name, price, in_stock FROM products ORDER BY id",
    )?;

    while let Some(chunk) = result.next_chunk()? {
        for row in &chunk {
            // Positional access — column order must match the SELECT list.
            let id:       Option<i32>    = row.get(0);
            let name:     Option<String> = row.get(1);
            let price:    Option<f64>    = row.get(2);
            let in_stock: Option<bool>   = row.get(3);

            println!(
                "{:>2}  {:<10}  ${:.2}  in_stock={}",
                id.unwrap_or(-1),
                name.unwrap_or_default(),
                price.unwrap_or(0.0),
                in_stock.unwrap_or(false),
            );
        }
    }
    Ok(())
}
```

**Trade-offs:** Maximum control and minimum allocations. Column indices are
fragile — a reordered `SELECT` silently breaks the mapping. All values come
back as `Option<T>`, so you handle nullability at every call site.

---

## Form 2 — Named access with `fetch_all` + `Row::get_by_name`

`Connection::fetch_all` collects every row into a `Vec<Row>`. Access each field
by name with `row.get_by_name("col")`, which returns `Result<T>` (error on NULL
or missing column).

Use this when you want name-based safety without defining a struct — good for
one-off scripts, exploration, or when the struct would only be used in one place.

```rust
use hyperdb_api::{Connection, CreateMode, HyperProcess, Result};

fn main() -> Result<()> {
    let hyper = HyperProcess::new(None, None)?;
    let conn = Connection::new(&hyper, "products.hyper", CreateMode::DoNotCreate)?;

    let rows = conn.fetch_all(
        "SELECT id, name, price, in_stock FROM products ORDER BY id",
    )?;

    for row in &rows {
        // Named access — column order in the SELECT doesn't matter.
        let id:       i32    = row.get_by_name("id")?;
        let name:     String = row.get_by_name("name")?;
        let price:    f64    = row.get_by_name("price")?;
        let in_stock: bool   = row.get_by_name("in_stock")?;

        println!(
            "{:>2}  {:<10}  ${:.2}  in_stock={}",
            id, name, price, in_stock,
        );
    }
    Ok(())
}
```

**Trade-offs:** Column order independence and `Result<T>` on every access (NULL
→ error, missing column → error). The name-to-index lookup is a linear scan per
call — fine for small result sets, but for large ones prefer Form 3 or 4 which
build the lookup once.

---

## Form 3 — Manual `FromRow` impl + `fetch_all_as`

Implement `FromRow` on your struct, then call `Connection::fetch_all_as::<T>`.
The engine builds the column-name → index map once per query and hands every
`from_row` call a `RowAccessor` that reuses it — a single `HashMap` lookup
per field instead of a linear scan.

Use this when you need a named struct but can't use derive (generic struct, custom
mapping logic, non-matching field/column names without `rename`, etc.).

```rust
use hyperdb_api::{
    Connection, CreateMode, FromRow, HyperProcess, Result, RowAccessor,
};

#[derive(Debug)]
struct Product {
    id:       i32,
    name:     String,
    price:    f64,
    in_stock: bool,
}

impl FromRow for Product {
    fn from_row(row: RowAccessor<'_>) -> Result<Self> {
        Ok(Product {
            id:       row.get("id")?,
            name:     row.get("name")?,
            price:    row.get("price")?,
            in_stock: row.get("in_stock")?,
        })
    }
}

fn main() -> Result<()> {
    let hyper = HyperProcess::new(None, None)?;
    let conn = Connection::new(&hyper, "products.hyper", CreateMode::DoNotCreate)?;

    let products: Vec<Product> = conn.fetch_all_as(
        "SELECT id, name, price, in_stock FROM products ORDER BY id",
    )?;

    for p in &products {
        println!(
            "{:>2}  {:<10}  ${:.2}  in_stock={}",
            p.id, p.name, p.price, p.in_stock,
        );
    }
    Ok(())
}
```

**Trade-offs:** Explicit control — you see every field mapping, can add
transformation logic, and can map columns to differently-named fields. The
downside is boilerplate: adding or renaming a field means updating the `impl`
block by hand. Form 4 removes that boilerplate.

---

## Form 4 — `#[derive(FromRow)]` (simplest)

Add `#[derive(FromRow)]` to the struct. The proc-macro generates the same
`FromRow` impl as Form 3 — field names are matched to column names by default,
and `Option<T>` fields use `get_opt` (NULL → `None`) instead of `get` (NULL → error).

Use `#[hyperdb(rename = "col_name")]` when a field name doesn't match its
column name, or `#[hyperdb(index = N)]` for positional access.

```rust
use hyperdb_api::{
    Connection, CreateMode, FromRow, HyperProcess, Result,
};

// The derive generates: impl FromRow for Product { fn from_row(...) { ... } }
// Each field maps to the column with the same name.
#[derive(Debug, FromRow)]
struct Product {
    id:       i32,
    name:     String,
    price:    f64,
    in_stock: bool,
}

fn main() -> Result<()> {
    let hyper = HyperProcess::new(None, None)?;
    let conn = Connection::new(&hyper, "products.hyper", CreateMode::DoNotCreate)?;

    let products: Vec<Product> = conn.fetch_all_as(
        "SELECT id, name, price, in_stock FROM products ORDER BY id",
    )?;

    for p in &products {
        println!(
            "{:>2}  {:<10}  ${:.2}  in_stock={}",
            p.id, p.name, p.price, p.in_stock,
        );
    }
    Ok(())
}
```

**Trade-offs:** Zero boilerplate — add or rename a struct field and the mapping
updates automatically. Use Form 3 when you need custom logic in `from_row`; use
Form 4 for everything else.

### Attribute reference

| Attribute | Effect |
|---|---|
| *(none)* | Field `foo` maps to column `"foo"` |
| `#[hyperdb(rename = "col")]` | Field maps to column `"col"` |
| `#[hyperdb(index = N)]` | Field maps to column at position `N` (positional, not named) |
| Field type `Option<T>` | NULL → `None`; non-NULL decoded as `T` |
| Field type `T` (non-Option) | NULL → error; non-NULL decoded as `T` |

---

## Form 5 — Streaming `FromRow` mapping (planned)

> **Not yet available.** Tracked in [issue #91](https://github.com/tableau/hyper-api-rust/issues/91).

Forms 1–4 leave a gap: there is currently no way to combine streaming
(constant memory, O(chunk\_size)) with automatic struct mapping via `FromRow`
or `#[derive(FromRow)]`. `fetch_all_as` is the only public API that wires
`FromRow`, but it calls `fetch_all` first — collecting **all rows** into a
`Vec<Row>` before any mapping happens.

When [#91](https://github.com/tableau/hyper-api-rust/issues/91) is implemented,
`Connection` (and `AsyncConnection`) will gain a `stream_as` method:

```rust
// Planned API — not yet available
let iter = conn.stream_as::<Product>(
    "SELECT id, name, price, in_stock FROM products ORDER BY id",
)?;
for result in iter {
    let p: Product = result?;
    println!("{:>2}  {:<10}  ${:.2}  in_stock={}", p.id, p.name, p.price, p.in_stock);
}
```

The implementation will build the column-name → index map once from the first
chunk's schema and reuse it for every row, keeping memory at O(chunk\_size)
regardless of how many rows the query returns. The async equivalent will return
`impl Stream<Item = Result<T>>`.

Until then, the workaround for streaming millions of rows is Form 1 (positional
`row.get(N)`) or Form 2 (`row.get_by_name("col")` — name-safe but a linear
scan per field per row).

---

## Choosing a form

| Need | Use |
|---|---|
| Streaming / billion-row result sets, no struct | Form 1 (`execute_query` + `next_chunk`) |
| Ad-hoc access, no struct needed | Form 2 (`fetch_all` + `get_by_name`) |
| Named struct, custom mapping logic | Form 3 (`impl FromRow` manually) |
| Named struct, fields match columns | Form 4 (`#[derive(FromRow)]`) |
| Streaming + named struct (constant memory) | Form 5 — [planned in #91](https://github.com/tableau/hyper-api-rust/issues/91) |

For scalar values (a single `COUNT(*)`, `MAX`, etc.), use
[`fetch_scalar`](https://docs.rs/hyperdb-api/latest/hyperdb_api/struct.Connection.html#method.fetch_scalar)
instead — it skips the struct entirely.

Also with forms 3, 4 and future 5, if a new column is added anywhere in the table, the code will still work without an issue. 
