# Modelo de Datos y Diagrama ER — Sistema de Administración Presupuestal

Este documento propone un **modelo de datos para un sistema de gestión presupuestal universitario**, diseñado para reemplazar el manejo actual mediante archivos de Excel.

El modelo soporta programación presupuestal, control de apropiaciones, matriz fuente-uso, catálogo CICP, control por unidades ejecutoras y proyecciones de nómina.

---

## 1. Diagrama Entidad-Relación

```mermaid
erDiagram

VIGENCIA ||--o{ PRESUPUESTO : contiene
VIGENCIA ||--o{ NOMINA_PROYECCION : proyecta
VIGENCIA ||--o{ FUENTE_USO : aplica

UNIDAD_EJECUTORA ||--o{ PRESUPUESTO : administra
UNIDAD_EJECUTORA ||--o{ NOMINA_PROYECCION : proyecta

RUBRO ||--o{ PRESUPUESTO : clasifica
RUBRO ||--o{ FUENTE_USO : participa

TIPO_RUBRO ||--o{ RUBRO : clasifica

PRESUPUESTO ||--o{ MODIFICACION_PRESUPUESTAL : tiene

RUBRO_INGRESO ||--o{ FUENTE_USO : financia
RUBRO_GASTO ||--o{ FUENTE_USO : usa

VIGENCIA {
int id_vigencia PK
int anio
varchar estado
date fecha_aprobacion
}

TIPO_RUBRO {
int id_tipo_rubro PK
varchar nombre
varchar naturaleza
}

RUBRO {
int id_rubro PK
varchar codigo_cicp
varchar nombre
varchar descripcion
int nivel
int id_tipo_rubro FK
int id_rubro_padre FK
boolean es_terminal
}

UNIDAD_EJECUTORA {
int id_unidad PK
varchar codigo
varchar nombre
varchar tipo
varchar responsable
boolean activo
}

PRESUPUESTO {
int id_presupuesto PK
int id_vigencia FK
int id_unidad FK
int id_rubro FK
decimal apropiacion_inicial
decimal apropiacion_actual
decimal ejecutado
decimal comprometido
}

FUENTE_USO {
int id_fuente_uso PK
int id_vigencia FK
int id_rubro_ingreso FK
int id_rubro_gasto FK
decimal monto
}

MODIFICACION_PRESUPUESTAL {
int id_modificacion PK
int id_presupuesto FK
varchar tipo
decimal valor
date fecha
varchar documento_soporte
}

NOMINA_PROYECCION {
int id_nomina PK
int id_vigencia FK
int id_unidad FK
varchar tipo_nomina
int numero_personas
decimal valor_total
}
```

---

## 2. Resumen de Tablas del Modelo

| Tabla | Propósito | Relaciones clave |
|---|---|---|
| `VIGENCIA` | Define el año fiscal y su estado | 1:N con `PRESUPUESTO`, `FUENTE_USO`, `NOMINA_PROYECCION` |
| `TIPO_RUBRO` | Clasifica rubros por naturaleza | 1:N con `RUBRO` |
| `RUBRO` | Catálogo jerárquico CICP | N:1 con `TIPO_RUBRO`; autorrelación por `id_rubro_padre`; 1:N con `PRESUPUESTO` |
| `UNIDAD_EJECUTORA` | Dependencias responsables del gasto | 1:N con `PRESUPUESTO` y `NOMINA_PROYECCION` |
| `PRESUPUESTO` | Apropiaciones por vigencia, unidad y rubro | N:1 con `VIGENCIA`, `UNIDAD_EJECUTORA`, `RUBRO`; 1:N con `MODIFICACION_PRESUPUESTAL` |
| `FUENTE_USO` | Matriz ingreso-gasto de financiación | N:1 con `VIGENCIA`; referencia rubro ingreso y rubro gasto |
| `MODIFICACION_PRESUPUESTAL` | Historial de adiciones/reducciones/traslados | N:1 con `PRESUPUESTO` |
| `NOMINA_PROYECCION` | Proyección de costos de personal | N:1 con `VIGENCIA` y `UNIDAD_EJECUTORA` |

---

## 3. Diccionario de Datos

### Tabla: `VIGENCIA`

