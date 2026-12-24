# Sistema de Gestión de Expensas (SQL Server)

Base de datos relacional desarrollada en **T-SQL (SQL Server)** para administrar consorcios, unidades funcionales, propietarios/inquilinos, proveedores, gastos ordinarios/extraordinarios y cobranza de expensas.

---

## ✨ Características principales

- **Modelado relacional completo** bajo el esquema `tpo` (consorcios, unidades funcionales, personas, proveedores, gastos, expensas, detalles y pagos).
- **Carga masiva transaccional (ETL en T-SQL):**
  - Stored Procedures dedicados para importar datos desde archivos **CSV, TXT y JSON**.
  - Script maestro (`main.sql`) con manejo de errores (`BEGIN TRY / BEGIN CATCH` y `ROLLBACK`) para garantizar integridad en la carga inicial.
- **Seguridad:** definición de roles y asignación de permisos diferenciados (`scripts/roles_permisos/`).
- **Reportes analíticos y optimización:**
  - Flujo de caja semanal (ordinario vs. extraordinario, promedio y acumulado con **Window Functions**).
  - Recaudación mensual por unidad funcional en tabla cruzada (**`PIVOT`**).
  - Recaudación desagregada y días entre pagos consecutivos (**`LAG`** + **`CTE`**) con salida en **XML** (`FOR XML AUTO`).
  - Top 5 meses de mayores gastos e ingresos y Top 3 propietarios con mayor morosidad.
  - Consulta de cotización del dólar (`API_dolar.sql`) e índices para optimización de reportes (`reportes_indices.sql`).

---

## 🛠️ Tecnologías utilizadas

- **Motor:** Microsoft SQL Server
- **Lenguaje:** T-SQL (Stored Procedures, Transacciones, CTEs, Window Functions, `PIVOT`, XML)
- **Fuentes de datos:** CSV, TXT, JSON

---

## 📁 Estructura del repositorio

```text
├── main.sql                        # Script principal de creación y carga transaccional
├── archivos_a_importar/            # Datasets de prueba (CSV, TXT, JSON)
└── scripts/
    ├── tablas/                     # DDL de creación de tablas
    ├── store_procedures/           # SPs de importación de consorcios, UF, pagos y gastos
    ├── roles_permisos/             # Creación de roles y permisos
    └── Reportes/                   # SPs de reportes, índices y consumo de cotización
```

---


