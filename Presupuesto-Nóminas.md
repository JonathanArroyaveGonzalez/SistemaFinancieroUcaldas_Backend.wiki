# 🗄️ Base de Datos y ETL - Presupuesto de Nóminas

Este directorio contiene la definición arquitectónica y los scripts de inicialización para la base de datos `db_nominas` (PostgreSQL).

## 🌟 Arquitectura de Datos

Hemos optado por un diseño altamente normalizado basado en un **Esquema de Estrella**, donde nuestra tabla de hechos central es `Presupuesto_Nomina`. Esto garantiza consultas eficientes y evita la desnormalización financiera.

* **Motor de Base de Datos:** PostgreSQL
* **Modelo Conceptual:** Puedes visualizar y editar el esquema usando el archivo `schema.dbml` en [dbdiagram.io](https://dbdiagram.io/).
<details>
<summary>🗺️ Ver código DBML (Diagrama)</summary>

```dbml
// ==========================================
// MODELO UNIFICADO DE NÓMINA Y PRESUPUESTO
// ==========================================

Table Vigencia {
  id_vigencia int [pk, increment]
  nombre varchar(100) [note: 'Ej: Proyección Presupuestal 2026']
  fecha_inicio date
  fecha_fin date
}

Table Tipo_Centro_Costo {
  id_tipo int [pk, increment]
  nombre varchar(100) [note: 'Ej: Posgrado, Pregrado, Supernumerarios']
}

Table Centro_Costo {
  id_centro_costo int [pk, increment]
  id_tipo int
  nombre varchar(150) [note: 'Ej: Doctorado en Ingeniería, o Planta Temporal']
}

Table Concepto_Nomina {
  id_concepto int [pk, increment]
  codigo_imputacion varchar(50) [note: 'Ej: 22310010102010101 (Puede ser nulo)']
  nombre varchar(150) [note: 'Ej: Sueldo básico, Aportes a pensión']
}

Table Presupuesto_Nomina {
  id_presupuesto int [pk, increment]
  id_centro_costo int
  id_concepto int
  id_vigencia int
  valor_apropiado decimal(15,2) [note: 'El monto en dinero']
  fecha_registro datetime [default: `now()`]
}

// ==========================================
// RELACIONES (FOREIGN KEYS)
// ==========================================

Ref: Centro_Costo.id_tipo > Tipo_Centro_Costo.id_tipo
Ref: Presupuesto_Nomina.id_centro_costo > Centro_Costo.id_centro_costo
Ref: Presupuesto_Nomina.id_concepto > Concepto_Nomina.id_concepto
Ref: Presupuesto_Nomina.id_vigencia > Vigencia.id_vigencia
```

</details>

## 🛠️ Archivos de Configuración

1.  **`crear_bd.py`**: Script de Python que utiliza `psycopg2` para crear la estructura relacional (5 tablas) mediante transacciones seguras (Commit/Rollback). Incluye la inserción inicial de los *Tipos de Centro de Costo*.
<details>
<summary>🐍 Ver script de creación (crear_bd.py)</summary>

   ```python
import psycopg2
from psycopg2 import Error
def crear_tablas():
    # 1. Credenciales de tu base de datos local PostgreSQL
    db_config = {
        "host": "localhost",
        "database": "db_nominas", 
        "user": "usuario",       
        "password": "contrasenia",
        "port": "5432"
    }

    # 2. Sentencias SQL actualizadas (Sin Categoria_Concepto)
    comandos_sql = (
        """
        CREATE TABLE IF NOT EXISTS Vigencia (
            id_vigencia SERIAL PRIMARY KEY,
            nombre VARCHAR(100) NOT NULL,
            fecha_inicio DATE,
            fecha_fin DATE
        )
        """,
        """
        CREATE TABLE IF NOT EXISTS Tipo_Centro_Costo (
            id_tipo SERIAL PRIMARY KEY,
            nombre VARCHAR(100) NOT NULL UNIQUE -- ¡OJO AQUÍ! Añadimos UNIQUE para que funcione el ON CONFLICT
        )
        """,
        """
        CREATE TABLE IF NOT EXISTS Centro_Costo (
            id_centro_costo SERIAL PRIMARY KEY,
            id_tipo INT REFERENCES Tipo_Centro_Costo(id_tipo) ON DELETE CASCADE,
            nombre VARCHAR(150) NOT NULL
        )
        """,
        """
        CREATE TABLE IF NOT EXISTS Concepto_Nomina (
            id_concepto SERIAL PRIMARY KEY,
            codigo_imputacion VARCHAR(50),
            nombre VARCHAR(150) NOT NULL
        )
        """,
        """
        CREATE TABLE IF NOT EXISTS Presupuesto_Nomina (
            id_presupuesto SERIAL PRIMARY KEY,
            id_centro_costo INT REFERENCES Centro_Costo(id_centro_costo) ON DELETE CASCADE,
            id_concepto INT REFERENCES Concepto_Nomina(id_concepto) ON DELETE CASCADE,
            id_vigencia INT REFERENCES Vigencia(id_vigencia) ON DELETE CASCADE,
            valor_apropiado DECIMAL(15,2) NOT NULL,
            fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
        """
    )

    conexion = None
    try:
        # 3. Conectarse a la base de datos
        print("Conectando a la base de datos PostgreSQL...")
        conexion = psycopg2.connect(**db_config)
        cursor = conexion.cursor()

        # 4. Ejecutar cada comando SQL en orden
        for comando in comandos_sql:
            cursor.execute(comando)
            
        # 5. Guardar los cambios (Commit)
        conexion.commit()
        print("¡Las 5 tablas se han creado exitosamente en PostgreSQL!")

        # 6. Insertar los Tipos de Centro de Costo de una vez
        cursor.execute("""
            INSERT INTO Tipo_Centro_Costo (nombre) 
            VALUES ('Pregrado Especial'), ('Posgrado'), ('Planta Temporal'), ('Nómina Supernumerarios')
            ON CONFLICT (nombre) DO NOTHING; -- Ahora especificamos el campo del conflicto
        """)
        conexion.commit()
        print("Tipos de Centro de Costo iniciales insertados o verificados.")

    except (Exception, Error) as error:
        # ¡ETL RESILIENTE! Si algo falla, echamos para atrás la transacción
        if conexion:
            conexion.rollback()
        print(f"Error al conectar o crear tablas en PostgreSQL: {error}")
    finally:
        # 7. Cerrar la conexión
        if conexion:
            cursor.close()
            conexion.close()
            print("Conexión a PostgreSQL cerrada.")

if __name__ == '__main__':
    crear_tablas()
```
</details>
   
2.  **`importar_datos.py`**: Nuestro script ETL principal. Utiliza `pandas` para transformar matrices financieras (Unpivot/Melt) y cuenta con un **Control de Cargas Financiero** que audita que el dinero extraído del Excel coincida exactamente con el dinero insertado en PostgreSQL.
<details>
<summary>🐍 Ver script ETL (importar_datos.py)</summary>

```python
import pandas as pd
import psycopg2
from psycopg2.extras import execute_values
import numpy as np

# ==========================================
# 1. CONFIGURACIÓN DE BASE DE DATOS
# ==========================================
DB_CONFIG = {
    "host": "localhost",
    "database": "db_nominas",
    "user": "usuario",
    "password": "contrasenia",
    "port": "5432"
}

def obtener_conexion():
    return psycopg2.connect(**DB_CONFIG)

# ==========================================
# 2. FUNCIONES AUXILIARES (Buscadores de IDs)
# ==========================================
def obtener_id_vigencia(cursor, nombre, anio):
    # Crea o recupera la vigencia
    cursor.execute("SELECT id_vigencia FROM Vigencia WHERE nombre = %s", (nombre,))
    res = cursor.fetchone()
    if res: return res[0]
    
    cursor.execute(
        "INSERT INTO Vigencia (nombre, fecha_inicio, fecha_fin) VALUES (%s, %s, %s) RETURNING id_vigencia",
        (nombre, f"{anio}-01-01", f"{anio}-12-31")
    )
    return cursor.fetchone()[0]

def obtener_id_centro(cursor, nombre_centro, id_tipo):
    # Crea o recupera el programa / centro de costo
    cursor.execute("SELECT id_centro_costo FROM Centro_Costo WHERE nombre = %s", (nombre_centro,))
    res = cursor.fetchone()
    if res: return res[0]
    
    cursor.execute(
        "INSERT INTO Centro_Costo (id_tipo, nombre) VALUES (%s, %s) RETURNING id_centro_costo",
        (id_tipo, nombre_centro)
    )
    return cursor.fetchone()[0]

def obtener_id_concepto(cursor, nombre_concepto, codigo=None):
    # Ya no hay categoría, nuestra entidad concepto es pura e independiente
    nombre_limpio = str(nombre_concepto).strip()
    cursor.execute("SELECT id_concepto FROM Concepto_Nomina WHERE nombre = %s", (nombre_limpio,))
    res = cursor.fetchone()
    if res: return res[0]
    
    cursor.execute(
        "INSERT INTO Concepto_Nomina (nombre, codigo_imputacion) VALUES (%s, %s) RETURNING id_concepto",
        (nombre_limpio, codigo)
    )
    return cursor.fetchone()[0]

# ==========================================
# 3. LÓGICA DE PROCESAMIENTO (ACTUALIZADA PARA EXCEL)
# ==========================================

def procesar_matriz_academica(ruta_excel, nombre_hoja, id_tipo, id_vigencia, fila_header):
    """Procesa Pregrado y Posgrado aplicando Control de Cargas Financiero"""
    print(f"\n--- Iniciando hoja '{nombre_hoja}' ---")
    conn = obtener_conexion()
    cursor = conn.cursor()
    
    # 1. Leer el Excel y limpiar
    df = pd.read_excel(ruta_excel, sheet_name=nombre_hoja, header=fila_header)
    columnas_validas = [col for col in df.columns if not str(col).startswith('Unnamed') and 'TOTAL' not in str(col).upper()]
    df = df[columnas_validas]
    df.rename(columns={df.columns[0]: 'Concepto'}, inplace=True)
    df = df.dropna(subset=['Concepto']) 
    
    # Unpivot (Melt)
    df_melted = df.melt(id_vars=['Concepto'], var_name='Programa', value_name='Valor')
    df_melted = df_melted.dropna(subset=['Valor'])
    
    # ==========================================
    # 📊 CONTROL DE CARGAS (Lo nuevo)
    # ==========================================
    inserciones = 0
    errores = 0
    dinero_esperado = 0.0
    dinero_cargado = 0.0
    
    for index, row in df_melted.iterrows():
        try:
            # Limpieza exhaustiva del valor financiero
            valor_crudo = str(row['Valor']).replace('$', '').replace(',', '').strip()
            valor = float(valor_crudo)
            
            if valor <= 0 or pd.isna(valor): continue
            
            # Sumamos lo que el Excel dice que DEBERÍA entrar
            dinero_esperado += valor
            
            id_centro = obtener_id_centro(cursor, str(row['Programa']).strip(), id_tipo)
            id_concepto = obtener_id_concepto(cursor, str(row['Concepto']).strip())
            
            cursor.execute("""
                INSERT INTO Presupuesto_Nomina (id_centro_costo, id_concepto, id_vigencia, valor_apropiado)
                VALUES (%s, %s, %s, %s)
            """, (id_centro, id_concepto, id_vigencia, valor))
            
            # Si el INSERT no falló, sumamos a lo que REALMENTE entró
            dinero_cargado += valor
            inserciones += 1
            
        except ValueError:
            pass # Ignoramos filas que sean subtotales en texto
        except Exception as e:
            errores += 1
            conn.rollback() # ¡Transacción segura!
            print(f"❌ Error en fila (Concepto: {row.get('Concepto')}, Valor: {row.get('Valor')}): {e}")
            
    conn.commit() # Consolidamos los cambios
    cursor.close()
    conn.close()
    
    # Reporte de Control de Cargas
    print(f"✅ ¡Éxito! {inserciones} registros insertados. ({errores} errores detectados).")
    print(f"💰 Control Financiero -> Dinero Esperado: {dinero_esperado:,.2f} | Dinero Cargado: {dinero_cargado:,.2f}")
    if round(dinero_esperado, 2) != round(dinero_cargado, 2):
        print("⚠️ ADVERTENCIA: Hay una diferencia de dinero. Revisa los errores o formatos en el Excel.")

def procesar_lista_global(ruta_excel, nombre_hoja, id_tipo, id_vigencia, fila_header, col_concepto, col_valor, col_codigo=None):
    """Procesa hojas de listas directas aplicando Control de Cargas Financiero"""
    print(f"\n--- Iniciando hoja '{nombre_hoja}' ---")
    conn = obtener_conexion()
    cursor = conn.cursor()
    
    # 1. Leer el Excel
    df = pd.read_excel(ruta_excel, sheet_name=nombre_hoja, header=fila_header)
    
    # ==========================================
    # 📊 CONTROL DE CARGAS FINANCIERO
    # ==========================================
    inserciones = 0
    errores = 0
    dinero_esperado = 0.0
    dinero_cargado = 0.0
    
    # 2. El Centro de Costo es global para toda la hoja
    id_centro = obtener_id_centro(cursor, nombre_hoja, id_tipo)
    
    for index, row in df.iterrows():
        try:
            # Validar que la celda del concepto no esté vacía
            if pd.isna(row.get(col_concepto)): continue
            
            concepto_nombre = str(row[col_concepto]).strip()
            
            # Ignorar filas de totales o encabezados repetidos
            if not concepto_nombre or 'TOTAL' in concepto_nombre.upper() or concepto_nombre.upper() == col_concepto.upper():
                continue
            
            # Limpiar y convertir el valor monetario
            valor_crudo = str(row.get(col_valor, 0)).replace('$', '').replace(',', '').strip()
            valor = float(valor_crudo)
            
            if valor <= 0 or pd.isna(valor): continue
            
            # Sumamos lo que el Excel dice que DEBERÍA entrar
            dinero_esperado += valor
            
            # Extraer el código de imputación (si la hoja lo tiene)
            codigo = str(row[col_codigo]).strip() if col_codigo and not pd.isna(row.get(col_codigo)) else None
            if codigo == 'nan': codigo = None
            
            # 3. Guardar en Base de Datos
            id_concepto = obtener_id_concepto(cursor, concepto_nombre, codigo)
            
            cursor.execute("""
                INSERT INTO Presupuesto_Nomina (id_centro_costo, id_concepto, id_vigencia, valor_apropiado)
                VALUES (%s, %s, %s, %s)
            """, (id_centro, id_concepto, id_vigencia, valor))
            
            # Si llegamos aquí, el INSERT fue exitoso. Sumamos a lo REALMENTE cargado.
            dinero_cargado += valor
            inserciones += 1
            
        except ValueError:
            pass # Ignoramos filas que sean texto
        except Exception as e:
            errores += 1
            conn.rollback() # Prevenir el bloqueo de Postgres
            print(f"❌ Error en fila ({concepto_nombre}): {e}")
            
    conn.commit()
    cursor.close()
    conn.close()
    
    # Reporte de Control de Cargas
    print(f"✅ ¡Éxito! {inserciones} registros insertados. ({errores} errores).")
    print(f"💰 Control Financiero -> Dinero Esperado: ${dinero_esperado:,.2f} | Dinero Cargado: ${dinero_cargado:,.2f}")
    if round(dinero_esperado, 2) != round(dinero_cargado, 2):
        print("⚠️ ADVERTENCIA: Hay una diferencia de dinero. Revisa los errores o formatos en el Excel.")

# ==========================================
# 4. EJECUCIÓN PRINCIPAL
# ==========================================
if __name__ == '__main__':
    # (Obtenemos IDs fijos de vigencia como en el código anterior...)
    conn = obtener_conexion()
    cursor = conn.cursor()
    id_vigencia_2026 = obtener_id_vigencia(cursor, "Proyección Presupuestal 2026", 2026)
    conn.commit()
    cursor.close()
    conn.close()

    # EL NOMBRE DE TU ARCHIVO ÚNICO
    archivo_excel = "Formato nominas.xlsx" 

    # 1. Procesar POSGRADO
    # Nota: El nombre de la hoja ("POSGRADO") debe ser EXACTAMENTE igual a como está en las pestañas de tu Excel
    procesar_matriz_academica(
        ruta_excel=archivo_excel, 
        nombre_hoja="POSGRADO", 
        id_tipo=2, 
        id_vigencia=id_vigencia_2026, 
        fila_header=3  # Fila donde están los nombres de los programas (0-indexed en pandas, ajusta si es necesario)
    )
    
    # 2. Procesar PREGRADO
    procesar_matriz_academica(
        ruta_excel=archivo_excel, 
        nombre_hoja="PREGRADO ESPECIAL", 
        id_tipo=1, 
        id_vigencia=id_vigencia_2026, 
        fila_header=1
    )

    print("\nProceso de matrices académicas finalizado.")

    # 3. Procesar PLANTA TEMPORAL (id_tipo = 3)
    # Según tus datos, el encabezado está en la fila 2 (índice 1) y las columnas se llaman "CONCEPTO" y "PROYECCIÓN 2026"
    procesar_lista_global(
        ruta_excel=archivo_excel, 
        nombre_hoja="PLANTA TEMPORAL", 
        id_tipo=3, 
        id_vigencia=id_vigencia_2026, 
        fila_header=1,
        col_concepto="CONCEPTO",
        col_valor="PROYECCIÓN 2026"
    )

    # 4. Procesar SUPERNUMERARIOS (id_tipo = 4)
    # ATENCIÓN: Verifica si la pestaña en tu Excel se llama "nominas supernumerario" o solo "SUPERNUMERARIOS" y ajústalo abajo.
    # Según tus datos, el encabezado está en la fila 3 (índice 2) y las columnas son "Descripción", "Apropiación Definitiva" e "Imputación".
    procesar_lista_global(
        ruta_excel=archivo_excel, 
        nombre_hoja="nominas supernumerario", # <--- CAMBIA ESTO AL NOMBRE EXACTO DE TU PESTAÑA EN EXCEL
        id_tipo=4, 
        id_vigencia=id_vigencia_2026, 
        fila_header=2,
        col_concepto="Descripción",
        col_valor="Apropiación Definitiva",
        col_codigo="Imputación"
    )
    
    print("\n🚀 ¡Proceso de importación total finalizado!")
```

</details>

## 🚀 Cómo ejecutar el entorno local

### Prerrequisitos
* Tener PostgreSQL instalado y corriendo en el puerto `5432`.
* Tener una base de datos vacía llamada `db_nominas`.
* Tener instalado Python 3.x y las librerías requeridas (`pip install pandas psycopg2 openpyxl`).

### Pasos de ejecución
1. Ejecuta la creación de tablas:
   ```bash
   python crear_bd.py

2. Asegúrate de tener el archivo Excel origen (Formato nominas.xlsx) en la misma ruta y ejecuta la carga de datos:
   ```bash
   python importar_datos.py
Nota: Verifica la consola al finalizar para confirmar el cuadre del control de cargas (Dinero Esperado vs. Dinero Cargado).