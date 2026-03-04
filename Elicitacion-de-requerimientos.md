# ANÁLISIS DE ESTRUCTURA PRESUPUESTAL

**Universidad de Caldas - Vigencia 2026**\
**Elicitación de Requerimientos para Sistema de Gestión Presupuestal**

------------------------------------------------------------------------

## 1. VISIÓN GENERAL DEL ARCHIVO EXCEL

El archivo **FUENTE_Y\_USOS_2026.xlsx** es el instrumento central de la
Universidad de Caldas para la programación y control del presupuesto
institucional.

| Hoja | Filas | Columnas | Propósito |
|------|-------|----------|----------|
| CCP INGRESOS 2026 | 6.704 | 41 | Catálogo completo de rubros de ingreso con codificación CICP |
| CCP GASTOS 2026 | 14.060 | 33 | Catálogo completo de rubros de gasto con codificación CICP |
| NOMINAS | 27 | 7 | Proyección de nóminas por tipo de vinculación |
| Fuente_Usos_2026 | 14.058 | 145 | Matriz fuente‑uso |
| Fuente_Usos_Ppto_2023 | 1.000 | 26 | Histórico comparativo |

------------------------------------------------------------------------

## 2. EL CÓDIGO PRESUPUESTAL CICP

El **Catálogo Integrado de Clasificación Presupuestal (CICP)** es el
sistema de codificación adoptado por la Universidad de Caldas según
resoluciones de la Contraloría General de la República.

Cada código se compone de **hasta 10 segmentos jerárquicos**.

------------------------------------------------------------------------

## 2.1 Estructura del Código de Ingresos

| Segmento | Nombre | Dígitos | Descripción |
|----------|--------|---------|-------------|
| 1 | Componente | 1 | Siempre 1 para ingresos |
| 2 | Estructura financiera | 1 | 1 Nivel Central / 2 Fondos |
| 3 | Tipo presupuesto | 1 | Comodín |
| 4 | Unidad ejecutora | 2 | Unidad institucional |
| 5 | Nivel rentístico | 2 | Origen ingreso |
| 6 | Subnivel | 2 | Subcategoría |
| 7 | Concepto | 2 | Tipo ingreso |
| 8 | Sección | 2 | Subdivisión |
| 9 | División | 2 | División |
| 10 | Recurso | Variable | Fuente específica |

------------------------------------------------------------------------

## 2.2 Estructura del Código de Gastos

| Segmento | Campo | Dígitos | Descripción |
|----------|-------|---------|-------------|
| 1 | Componente | 1 | Siempre 2 para gasto |
| 2 | Estructura | 1 | Nivel Central o Fondo |
| 3 | Tipo presupuesto | 1 | Func / Deuda / Inv |
| 4 | Unidad ejecutora | 2 | Dependencia |
| 5 | Agrupación | 2 | Tipo de gasto |
| 6 | Cuenta | 2 | Cuenta |
| 7 | Subcuenta | 2 | Subcuenta |
| 8 | Objeto | 2 | Objeto gasto |
| 9 | Ordinal | 2 | Detalle |
| 10 | Subordinal | 2 | Rubro terminal |

------------------------------------------------------------------------

## 3. TIPOS PRESUPUESTALES

### Ingresos

| Código | Denominación | Participación |
|--------|--------------|---------------|
| 11 | Nivel Central | 84% |
| 12 | Fondos Especiales | 16% |

### Gastos

| Tipo | Código |
|------|--------|
| Funcionamiento | 1 |
| Servicio de deuda | 2 |
| Inversión | 3 |

------------------------------------------------------------------------

## 4. HOJA FUENTE_Y\_USOS_2026

Representa una **matriz bidimensional** que cruza:

-   Rubros de gasto (filas)
-   Fuentes de ingreso (columnas)

Contiene **145 columnas y más de 14.000 filas**.

------------------------------------------------------------------------

## 5. HOJA NOMINAS

Proyección de costos de personal.

| Tipo de nómina | Descripción |
|---|---|
| Administrativa | Personal administrativo |
| Docentes planta | Tiempo completo y medio |
| Trabajadores oficiales | Convención colectiva |
| Docentes ocasionales | Hasta 11 meses |
| Catedráticos | Hora cátedra |
| Planta temporal | Nivel central |
| Supernumerarios | Reemplazos |

------------------------------------------------------------------------

## 6. MODELO DE BASE DE DATOS PROPUESTO

### Entidades principales

-   vigencia
-   unidad_ejecutora
-   rubro_ingreso
-   rubro_gasto
-   apropiacion_ingreso
-   apropiacion_gasto
-   fuente_uso
-   nomina_proyeccion
-   parametro_macro

### Diagrama Entidad-Relación

