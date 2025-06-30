<h1 id=""database">DatabaseConnection - Infraestructura de Conectividad a la Base de Datos</h1>

Este documento detalla la infraestructura de conectividad a la base de datos proporcionada por la clase `DatabaseConnection`. Esta clase actúa como el componente central para la integración con PostgreSQL en el sistema **Capybara Films**, manejando la gestión de conexiones, el procesamiento de transacciones, la ejecución de consultas y la recuperación de errores para todas las operaciones de base de datos a lo largo de la aplicación.

<h1 id="config"> Configuración de la Conexión</h1>

La clase `DatabaseConnection` está configurada para conectarse a una base de datos **PostgreSQL** alojada en **Railway**. Los parámetros de conexión están codificados en el constructor e incluyen el nombre de la base de datos, las credenciales de usuario, el host y la información del puerto.

Parámetro | Valor Predeterminado | Propósito
--|---|--
`database`  |  "railway" | Nombre de la base de datos objetivo
`user`  | "postgres"  |  Cuenta de usuario de la base de datos
`password` | [hardcoded] | Credencial de autenticación
`host` | "turntable.proxy.rlwy.net" | Nombre de host del proxy de Railway
`port` | "44390" | Puerto del proxy de Railway

La configuración de la conexión se almacena en una estructura de diccionario en `CapybaraFilms/data/DatabaseConnection.py:18-24` y se utiliza a lo largo del ciclo de vida de la conexión.

<h1 id="arquitectura">Arquitectura de la Clase DatabaseConnection</h1>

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

### Atributos Clave:
`connection` : Objeto de conexión con la base de datos (`psycopg2.connection`).

`cursor`: Objeto cursor para ejecutar consultas (`psycopg2.cursor`).

`config`: Diccionario que almacena los parámetros de configuración de la conexión.

### Métodos Clave:
`__init__(self, database, user, password, host, port)`: Constructor de la clase, inicializa la configuración de la conexión.

`_conectar(self)`: Método privado para establecer la conexión inicial con la base de datos y obtener un cursor.

`_validar_conexion_activa(self)`: Método privado para verificar la salud de la conexión y reconectar si es necesario.

`manejar_cursor(self)`: Gestor de contexto (contextmanager) para operaciones transaccionales y gestión automática del cursor.

`ejecutar_consulta(self, consulta, valores)`: Ejecuta consultas SQL que no devuelven resultados (INSERT, UPDATE, DELETE).

`obtener_datos(self, consulta, valores)`: Ejecuta consultas SQL que devuelven resultados (SELECT).

`cerrar_conexion(self)`: Cierra de forma segura la conexión y el cursor de la base de datos.

<h1 id="gestion"> Gestión de Conexiones</h1>

El sistema de gestión de conexiones implementa el establecimiento, validación y recuperación automáticos de la conexión. El método `_conectar()` se encarga de la configuración inicial de la conexión, mientras que `_validar_conexion_activa()` asegura la salud de la conexión antes de las operaciones.

<h2 id="flujo"> Flujo de Vida de la Conexión</h2>

```mermaid
sequenceDiagram
    participant AL as Application Layer
    participant DC as DatabaseConnection
    participant PG as PostgreSQL

    AL->>DC: _init_0
    DC->>DC: _conectar
    DC->>PG: psycopg2.connect**config
    PG-->>DC: connection object
    DC->>PG: connection.cursor
    PG-->>DC: cursor object

    loop For each operation
        AL->>DC: ejecutar_consulta / obtener_datos
        DC->>DC: _validar_conexion_activa

        alt Connection is closed
            DC->>DC: reconnect (_conectar)
        end

        DC->>DC: manejar_cursor
        DC->>PG: execute query
        PG-->>DC: results
        DC-->>AL: results
    end

    AL->>DC: cerrar_conexion
    DC->>PG: cursor.close / connection.close

```

El sistema intenta automáticamente la reconexión cuando detecta una conexión cerrada (`CapybaraFilms/data/DatabaseConnection.py:40-46`), asegurando operaciones de base de datos resilientes a lo largo del ciclo de vida de la aplicación.

<h1 id="manejo"> Manejo de Transacciones</h1>

La gestión de transacciones se implementa a través del gestor de contexto `manejar_cursor()`, que proporciona funcionalidad de `commit`/`rollback` automático. Esto asegura la consistencia de los datos en todas las operaciones de la base de datos.

4.1. Patrón de Gestión de Transacciones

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

El gestor de contexto (`CapybaraFilms/data/DatabaseConnection.py:48-60`) maneja el ciclo de vida completo de la transacción, incluyendo el rollback automático en caso de excepciones y la gestión del cursor para operaciones subsiguientes.

