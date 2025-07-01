<h1 id="inicio">Indotroduccion</h1>

La **Capa de Servicios** (`services`) es un componente fundamental del sistema **Capybara Films**, responsable de encapsular la lógica de negocio central y orquestar los flujos de trabajo clave de la aplicación. Actúa como un intermediario vital entre la interfaz de usuario y la capa de acceso a datos, asegurando que las operaciones se realicen de manera consistente y validada.

Dentro de esta capa, se distinguen dos clases principales que colaboran para ofrecer una funcionalidad robusta:

* **CineServices**: Orquesta el proceso completo de reserva de cine, gestionando las interacciones con el usuario y aplicando las reglas de negocio principales.

* **ServicioValidacion**: Se encarga de la validación exhaustiva de los datos de entrada del usuario y la gestión del ciclo de vida de los clientes (búsqueda y registro).

A continuación, se detalla la arquitectura, funcionalidades y responsabilidades de cada uno de estos servicios.

## 📖 Contenido: 
* [CineServices](#cineservices)
* [ServicioValidacion](#serviciovalidacion)


<h1 align="center" id="cineservices"> CineServices </h1>

El subsistema `CineServices` proporciona la capa de lógica de negocio central para el sistema. Se encarga específicamente de las interacciones con el usuario, la orquestación del flujo de trabajo de reserva y la aplicación de las reglas de negocio. Este documento cubre la clase `CineServices` y su papel en la gestión de la experiencia completa de reserva de cine, desde la verificación del cliente hasta la reserva final.

<h1> 1. Propósito y Alcance</h1>

La clase `CineServices` es el orquestador principal de las operaciones del cine. Sus responsabilidades clave incluyen:

* **Orquestación del Flujo de Reserva**: Coordina todos los pasos del proceso de reserva, desde la selección de la película hasta la finalización.

* **Gestión de Interacciones con el Usuario**: Maneja las entradas y salidas en la consola, guiando al usuario a través del proceso.

* **Aplicación de Reglas de Negocio**: Asegura que todas las operaciones cumplan con las reglas definidas del negocio (ej., butacas disponibles, validación de datos).

* **Coordinación de Componentes**: Interactúa con los servicios de validación y los objetos de acceso a datos (DAOs) para ejecutar las operaciones.

<h1> 2. Visión General de la Arquitectura de Servicios</h1>

La clase `CineServices` sirve como el orquestador principal para las operaciones del cine, coordinando entre los componentes de la interfaz de usuario, los servicios de validación y los objetos de acceso a datos.

```mermaid
graph TD
    subgraph Capa de Servicios
        CS[CineServices]
        SV[ServicioValidacion]
    end

    subgraph Capa de Acceso a Datos
        ClienteDAO[ClienteDAO]
        PeliculaDAO[PeliculaDAO]
        SalaDAO[SalaDAO]
        ButacaDAO[ButacaDAO]
        CandyDAO[CandyDAO]
    end

    subgraph Entidades de Dominio
        Cliente[Cliente]
        Pelicula[Pelicula]
        Sala[Sala]
        Butaca[Butaca]
        Ubicacion[Ubicacion]
        TipoCandy[TipoCandy]
        TipoButaca[TipoButaca]
    end

    CS --> SV
    CS --> ClienteDAO
    CS --> PeliculaDAO
    CS --> SalaDAO
    CS --> ButacaDAO
    CS --> CandyDAO

    ClienteDAO --> Cliente
    PeliculaDAO --> Pelicula
    SalaDAO --> Sala
    ButacaDAO --> Butaca
    ButacaDAO --> Ubicacion
    ButacaDAO --> TipoButaca
    CandyDAO --> TipoCandy
```
## Arquitectura de Integración de `CineServices`

La clase `CineServices` se inicializa con la capacidad de entrada/salida de la consola y coordina todas las operaciones de reserva a través de la delegación de métodos a DAOs especializados, al tiempo que aplica reglas de negocio y patrones de interacción con el usuario.

<h1> 3. Gestión del Flujo de Trabajo Principal</h1>

## Proceso de Verificación del Cliente
El flujo de trabajo de verificación del cliente maneja tanto el inicio de sesión de clientes existentes como el registro de nuevos clientes a través de un proceso integrado.

```mermaid
sequenceDiagram
    participant User as Usuario
    participant CS as CineServices
    participant SV as ServicioValidacion
    participant CD as ClienteDAO

    User->>CS: verificar_y_validar_cliente()
    CS->>User: Solicitar entrada de DNI
    User->>CS: Proporcionar DNI
    CS->>SV: Validar formato DNI
    SV-->>CS: Resultado validación

    alt Cliente existe
        CS->>CD: buscar_por_dni(dni)
        CD-->>CS: Retornar objeto Cliente
        CS->>User: Dar la bienvenida al cliente existente
    else Cliente no encontrado
        CS->>User: Ofrecer registro
        User->>CS: Aceptar registro
        CS->>User: Solicitar nombre
        User->>CS: Proporcionar nombre
        CS->>SV: es_nombre_valido(nombre)
        SV-->>CS: Resultado validación
        CS->>User: Solicitar apellido
        User->>CS: Proporcionar apellido
        CS->>SV: es_nombre_valido(apellido)
        SV-->>CS: Resultado validación
        CS->>User: Solicitar email
        User->>CS: Proporcionar email
        CS->>SV: Validación básica de email
        SV-->>CS: Resultado validación
        CS->>CD: crear_cliente(cliente)
        CD-->>CS: Cliente creado
        CS->>User: Registro exitoso
    end
```

### Secuencia de Verificación del Cliente:
El método verificar_y_validar_cliente() implementa un proceso integral de incorporación de clientes con validación de DNI, búsqueda de clientes existentes y un registro guiado de nuevos clientes que incluye la validación de nombre, apellido y correo electrónico.

## Selección de Película y Sala
El proceso de selección de película se integra con la disponibilidad de salas y la gestión de capacidad para asegurar opciones de reserva viables.

Método | Propósito | Validaciones Clave
-- | -- | --
elegir_pelicula() | Muestra las películas disponibles y maneja la selección. | Validación de rango, manejo de errores.
seleccionar_sala_y_entradas() | Asocia salas con películas y valida la capacidad. | Disponibilidad de butacas, límites de cantidad.
solicitar_cantidad_entradas() | Obtiene la cantidad de entradas deseada del usuario. | Validación numérica, números positivos.

##  Selección y Visualización de Butacas
El subsistema de selección de butacas proporciona una representación visual de la disposición de la sala y una reserva interactiva de butacas.

```mermaid
graph TD
    subgraph Datos de Dependencia
        BDAO[ButacaDAO]
        Sala[Sala]
        Butaca[Butaca]
        Ubicacion[Ubicacion]
        TipoButaca[TipoButaca]
    end

    subgraph Métodos de Apoyo
        MMB[mostrar_matriz_butacas]
        SUB[_solicitar_ubicacion]
        BDP[butaca_esta_disponible]
        GB[get_butaca]
        OPPC[obtener_precio_por_categoria]
    end

    subgraph Proceso de Selección de Butacas
        SSB[seleccionar_butacas]
    end

    SSB --> MMB
    SSB --> SUB
    SSB --> BDP
    SSB --> GB
    SSB --> OPPC

    MMB -- "requiere" --> BDAO
    MMB -- "requiere" --> Sala
    MMB -- "requiere" --> Butaca
    MMB -- "requiere" --> Ubicacion
    MMB -- "requiere" --> TipoButaca

    SUB -- "usa" --> MMB
    BDP -- "usa" --> Butaca
    GB -- "usa" --> Butaca
    OPPC -- "usa" --> TipoButaca
```
### Dependencias del Método de Selección de Butacas:
El flujo de trabajo de selección de butacas combina la visualización de la matriz con la selección interactiva de posiciones, la verificación de disponibilidad y las actualizaciones del estado de la base de datos para las butacas reservadas.

### Visualización de la Matriz de Butacas:
El método mostrar_matriz_butacas() crea una representación en cuadrícula de 12x12 de la disposición de los asientos de la sala. (Tu diagrama "Seat Matrix Rendering Flow" no tenía contenido, por lo que asumo que se refiere a este método y su descripción. Si tienes un diagrama específico para el "rendering flow", por favor, proporciónalo.)

## Sistema de Selección de Combos
El sistema de selección de combos proporciona un menú interactivo para la compra de productos de confitería utilizando definiciones de productos basadas en enumeraciones.

```mermaid
graph TD
    subgraph Flujo de Selección de Combos
        SC[seleccionar_combos]
    end

    SC --> TDC[TipoCandy enum]
    SC --> CD[CandyDAO]
    SC --> DM[Mostrar menú]
    DM --> UI[Entrada de usuario]
    UI --> VI[Validar entrada]
    VI --> AS[Añadir selección]
    AS --> RL{Repetir bucle?}
    RL -- "Sí" --> DM
    RL -- "No" --> Fin[Fin]
```

### Arquitectura de Selección de Combos:
El método seleccionar_combos() itera a través de los valores del enumerado TipoCandy para mostrar las opciones disponibles con sus precios, manejando selecciones múltiples y la validación de entrada.

<h1> Integración de Datos </h1>

##  Coordinación de DAOs
La clase CineServices se integra con múltiples objetos de acceso a datos (DAOs) para realizar operaciones de negocio complejas.

DAO | Métodos que lo Utilizan en CineServices | Propósito
-- | -- | --
ClienteDAO | verificar_y_validar_cliente() | Búsqueda y creación de clientes.
PeliculaDAO | elegir_pelicula() | Acceso al catálogo de películas.
SalaDAO | seleccionar_sala_y_entradas() | Asociaciones sala-película.
ButacaDAO | mostrar_matriz_butacas(), seleccionar_butacas() | Gestión de butacas y actualizaciones de estado.
CandyDAO | seleccionar_combos() | Inventario de productos de confitería.

## Gestión del Estado de las Entidades
La capa de servicio gestiona los cambios de estado de las entidades, particularmente para las reservas de butacas:

```python
# Patrón de actualización del estado de la butaca desde seleccionar_butacas()
butaca_seleccionada.set_estado(False)
butaca_dao.actualizar_estado(butaca_seleccionada.id_butaca, False)
```
Este patrón asegura que tanto el estado del objeto en memoria como la persistencia en la base de datos permanezcan sincronizados durante el proceso de reserva.

## Métodos de `CineServices`

| Método                           | Descripción                                                                 |
|----------------------------------|-----------------------------------------------------------------------------|
| `verificar_y_validar_cliente()`  | Verifica si el cliente existe o lo registra manualmente.                   |
| `elegir_pelicula()`              | Muestra películas disponibles y permite elegir una.                        |
| `seleccionar_sala_y_entradas()`  | Muestra salas disponibles y solicita cantidad de entradas.                 |
| `seleccionar_butacas()`          | Permite seleccionar butacas para las entradas compradas.                   |
| `mostrar_matriz_butacas()`       | Visualiza la disposición de butacas en una sala.                           |
| `seleccionar_combos()`           | Muestra el menú de combos y permite seleccionar varios.                    |
| `solicitar_cantidad_entradas()`  | Pregunta al usuario cuántas entradas desea comprar.                        |
| `butaca_esta_disponible()`       | Verifica si una butaca está libre o ocupada.                               |
| `get_butaca()`                   | Retorna una butaca según su ubicación (fila y columna).                    |
| `_solicitar_ubicacion()`         | Solicita una fila y columna para ubicar la butaca.                         |
| `obtener_precio_por_categoria()` | Retorna el precio de una butaca según su categoría.                        |
| `limpiar_pantalla()`             | Limpia la pantalla de la consola para mejorar la experiencia visual.       |



#### Métodos de `ServicioValidacion`

| Método                         | Tipo      | Descripción                                                                 |
|--------------------------------|-----------|-----------------------------------------------------------------------------|
| [`buscar_o_registrar_cliente()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L19) | Instancia | Interactúa con la base de datos para registrar o buscar un cliente por DNI.|
| [`es_solo_digitos()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L87)            | Estático  | Similar a `es_numero()`. Verifica si una cadena contiene solo dígitos.     |
| [`es_numero()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L92)                  | Estático  | Verifica si el dato ingresado es un número. Equivale a `isdigit()`.        |
| [`es_nombre_valido()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L97)           | Estático  | Verifica que el nombre solo tenga letras y espacios.                       |

---

<h1 align="center" id="serviciovalidacion">ServicioValidacion</h1>

Esta clase proporciona funcionalidades de validación de entrada, registro de clientes y servicios de integridad de datos utilizados en toda la aplicación CapybaraFilms. Esta capa de servicio asegura que todos los datos proporcionados por el usuario cumplan con los requisitos de negocio antes de ser procesados y maneja el flujo de trabajo completo de validación del cliente, desde la búsqueda hasta el registro.

<h1> 1. Arquitectura Central de Validación</h1>

La clase `ServicioValidacion` sirve como el servicio de validación principal, integrando la búsqueda de clientes, el registro y la validación de entradas en una interfaz de servicio unificada.

## Resumen de la Integración del Servicio

```mermaid
graph TD
    subgraph Capa de Aplicación
        A[main.py]
    end

    subgraph Capa de Servicios
        B[ServicioValidacion]
        C[CineServices]
    end

    subgraph Capa de Acceso a Datos
        D[ClienteDAO]
    end

    subgraph Capa de Dominio
        E[Cliente Entity]
    end

    subgraph Infraestructura
        F[DatabaseConnection]
    end

    A --> C
    C --> B
    B --> D
    D --> F
    D --> E
 
```

<h1>2. Flujo de Trabajo de Validación y Registro de Clientes</h1>

La responsabilidad principal de `ServicioValidacion` es gestionar el flujo de trabajo de validación del cliente a través del método `buscar_o_registrar_cliente`, el cual maneja tanto la búsqueda de clientes existentes como el registro de nuevos clientes.

## Proceso de Validación del Cliente

```mermaid
graph TD
    BOC[buscar_o_registrar_cliente(dni)] --> BPD[cliente_dao.buscar_por_dni(dni)]
    BPD --> ClienteExists{¿Cliente existe?}

    ClienteExists -- "Sí" --> REC[Retornar Cliente existente]
    ClienteExists -- "No" --> PR[Solicitar registro al usuario]

    PR --> UserWantsToRegister{¿Usuario desea registrarse?}
    UserWantsToRegister -- "No" --> RN[Retornar None]
    UserWantsToRegister -- "Sí" --> VNI[Validar entrada de nombre]

    VNI --> IsNombreValido{¿es_nombre_valido(nombre)?}
    IsNombreValido -- "No" --> VNI
    IsNombreValido -- "Sí" --> VAI[Validar entrada de apellido]

    VAI --> IsApellidoValido{¿es_nombre_valido(apellido)?}
    IsApellidoValido -- "No" --> VAI
    IsApellidoValido -- "Sí" --> VEI[Validar entrada de email]

    VEI --> IsEmailValid{¿Email contiene @ y termina .com?}
    IsEmailValid -- "No" --> VEI
    IsEmailValid -- "Sí" --> CCE[Crear entidad Cliente]

    CCE --> CDCliente[cliente_dao.crear_cliente()]
    CDCliente --> CDbuscar[cliente_dao.buscar_por_dni()]
    CDbuscar --> RNC[Retornar nuevo Cliente]

```

<h1> 3. Métodos de Validación de Entrada</h1>
El servicio proporciona varios métodos de validación estática para garantizar la integridad de los datos en diferentes tipos de entrada.

Método | Propósito | Lógica de Validación
-- | -- | --
es_solo_digitos(cadena) | Validación numérica | Utiliza str.isdigit() para verificar que la entrada contiene solo dígitos.
es_numero(cadena) | Validación numérica alternativa | Equivalente a es_solo_digitos().
es_nombre_valido(cadena) | Validación de nombre/texto | Normalización Unicode + validación de caracteres alfabéticos.

## Proceso de Validación de Nombres (`es_nombre_valido`)

diagrama

El método `es_nombre_valido` implementa la normalización Unicode para manejar correctamente caracteres especiales y acentos, asegurando una validación consistente a través de diferentes codificaciones de caracteres.

<h1>4. Dependencias e Integración del Servicio</h1>
La clase `ServicioValidacion` se integra con múltiples componentes del sistema para proporcionar servicios de validación completos.

## Arquitectura de Dependencias

```mermaid
graph TD
    subgraph Core Workflow
        BOC[buscar_o_registrar_cliente]
    end

    subgraph Validation Methods
        ESN[es_nombre_valido]
        ESD[es_solo_digitos]
        ESNUm[es_numero]
    end

    subgraph ServicioValidacion
        SV[ServicioValidacion]
    end

    subgraph External Libraries
        Uni[unicodedata]
    end

    subgraph ServicioValidacion Dependencies
        DC[DatabaseConnection]
        CDAO[ClienteDAO]
        C[Cliente]
    end

    SV --> BOC
    SV --> ESN
    SV --> ESD
    SV --> ESNUm

    ESN --> Uni[Unicode normalization]
    BOC --> DC
    BOC --> CDAO
    CDAO --> C
```

<h1>5. Inicialización y Manejo de Errores</h1>

El constructor del servicio inicializa la conectividad con la base de datos y maneja las fallas de inicialización de manera elegante:

* Crea una instancia de `DatabaseConnection` para el acceso a la base de datos.
* Inicializa `ClienteDAO` para las operaciones de datos del cliente.
* Implementa manejo de errores (`try-catch`) para fallas de inicialización.
* Proporciona mensajes de error descriptivos para la resolución de problemas de conectividad.

<h1>6. Reglas de Negocio de Validación</h1>

El servicio implementa reglas de validación de negocio específicas para el sistema de reserva de cine:

## 6.1. Reglas de Validación de Correo Electrónico

* Debe contener exactamente un símbolo `@`.
* Debe terminar con la extensión `.com`.
* Validación de formato básico sin patrones de expresiones regulares complejos.

## 6.2. Reglas de Validación de Nombres

* Soporta caracteres Unicode y acentos a través de la normalización.
* Permite espacios dentro de los nombres (eliminados durante la verificación de validación).
* Requiere solo caracteres alfabéticos después de la eliminación de espacios.
* Maneja correctamente conjuntos de caracteres internacionales.

## 6.3. Reglas de Registro de Clientes

* La unicidad del DNI se aplica mediante la búsqueda en la base de datos.
* Todos los campos del cliente (`nombre`, `apellido`, `email`) deben pasar la validación.
* El registro requiere el consentimiento explícito del usuario.
* Un registro fallido impide la continuación del proceso de reserva.