```mermaid
erDiagram
    VIGENCIA ||--o{ APROPIACION_INGRESO : "para el año"
    VIGENCIA ||--o{ APROPIACION_GASTO : "para el año"
    VIGENCIA ||--o{ FUENTE_USO : "en la vigencia"
    VIGENCIA ||--o{ NOMINA_PROYECCION : "proyecta"
    UNIDAD_EJECUTORA ||--o{ RUBRO_INGRESO : "ejecuta"
    UNIDAD_EJECUTORA ||--o{ RUBRO_GASTO : "ejecuta"
    RUBRO_INGRESO ||--o{ APROPIACION_INGRESO : "tiene"
    RUBRO_GASTO ||--o{ APROPIACION_GASTO : "tiene"
    RUBRO_GASTO ||--o{ FUENTE_USO : "se financia con"
    RUBRO_INGRESO ||--o{ FUENTE_USO : "financia"
    UNIDAD_EJECUTORA ||--o{ NOMINA_PROYECCION : "proyecta"

    VIGENCIA {
        int id_vigencia PK
        int anio UK
        string estado
    }
    
    UNIDAD_EJECUTORA {
        int id_unidad PK
        string codigo
        string nombre
        string tipo
    }
    
    RUBRO_INGRESO {
        int id_rubro PK
        string codigo_cicp
        string descripcion
        string tipo_rubro
    }
    
    RUBRO_GASTO {
        int id_rubro PK
        string codigo_cicp
        string descripcion
        string tipo_rubro
    }
    
    APROPIACION_INGRESO {
        int id_apropiacion PK
        int id_vigencia FK
        int id_rubro FK
        number monto_inicial
        number monto_actual
    }
    
    APROPIACION_GASTO {
        int id_apropiacion PK
        int id_vigencia FK
        int id_rubro FK
        number monto_inicial
        number monto_actual
    }
    
    FUENTE_USO {
        int id_fuente_uso PK
        int id_vigencia FK
        int id_rubro_gasto FK
        int id_rubro_ingreso FK
        number monto
    }
    
    NOMINA_PROYECCION {
        int id_nomina PK
        int id_vigencia FK
        int id_unidad FK
        string tipo_nomina
        number valor_proyectado
    }
```

------------------------------------------------------------------------

## 7. ESQUEMA SQL

``` sql
CREATE TABLE vigencia (
 id_vigencia SERIAL PRIMARY KEY,
 anio INT NOT NULL UNIQUE,
 estado VARCHAR(20) DEFAULT 'abierta'
);
```

``` sql
CREATE TABLE unidad_ejecutora (
 id_unidad SERIAL PRIMARY KEY,
 codigo VARCHAR(4),
 nombre VARCHAR(200),
 tipo VARCHAR(20)
);
```

``` sql
CREATE TABLE rubro_presupuestal (
 id_rubro SERIAL PRIMARY KEY,
 codigo_cicp VARCHAR(20),
 descripcion VARCHAR(500),
 tipo_rubro VARCHAR(10)
);
```

``` sql
CREATE TABLE apropiacion (
 id_apropiacion SERIAL PRIMARY KEY,
 id_vigencia INT,
 id_rubro INT,
 monto_inicial NUMERIC(20,2),
 monto_actual NUMERIC(20,2)
);
```

``` sql
CREATE TABLE fuente_uso (
 id_fuente_uso SERIAL PRIMARY KEY,
 id_vigencia INT,
 id_rubro_gasto INT,
 id_rubro_ingreso INT,
 monto NUMERIC(20,2)
);
```

------------------------------------------------------------------------

## 8. REQUERIMIENTOS FUNCIONALES

| ID | Requerimiento |
|----|---------------|
| RF01 | Gestionar catálogo CICP |
| RF02 | Cargar apropiaciones |
| RF03 | Registrar presupuesto final |
| RF04 | Gestionar matriz fuente‑uso |
| RF05 | Validar equilibrio presupuestal |
| RF06 | Transferencias fondos |
| RF07 | Proyección de nómina |
| RF08 | Control de techos presupuestales |
| RF09 | Identificar faltante presupuestal |
| RF10 | Generar reportes |

------------------------------------------------------------------------

## 9. CONCLUSIONES

1.  El CICP es una **estructura jerárquica de hasta 10 niveles**.
2.  La hoja Fuente‑Usos representa una **relación muchos‑a‑muchos**
    entre ingresos y gastos.
3.  Solo los **rubros terminales** deben permitir ejecución
    presupuestal.
4.  Debe mantenerse la separación **Nivel Central vs Fondos
    Especiales**.
5.  Las validaciones de equilibrio y destinación deben implementarse
    **como reglas del sistema**.

# 10 Requisitos Funcionales 
| Módulo                               | Descripción                             | Funcionalidades Clave                                                                                           |
| ------------------------------------ | --------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **1. Configuración del Presupuesto** | Estructura jerárquica del presupuesto   | Crear vigencias fiscales, definir niveles de clasificación (CICP), unidades ejecutoras, fuentes de financiación |
| **2. Programación Presupuestal**     | Proyección y asignación de recursos     | Techos presupuestales, asignación inicial, reservas presupuestales                                              |
| **3. Ingresos**                      | Gestión de todas las fuentes de ingreso | Proyección de ingresos, recaudo, transferencias, estampillas, derechos pecuniarios                              |
| **4. Gastos/Compromisos**            | Ejecución del gasto                     | CDP, RP, Obligaciones, Pagos, compromisos presupuestales                                                        |
| **5. Fondos Especiales**             | Gestión de fondos con autonomía         | Ingresos propios, transferencias al nivel central, ejecución independiente                                      |
| **6. Reportes y Control**            | Seguimiento y fiscalización             | Ejecución presupuestal, informes al CUPEF, Contraloría, indicadores                                             |
| **7. Modificaciones Presupuestales** | Traslados y adiciones                   | Modificaciones por resolución, traslados entre rubros, adiciones                                                |
| **8. Cierre y Liquidación**          | Procesos de fin de vigencia             | Conciliación, saldos, disponibilidades para siguiente vigencia                                                  |


------------------------------------------------------------------------

Documento técnico -- Sistema de Gestión Presupuestal\
Universidad de Caldas -- 2026
