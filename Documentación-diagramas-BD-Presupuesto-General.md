# Sistema Financiero Integrado

## Universidad de Caldas

---

## Descripción

Este sistema modela la gestión financiera institucional integrando:

* Presupuesto general
* Nómina (gastos)
* Matrículas (ingresos)
* Proyectos especiales

Todos los módulos se conectan mediante el **código presupuestal**, permitiendo trazabilidad completa del flujo financiero.

---

## Navegación

* [[CORE – Presupuesto]]
* [[Tablas Maestras]]
* [[Módulo Nómina]]
* [[Módulo Matrículas]]
* [[Módulo Proyectos]]
* [[Relaciones del Modelo]]

---

## Arquitectura

El sistema sigue una arquitectura modular:

* CORE → Control presupuestal
* Módulos → Consumo o generación de recursos
* Puentes → Integración mediante `codigo_presupuestal`

---

# CORE – Presupuesto General

---

## Tabla: vigencia

Define los periodos presupuestales.

### Campos:

* **id_vigencia**: Identificador único de la vigencia
* **anio_vigencia**: Año fiscal (ej: 2026 - 2025)
* **fecha_inicio**: Fecha de inicio del periodo
* **fecha_fin**: Fecha de finalización
* **estado_vigencia**: Estado (abierta, cerrada, en ejecución)
* **fecha_apertura**: Fecha en que se habilita el presupuesto
* **fecha_cierre**: Fecha de cierre del periodo

### Auditoría:

* **created_at**: Fecha de creación
* **updated_at**: Fecha de actualización
* **created_by**: Usuario creador
* **updated_by**: Usuario que modifica
* **is_deleted**: Eliminación lógica

---

## Tabla: unidad_ejecutora

Representa las dependencias responsables del presupuesto.

### Campos:

* **id_unidad**: Identificador único
* **codigo_unidad**: Código institucional dependiendo del departamento (ej: cod. 10 pertenece a facultad IA e ingenierias)
* **nombre_unidad**: Nombre de la unidad o departamento

---

## Tabla: catalogo_jerarquico

Estructura jerárquica de los rubros.

### Campos:

* **id_catalogo**: Identificador
* **codigo_catalogo**: Código único del rubro
* **nombre_rubro**: Nombre del rubro
* **tam_catalogo**: Nivel jerárquico
* **id_padre**: Referencia al rubro padre

---

## Tabla: rubro_presupuestal

Define los rubros presupuestales.

### Campos:

* **id_rubro**: Identificador
* **codigo_catalogo**: Relación con catálogo - codigo unico del rubro
* **componente_presupuesto**
* **tipo_rubro**: ingreso o gasto
* **codigo_unidad_ejecutora**: Responsable del rubro

---

## Tabla: presupuesto

Contiene los valores presupuestales.

### Campos:

* **id_presupuesto**: Identificador
* **codigo_presupuestal**: Código del rubro
* **apropiacion_inicial**: Valor aprobado inicialmente
* **presupuesto_vigente**: Valor actualizado
* **id_vigencia**: Relación con vigencia

---

# Tablas Maestras

---

## Tabla: tipo_centro_costo

Clasificación de centros de costo.

### Campos:

* **id_tipo**: Identificador
* **nombre**: Tipo (posgrado, pregrado, etc.)

---

## Tabla: centro_costo

Unidad donde ocurre el gasto o ingreso.

### Campos:

* **id_centro_costo**: Identificador
* **id_tipo**: Relación con tipo
* **nombre**: Nombre del centro
* **codigo_proyecto**: Código asociado / usado en matriculas

---

## Tabla: municipio

Ubicación geográfica.

### Campos:

* **id_municipio**: Código del municipio
* **nombre_municipio**: Nombre del municipio

---

# Módulo de Nómina (Gasto)

---

## Tabla: concepto_nomina

Catálogo de conceptos de nómina.

### Campos:

* **id_concepto**: Identificador único
* **codigo_imputacion**: Código presupuestal asociado
* **nombre**: Nombre del concepto

---

## Tabla: presupuesto_nomina

Registra los gastos de nómina.

### Campos:

* **id_presupuesto_nomina**: Identificador
* **id_centro_costo**: Unidad que ejecuta el gasto
* **id_concepto**: Tipo de gasto
* **id_vigencia**: Periodo
* **valor_apropiado**: Valor asignado
* **fecha_registro**: Fecha del registro

---

## Tabla: presupuesto_planeacion (PUENTE)

Conecta nómina con el presupuesto.

### Campos:

* **id_concepto**: Concepto de nómina
* **codigo_presupuestal**: Rubro presupuestal relacionado

---

# Módulo de Matrículas (Ingreso)

---

## Tabla: ingresos_matricula

Registra ingresos por matrículas.

### Campos:

* **id_ingreso_matricula**: Identificador
* **id_municipio**: Ubicación del estudiante
* **id_vigencia**: Periodo
* **id_centro_costo**: Programa académico
* **codigo_presupuestal**: Rubro que recibe el ingreso
* **cohorte**: Grupo académico (ej: 2025-1, 2026-2)
* **descuento**: Valor descontado
* **numero_estudiantes**: Cantidad de estudiantes

---

# Módulo de Proyectos Especiales

---

## Tabla: proyecto_especial

Define proyectos institucionales.

### Campos:

* **id_proyecto_especial**: Identificador
* **nombre**: Nombre del proyecto
* **codigo_proyecto**: Código interno
* **descripcion**: Detalle del proyecto

---

## Tabla: presupuesto_proyecto_especial

Registra valores del proyecto.

### Campos:

* **id**: Identificador
* **id_vigencia**: Periodo
* **id_proyecto_especial**: Proyecto
* **codigo_dane**: Código externo
* **descripcion_dane**: Descripción
* **valor**: Monto
* **tipo**: ingreso o gasto

---

## Tabla: proyecto_especial_catalogo (PUENTE)

Relación con el presupuesto.

### Campos:

* **id**: Identificador
* **codigo_dane**: Código del proyecto
* **codigo_presupuestal**: Rubro asociado

---
