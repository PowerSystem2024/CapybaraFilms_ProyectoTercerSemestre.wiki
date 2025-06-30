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
        -_conectar() : : void
        -_validar_conexion_activa() : : void
        +manejar_cursor() : : contextmanager
        +ejecutar_consulta(consulta, valores) : : void
        +obtener_datos(consulta, valores) : : list
        +cerrar_conexion() : : void
    }
    class psycopg2 {
        +OperationalError
        +DatabaseError
        +connect()
    }

    DatabaseConnection "usa" --> psycopg2
```