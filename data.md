![arquitc](https://github.com/user-attachments/assets/85686a6b-4e1a-40da-a049-2f796ad59096)

<h1 id="inicio">🎯 Introducción</h1>

Este documento detalla la infraestructura de conectividad a la base de datos proporcionada por la clase `DatabaseConnection`. Esta clase actúa como el componente central para la integración con PostgreSQL en el sistema **Capybara Films**, manejando la gestión de conexiones, el procesamiento de transacciones, la ejecución de consultas y la recuperación de errores para todas las operaciones de base de datos a lo largo de la aplicación.

## 📖 Contenido: 

* [1. Configuración de la Conexión](#config)
* [2. Arquitectura de la Clase DatabaseConnection](#arquitectura)    
* [3. Gestión del Ciclo de Vida de la Conexión](#gestiondelciclo)  
* [4. Manejo de Transacciones](#manejo)  
* [5. Interfaz de Ejecución de Consultas](#interfaz)  
* [6. Ejemplos de Uso de DatabaseConnection en los DAOs](#ejemplos) 
* [7. Manejo de Errores y Recuperación](#manejodeerrores)  
* [8. Integración con la Arquitectura del Sistema](#integracion)

---
<h1 align="center">📄 DatabaseConnection.py</h1>

<h1 id="config"> 1. Configuración de la Conexión</h1>

La clase `DatabaseConnection` está configurada para conectarse a una base de datos **PostgreSQL** alojada en **Railway**. Los parámetros de conexión están codificados en el constructor e incluyen el nombre de la base de datos, las credenciales de usuario, el host y la información del puerto.

Parámetro | Valor Predeterminado | Propósito
--|---|--
`database`  |  railway | Nombre de la base de datos objetivo
`user`  | postgres  |  Cuenta de usuario de la base de datos
`password` | [hardcoded] | Credencial de autenticación
`host` | turntable.proxy.rlwy.net | Nombre de host del proxy de Railway
`port` | 44390 | Puerto del proxy de Railway

La configuración de la conexión se almacena en una estructura de diccionario en [`CapybaraFilms/data/DatabaseConnection`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L18-L24) y se utiliza a lo largo del ciclo de vida de la conexión.

## 🔸 Desempaquetado de Config 
  
El método `_conectar()` utiliza el operador de desempaquetado `**` para pasar los parámetros de configuración a `psycopg2.connect()`.  
  
**¿Por qué se usa `**self.config`?**  
- **Flexibilidad**: Permite pasar todos los parámetros del diccionario como argumentos nombrados  
- **Mantenibilidad**: Si se agregan nuevos parámetros al diccionario, no es necesario modificar la llamada a `connect()`  
- **Legibilidad**: Evita tener que especificar cada parámetro individualmente en la llamada  
  
Esto es equivalente a escribir:  
```python  
psycopg2.connect(  
    database=self.config["database"],  
    user=self.config["user"],   
    password=self.config["password"],  
    host=self.config["host"],  
    port=self.config["port"]  
)
```

---

<h1 id="arquitectura">2. Arquitectura de la Clase DatabaseConnection</h1>

La clase `DatabaseConnection` encapsula la lógica de conexión y las operaciones básicas con la base de datos, utilizando la biblioteca `psycopg2` para la interacción con **PostgreSQL**.

```mermaid
classDiagram
    class DatabaseConnection {
        -connection: psycopg2.connection
        -cursor: psycopg2.cursor
        -config: dict
        +init(database, user, password, host, port)
        -_conectar() : void
        -_validar_conexion_activa() : void
        +manejar_cursor()  : contextmanager
        +ejecutar_consulta(consulta, valores) : void
        +obtener_datos(consulta, valores) : list
        +cerrar_conexion() : void
    }
    class psycopg2 {
        +OperationalError
        +DatabaseError
        +connect()
    }

    DatabaseConnection "usa" --> psycopg2
```

## 🔸 Atributos Clave:
* `connection` : Objeto de conexión con la base de datos (`psycopg2.connection`).

* `cursor`: Objeto cursor para ejecutar consultas (`psycopg2.cursor`).

* `config`: Diccionario que almacena los parámetros de configuración de la conexión.

## 🔸 Métodos Clave:
* `__init__(self, database, user, password, host, port)`: Constructor de la clase, inicializa la configuración de la conexión.

* `_conectar(self)`: Método privado para establecer la conexión inicial con la base de datos y obtener un cursor.

* `_validar_conexion_activa(self)`: Método privado para verificar la salud de la conexión y reconectar si es necesario.

* `manejar_cursor(self)`: Gestor de contexto (`contextmanager`) para operaciones transaccionales y gestión automática del cursor.

* `ejecutar_consulta(self, consulta, valores)`: Ejecuta consultas SQL que no devuelven resultados (INSERT, UPDATE, DELETE).

* `obtener_datos(self, consulta, valores)`: Ejecuta consultas SQL que devuelven resultados (SELECT).

* `cerrar_conexion(self)`: Cierra de forma segura la conexión y el cursor de la base de datos.

---

<h1 id="gestiondelciclo">3. Gestión del Ciclo de Vida de la Conexión</h1>

Esta sección abarca el manejo completo de la conexión a la base de datos, desde el establecimiento inicial hasta la limpieza final de recursos, proporcionando una visión integral del ciclo de vida de la conexión en el sistema Capybara Films.

## 🔸 Establecimiento de la Conexión

La clase `DatabaseConnection` se inicializa automáticamente con los parámetros de conexión a PostgreSQL alojado en Railway. La configuración se almacena en un diccionario que incluye todos los parámetros necesarios para la conexión.

El proceso de conexión se ejecuta automáticamente durante la inicialización de la clase: [`DatabaseConnection.py:25-26`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L25-L26)

## 🔸 Validación y Recuperación de Conexión

El sistema implementa un mecanismo robusto de validación de conexión que verifica automáticamente el estado de la conexión antes de cada operación: [`DatabaseConnection.py:40-46`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L40-L46)

### Características de la validación:

* Detección automática de conexiones cerradas
* Reconexión transparente sin intervención del usuario
* Recreación del cursor cuando es necesario
* Logging informativo del proceso de reconexión

## 🔸 Gestión de Cursores y Contexto Transaccional

La gestión de cursores se realiza a través del gestor de contexto `manejar_cursor()`, que proporciona manejo automático de transacciones y limpieza de recursos: [`DatabaseConnection.py:48-60`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L48-L60)

### Funcionalidades del gestor de contexto:
* Validación automática de conexión antes de cada operación
* Commit automático en operaciones exitosas
* Rollback automático en caso de excepciones
* Recreación del cursor después de cada operación [`DatabaseConnection.py:59-60`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L59-L60)

### Recreación Automática del Cursor  
  
Una característica importante del gestor de contexto es que el cursor se recrea automáticamente después de cada operación. Esto asegura que cada operación de base de datos tenga un cursor limpio y evita problemas de estado entre transacciones consecutivas.  
  
**Beneficios de la recreación automática:**  
- Previene conflictos de estado entre operaciones  
- Garantiza que cada transacción tenga un cursor fresco  
- Mejora la robustez del sistema ante errores de cursor

## 🔸 Limpieza y Cierre de Recursos

El método `cerrar_conexion()` proporciona una limpieza segura y completa de todos los recursos de base de datos:

### Proceso de limpieza:

1. Cierre seguro del cursor con manejo de excepciones.
2. Cierre de la conexión principal.
3. Logging de confirmación de cierre exitoso.
4. Manejo de errores durante el proceso de limpieza.

<h2>🔸 Integración con el Sistema</h2>

La clase DatabaseConnection se integra con toda la arquitectura del sistema a través del patrón de inyección de dependencias. Una sola instancia de conexión es compartida entre todos los DAOs del sistema: [`main.py:20-26`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L20-L26)

### Patrón de uso en DAOs:

* Cada DAO recibe una instancia de `DatabaseConnection` en su constructor
* Los DAOs utilizan los métodos `ejecutar_consulta()` y `obtener_datos()` para interactuar con la base de datos
* El manejo de transacciones y conexiones es transparente para los DAOs

<h2>🔸 Beneficios del Diseño</h2>

Esta arquitectura de gestión del ciclo de vida proporciona:

* **Resiliencia**: Reconexión automática ante fallos de conexión
* **Consistencia**: Manejo transaccional automático con commit/rollback
* **Eficiencia**: Reutilización de conexiones y cursores
* **Simplicidad**: Interfaz transparente para los DAOs
* **Robustez**: Manejo integral de errores y limpieza de recursos

El diseño asegura que todas las operaciones de base de datos en el sistema **Capybara Films** sean confiables, eficientes y mantengan la integridad de los datos a través de un manejo automático y transparente del ciclo de vida de la conexión.

<h1 id="manejo">4. Manejo de Transacciones</h1>

La gestión de transacciones se implementa a través del gestor de contexto `manejar_cursor()`, que proporciona funcionalidad de `commit`/`rollback` automático. Esto asegura la consistencia de los datos en todas las operaciones de la base de datos.

<h2>🔸 Patrón de Gestión de Transacciones</h2>

```mermaid
graph TD
    Inicio[Inicio de Transacción] --> Validar[validar_conexion_activa]
    Validar --> Cursor[cursor = connection.cursor]
    Cursor --> Yield[yield cursor]
    Yield --> Ejecutar[Ejecutar SQL]

    Ejecutar -- "Excepción?" --> ExceptionCheck{Excepción?}
    ExceptionCheck -- "Sí" --> Rollback[connection.rollback]
    ExceptionCheck -- "No" --> Commit[connection.commit]

    Rollback --> Raise[raise exception]
    Raise --> CerrarCursor[cursor.close]
    Commit --> CerrarCursor

    CerrarCursor --> Fin[Fin de Transacción]

```

El gestor de contexto [`CapybaraFilms/data/DatabaseConnection.py:48-60`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L48-L60) maneja el ciclo de vida completo de la transacción, incluyendo el rollback automático en caso de excepciones y la gestión del cursor para operaciones subsiguientes.

---

<h1 id="interfaz">5. Interfaz de Ejecución de Consultas</h1>

La clase DatabaseConnection proporciona dos métodos principales para las operaciones de base de datos:

<h2 id="ejecucion">🔸 Ejecución de Comandos (ejecutar_consulta)</h2>

* **Propósito**: Se utiliza para operaciones `INSERT`, `UPDATE`, `DELETE` y otras operaciones que no devuelven resultados.

* **Comportamiento**: Este método maneja automáticamente la gestión de transacciones y el registro de errores.

```python
# Firma del método desde DatabaseConnection.py:62-75
def ejecutar_consulta(self, consulta, valores=None)
```
###### Fuente: [`DatabaseConnection.py:62-75`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L62-L75)


<h2 id="recuperacion">🔸 Recuperación de Datos (obtener_datos)</h2>

* **Propósito**: Se utiliza para consultas SELECT que devuelven conjuntos de resultados.

* **Comportamiento**: Este método devuelve una lista de tuplas que representan los resultados de la consulta.

```python
# Firma del método desde DatabaseConnection.py:77-91
def obtener_datos(self, consulta, valores=None)
```
###### Fuente: [`DatabaseConnection.py:77-91`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L77-L91)

<br>

Ambos métodos utilizan consultas parametrizadas para prevenir la inyección de SQL y aprovechan el gestor de contexto `manejar_cursor()` para garantizar la seguridad transaccional.

---

<h1 id="ejemplos">6. Ejemplos de Uso de DatabaseConnection en los DAOs</h1>

Aquí tienes ejemplos prácticos de cómo los diferentes DAOs utilizan `DatabaseConnection` en el sistema **Capybara Films**:

## 🔹 Ejemplo 1: Búsqueda de Cliente por DNI 

```python
# Ejemplo de uso en ClienteDAO - Búsqueda por DNI  
def buscar_por_dni(self, dni: str):  
    try:  
        sentencia = "SELECT id_cliente, dni, nombre, apellido, email FROM cliente WHERE dni = %s"  
        resultado = self.db.obtener_datos(sentencia, (dni,))  
        if resultado:  
            fila = resultado[0]  
            return Cliente(fila[0], fila[1], fila[2], fila[3], fila[4])  
        return None
```
Fuente: [`ClienteDAO.py:42-48`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/daos/ClienteDAO.py#L42-L48)

## 🔹 Ejemplo 2: Creación de Cliente con Validación 

```python
# Ejemplo de uso en ClienteDAO - Inserción de datos  
sentencia = """  
INSERT INTO cliente (dni, nombre, apellido, email)  
VALUES (%s, %s, %s, %s)  
RETURNING id_cliente  
"""  
valores = (cliente.dni, cliente.nombre, cliente.apellido, cliente.email)  
self.db.ejecutar_consulta(sentencia, valores)
```
Fuente: [`ClienteDAO.py:26-32`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/daos/ClienteDAO.py#L26-L32)

## 🔹 Ejemplo 3: Búsqueda de Butacas por Sala 
```python
# Ejemplo de uso en ButacaDAO - Consulta con parámetros  
def butacas_por_sala(self, id_sala: int):  
    try:  
        sentencia = "SELECT id_butaca, fila, columna, categoria, estado FROM butaca WHERE id_sala = %s"  
        resultado = self.db.obtener_datos(sentencia, (id_sala,))  
        return [Butaca(fila[0], fila[1], fila[2], fila[3], fila[4]) for fila in resultado]
```
###### Fuente: [`ButacaDAO.py:72-75`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/daos/ButacaDAO.py#L72-L75)

## 🔹 Ejemplo 4: Actualización de Estado de Butaca 

```python
# Ejemplo de uso en ButacaDAO - Actualización de datos  
def actualizar_estado(self, id_butaca: int, estado: bool):  
    try:  
        sentencia = "UPDATE butaca SET estado = %s WHERE id_butaca = %s"  
        self.db.ejecutar_consulta(sentencia, (estado, id_butaca))
```
###### Fuente: [`ButacaDAO.py:58-62`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/daos/ButacaDAO.py#L58-L62)

## 🔹 Ejemplo 5: Creación de Reserva con Transacciones Complejas 

```python
# Ejemplo de uso en ReservaDAO - Inserción con RETURNING  
sentencia = """  
INSERT INTO reserva (id_cliente, id_sala, fecha_hora)  
VALUES (%s, %s, NOW())  
RETURNING id_reserva  
"""  
valores = (id_cliente, id_sala)  
resultado = self.db.obtener_datos(sentencia, valores)
```
###### Fuente: [`ReservaDAO.py:40-47`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/daos/ReservaDAO.py#L40-L47)

## 🔹 Ejemplo 6: Búsqueda de Salas por Película 

```python
# Ejemplo de uso en SalaDAO - Consulta con filtro  
def buscar_por_pelicula(self, id_pelicula: int):  
    try:  
        sentencia = "SELECT id_sala, id_pelicula FROM sala WHERE id_pelicula = %s"  
        resultado = self.db.obtener_datos(sentencia, (id_pelicula,))
```
###### Fuente: [`SalaDAO.py:82-84`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/daos/SalaDAO.py#L82-L84)

## 🔸 Características Comunes en el Uso

1. **Consultas Parametrizadas**: Todos los DAOs utilizan parámetros (%s) para prevenir inyección SQL.

2. **Manejo de Excepciones**: Cada DAO implementa bloques `try-except` para capturar errores de base de datos.

3. **Construcción de Entidades**: Los resultados se convierten automáticamente en objetos de dominio usando desempaquetado de tuplas.

4. **Dos Métodos Principales**:

* `obtener_datos()`: Para consultas `SELECT` que devuelven resultados
* `ejecutar_consulta()`: Para operaciones `INSERT`, `UPDATE`, `DELETE`

Estos ejemplos demuestran cómo `DatabaseConnection` proporciona una interfaz consistente y segura para todas las operaciones de base de datos en el sistema.

---

<h1 id="manejodeerrores">7. Manejo de Errores y Recuperación</h1>

El sistema implementa un manejo de errores integral para las operaciones de base de datos, con manejo específico para diferentes tipos de excepciones de base de datos:

Tipo de Excepción | Estrategia de Manejo | Ubicación del Código
---|---|---
`OperationalError` | Registrar error, intentar reconexión  | [`DatabaseConnection.py:34-38`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L34-L38) <br> [`DatabaseConnection.py:70-71`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L70-L71)
`DatabaseError` | Registrar error, hacer rollback de la transacción | [`DatabaseConnection.py:72-73`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L72-L73)
`Generic Exception` | Registrar error, volver a lanzar para que el llamador lo maneje | [`DatabaseConnection.py:74-75`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L74-L75) <br> [`DatabaseConnection.py:89-91`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/data/DatabaseConnection.py#L89-L91)

El manejo de errores asegura que:

* Las fallas de conexión activan intentos automáticos de reconexión.

* Los errores de la base de datos resultan en un rollback de la transacción.

* Todos los errores se registran con mensajes descriptivos.

* Las excepciones se propagan correctamente al código que las invocó.

---

<h1 id="integracion">8. Integración con la Arquitectura del Sistema  </h1>
  
La clase `DatabaseConnection` actúa como el componente central de infraestructura en la arquitectura del sistema **Capybara Films**, proporcionando conectividad unificada a la base de datos para toda la capa de acceso a datos.  
  
## 🔸 Patrón de Inyección de Dependencias  
  
El sistema implementa un patrón de inyección de dependencias donde una sola instancia de `DatabaseConnection` es compartida entre todos los DAOs del sistema:  
  
```python  
# Inicialización centralizada en main.py  [header-3](#header-3)
db_connection = DatabaseConnection()  
cliente_dao = ClienteDAO(db_connection)  
pelicula_dao = PeliculaDAO(db_connection)  
sala_dao = SalaDAO(db_connection)  
butaca_dao = ButacaDAO(db_connection)  
reserva_dao = ReservaDAO(db_connection)  
candy_dao = CandyDAO(db_connection)
```

## 🔸 Beneficios Arquitecturales

* **Centralización de Recursos**: Una sola conexión compartida optimiza el uso de recursos de base de datos y simplifica la gestión de conexiones.

* **Consistencia Transaccional**: Todos los DAOs utilizan la misma infraestructura de transacciones, garantizando comportamiento uniforme.

* **Mantenibilidad**: Los cambios en la lógica de conexión se centralizan en una sola clase, facilitando el mantenimiento.

* **Escalabilidad**: El diseño permite futuras optimizaciones como pooling de conexiones sin afectar los DAOs existentes.

Esta integración asegura que `DatabaseConnection` sirva como la base sólida sobre la cual se construye toda la funcionalidad de persistencia del sistema de gestión de cine.

---

<div align="center"><a href="#inicio">⬆️ Volver arriba</a></div>