<h1 id="interfaz"> Interfaz de Ejecución de Consultas</h1>
La clase DatabaseConnection proporciona dos métodos principales para las operaciones de base de datos:

<h2 id="ejecucion"> Ejecución de Comandos (ejecutar_consulta)</h2>

* **Propósito**: Se utiliza para operaciones `INSERT`, `UPDATE`, `DELETE` y otras operaciones que no devuelven resultados.

* **Comportamiento**: Este método maneja automáticamente la gestión de transacciones y el registro de errores.

```python
# Firma del método desde DatabaseConnection.py:62-75
def ejecutar_consulta(self, consulta, valores=None)
```

<h2 id="recuperacion">Recuperación de Datos (obtener_datos)</h2>

* **Propósito**: Se utiliza para consultas SELECT que devuelven conjuntos de resultados.

* **Comportamiento**: Este método devuelve una lista de tuplas que representan los resultados de la consulta.

```python
# Firma del método desde DatabaseConnection.py:77-91
def obtener_datos(self, consulta, valores=None)
```

<h2 id="consideraciones"> Consideraciones de los Métodos de Ejecución de Consultas</h2>

Ambos métodos utilizan consultas parametrizadas para prevenir la inyección de SQL y aprovechan el gestor de contexto manejar_cursor() para garantizar la seguridad transaccional.

<h1 id="maneja"> Manejo de Errores y Recuperación</h1>

El sistema implementa un manejo de errores integral para las operaciones de base de datos, con manejo específico para diferentes tipos de excepciones de base de datos:

Tipo de Excepción | Estrategia de Manejo | Ubicación del Código <br> (DatabaseConnection.py)
---|---|---
OperationalError | Registrar error, intentar reconexión  | 34-38, 70-71
DatabaseError | Registrar error, hacer rollback de la transacción | 72-73
Generic Exception | Registrar error, volver a lanzar para que el llamador lo maneje | 74-75, 89-91

El manejo de errores asegura que:

* Las fallas de conexión activan intentos automáticos de reconexión.

* Los errores de la base de datos resultan en un rollback de la transacción.

* Todos los errores se registran con mensajes descriptivos.

* Las excepciones se propagan correctamente al código que las invocó.

<h1 id="gestion">Gestión de Contexto</h1>

El método `manejar_cursor()` implementa el protocolo de gestión de contexto utilizando el decorador `@contextmanager`, proporcionando gestión automática de recursos para las operaciones de base de datos.


<h2 id="flujodetrabajodelgestordecontexto">Flujo de Trabajo del Gestor de Contexto</h2>

```mermaid
graph TD
    EnterContext[EnterContext] --> ValidateConnection[_validar_conexion_activa]
    ValidateConnection --> YieldCursor[yield cursor]
    YieldCursor --> ExecuteOperation[caller executes SQL]
    ExecuteOperation --> CheckException{operation complete}

    CheckException -- "no exception" --> Commit[connection.commit]
    CheckException -- "exception occurred" --> Rollback[connection.rollback]

    Rollback --> ReraisException[raise e]
    ReraisException --> CleanupCursor[cursor.close]

    Commit --> CleanupCursor
    CleanupCursor --> ReopenCursor[cursor = connection.cursor]
    ReopenCursor --> End[End]

```

Este patrón asegura que cada operación de base de datos tenga los límites de transacción y la limpieza de recursos adecuados, independientemente de si la operación tiene éxito o falla.

<h1> Gestión de Recursos</h1>

La clase `DatabaseConnection` proporciona una limpieza adecuada de los recursos a través del método `cerrar_conexion()`, que cierra de forma segura tanto el cursor como los objetos de conexión. Este método incluye manejo de errores para asegurar que la limpieza proceda incluso si las operaciones de cierre individuales fallan.

<h2>Proceso de Limpieza de Recursos</h2>

```mermaid
graph TD
    Inicio[cerrar_conexion] --> CursorExists{cursor exists?}
    CursorExists -- "Sí" --> CloseCursor[cursor.close]
    CursorExists -- "No" --> ConnectionExists{connection exists?}
    CloseCursor --> ConnectionExists

    ConnectionExists -- "Sí" --> CloseConnection[connection.close]
    ConnectionExists -- "No" --> End[Fin]
    CloseConnection --> End

    CloseCursor -- "Excepción" --> LogCursorError[Log error]
    CloseConnection -- "Excepción" --> LogConnectionError[Log error]

    End --> LogSuccess[Log: Conexión cerrada]
```
La estrategia de gestión de recursos incluye:

* Recreación automática del cursor después de cada operación.

* Cierre seguro de la conexión con manejo de excepciones.

* Validación de la conexión antes de cada operación.

* Limpieza adecuada en los bloques `finally`.