Representa el año fiscal del presupuesto institucional.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_vigencia` | PK | Identificador único de la vigencia presupuestal |
| `anio` | int | Año fiscal del presupuesto |
| `estado` | varchar | Estado del presupuesto (`borrador`, `aprobado`, `cerrado`) |
| `fecha_aprobacion` | date | Fecha de aprobación del presupuesto |

### Tabla: `TIPO_RUBRO`

Define la naturaleza del rubro presupuestal.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_tipo_rubro` | PK | Identificador del tipo de rubro |
| `nombre` | varchar | Nombre del tipo de rubro |
| `naturaleza` | varchar | Naturaleza contable (`Ingreso` / `Gasto`) |

### Tabla: `RUBRO`

Catálogo jerárquico basado en el **Catálogo Integrado de Clasificación Presupuestal (CICP)**.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_rubro` | PK | Identificador del rubro |
| `codigo_cicp` | varchar | Código oficial del rubro |
| `nombre` | varchar | Nombre del rubro |
| `descripcion` | text | Descripción detallada |
| `nivel` | int | Nivel jerárquico dentro del catálogo |
| `id_tipo_rubro` | FK | Tipo de rubro |
| `id_rubro_padre` | FK | Rubro superior en la jerarquía |
| `es_terminal` | boolean | Indica si permite ejecución presupuestal |

### Tabla: `UNIDAD_EJECUTORA`

Dependencias responsables de ejecutar presupuesto.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_unidad` | PK | Identificador de la unidad |
| `codigo` | varchar | Código institucional |
| `nombre` | varchar | Nombre de la dependencia |
| `tipo` | varchar | Tipo (`académica`, `administrativa`, `fondo especial`) |
| `responsable` | varchar | Ordenador del gasto |
| `activo` | boolean | Estado de la unidad |

### Tabla: `PRESUPUESTO`

Tabla central del sistema. Contiene las apropiaciones presupuestales.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_presupuesto` | PK | Identificador del registro |
| `id_vigencia` | FK | Vigencia presupuestal |
| `id_unidad` | FK | Unidad ejecutora |
| `id_rubro` | FK | Rubro presupuestal |
| `apropiacion_inicial` | decimal | Valor aprobado inicialmente |
| `apropiacion_actual` | decimal | Valor actualizado |
| `ejecutado` | decimal | Valor ejecutado |
| `comprometido` | decimal | Valor comprometido |

### Tabla: `FUENTE_USO`

Representa la matriz fuente-uso del presupuesto.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_fuente_uso` | PK | Identificador |
| `id_vigencia` | FK | Vigencia |
| `id_rubro_ingreso` | FK | Rubro de ingreso |
| `id_rubro_gasto` | FK | Rubro de gasto |
| `monto` | decimal | Valor financiado |

### Tabla: `MODIFICACION_PRESUPUESTAL`

Registra cambios realizados al presupuesto.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_modificacion` | PK | Identificador |
| `id_presupuesto` | FK | Registro presupuestal afectado |
| `tipo` | varchar | Tipo de modificación |
| `valor` | decimal | Valor de la modificación |
| `fecha` | date | Fecha |
| `documento_soporte` | varchar | Documento legal que respalda |

### Tabla: `NOMINA_PROYECCION`

Permite proyectar los costos de personal por vigencia.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_nomina` | PK | Identificador |
| `id_vigencia` | FK | Vigencia fiscal |
| `id_unidad` | FK | Unidad ejecutora |
| `tipo_nomina` | varchar | Tipo de nómina |
| `numero_personas` | int | Número estimado de funcionarios |
| `valor_total` | decimal | Costo total proyectado |

---

## 4. Ventajas del Modelo

| # | Ventaja |
|---|---|
| 1 | Control de apropiaciones presupuestales |
| 2 | Registro de compromisos y ejecución |
| 3 | Matriz de financiación ingreso-gasto |
| 4 | Trazabilidad de modificaciones |
| 5 | Análisis histórico del presupuesto |
| 6 | Generación de reportes institucionales |

---

## 5. Consulta Ejemplo

### Presupuesto total por unidad ejecutora

```sql
SELECT unidad.nombre,
       SUM(apropiacion_actual)
FROM presupuesto
JOIN unidad_ejecutora unidad
  ON presupuesto.id_unidad = unidad.id_unidad
GROUP BY unidad.nombre;
```

---

## 6. Módulos del Sistema Presupuestal

| # | Módulo |
|---|---|
| 1 | Catálogo CICP |
| 2 | Programación presupuestal |
| 3 | Matriz fuente-uso |
| 4 | Ejecución presupuestal |
| 5 | Modificaciones presupuestales |
| 6 | Proyección de nómina |
| 7 | Reportes institucionales |
| 8 | Control de equilibrio presupuestal |

---
