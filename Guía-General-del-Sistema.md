<div align="center" >

![banner-sistema](https://github.com/user-attachments/assets/ba019916-a643-4723-9dc9-83dc501f5bde)

</div>

<h1 id="inicio">🎯 Introducción</h1>

Bienvenido a la guía general de Capybara Films, donde vas a encontrar una explicación clara de cómo está construido este sistema, cuáles son sus partes principales, y cómo se relacionan entre sí para permitir la gestión de un cine desde la consola.

Esta guía está pensada para ayudarte a entender los fundamentos del sistema, tanto si eres un desarrollador como si simplemente quieres conocer cómo funciona todo "por dentro".

## Contenido: 

---

# 🏗️ Arquitectura general del Sistema

**Capybara Films** está construido siguiendo una arquitectura por capas, lo que significa que cada parte del sistema tiene una responsabilidad clara y separada. Esto ayuda a mantener el código ordenado, más fácil de mantener y expandir en el futuro.

En este proyecto se aplica el patrón **DAO** (Data Access Object), que permite separar el acceso a la base de datos del resto de la lógica del programa. También se usa una base de datos PostgreSQL para guardar toda la información relacionada a clientes, películas, reservas, etc.

El siguiente diagrama muestra cómo se relacionan las distintas capas del sistema:

```mermaid
graph TD
    subgraph **Capa de Presentación**
        A[🎬 main.py]
    end

    subgraph **Capa de Servicios**
        B[CineServices]
        C[ServicioValidacion]
    end

    subgraph **Capa de Acceso a Datos**
        D[📂 ClienteDAO]
        E[📂 PeliculaDAO]
        F[📂 SalaDAO]
        G[📂 ButacaDAO]
        H[📂 ReservaDAO]
        I[📂 CandyDAO]
    end

    subgraph **Capa de Persistencia**
        J[🛢️ DatabaseConnection]
        K[(PostgreSQL)]
    end

    A --> B
    A --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    D --> J
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K
```

## 🧱 Explicación por capas

**1. Capa de Presentación**
* Contiene `main.py`
* Es el punto de entrada de la app: recibe la interacción del usuario y comienza el flujo de reserva.

**2. Capa de Servicios y Validaciones**
* `CineServices` coordina todo el proceso: seleccionar película, butaca, combos, etc.
* `ServicioValidacion` se encarga de validar datos como el DNI o los campos vacíos.

**3. Capa de Acceso a Datos (DAOs)**
* Los DAO son responsables de comunicarse con la base de datos:
   * `ClienteDAO`, `PeliculaDAO`, `SalaDAO`, etc.
* Cada uno sabe cómo acceder, insertar o modificar sus entidades.

**4. Capa de Persistencia**
* `DatabaseConnection` gestiona las conexiones reales con la base de datos.
* La base de datos utilizada es PostgreSQL.

---

# 🧭 Flujo Principal del Sistema
Ahora que ya vimos cómo se organiza internamente **Capybara Films** a nivel de arquitectura, veamos cómo fluye el sistema cuando un usuario realiza una reserva completa desde la consola.

Este flujo describe las acciones que se ejecutan en orden dentro de `main.py`, interactuando con los distintos servicios, DAOs y entidades del sistema. Se trata del recorrido completo, desde que se inicia la aplicación hasta que se genera el resumen final de la compra.

El siguiente diagrama muestra los pasos clave del proceso:

```mermaid
graph TD
    A[🎬 <b>main.py</b><br>Punto de entrada] --> B[1️⃣ <b>Verificar Cliente</b><br>ServicioValidacion]
    B --> B1[[📂 ClienteDAO]]

    B --> C[2️⃣ <b>Elegir Película</b><br>CineServices]
    C --> C1[[📂 PeliculaDAO]]

    C --> D[3️⃣ <b>Seleccionar Sala y Entradas</b><br>CineServices]
    D --> D1[[📂 SalaDAO]]

    D --> E[4️⃣ <b>Seleccionar Butacas</b><br>CineServices]
    E --> E1[[📂 ButacaDAO]]

    E --> F[5️⃣ <b>Crear Reserva</b><br>CineServices]
    F --> F1[[📂 ReservaDAO]]

    F --> G[6️⃣ <b>Seleccionar Combos</b><br>CineServices]
    G --> G1[[📂 CandyDAO]]

    G --> H[7️⃣ <b>Mostrar Resumen</b><br>Reserva]

    %% Estilos
    style A fill:#ffdd88,stroke:#333,color:#000
    style B fill:#b3d9ff,stroke:#333,color:#000
    style C fill:#b3d9ff,stroke:#333,color:#000
    style D fill:#b3d9ff,stroke:#333,color:#000
    style E fill:#b3d9ff,stroke:#333,color:#000
    style F fill:#b3d9ff,stroke:#333,color:#000
    style G fill:#b3d9ff,stroke:#333,color:#000
    style H fill:#b3d9ff,stroke:#333,color:#000

    style B1 fill:#e6f0ff,stroke:#666,color:#000
    style C1 fill:#e6f0ff,stroke:#666,color:#000
    style D1 fill:#e6f0ff,stroke:#666,color:#000
    style E1 fill:#e6f0ff,stroke:#666,color:#000
    style F1 fill:#e6f0ff,stroke:#666,color:#000
    style G1 fill:#e6f0ff,stroke:#666,color:#000
```
## 🔍 Explicación paso a paso del flujo

**1️⃣ Verificar Cliente** <br>
Se valida si el cliente ya está registrado usando `ServicioValidacion` y `ClienteDAO`. Si no lo está, se le solicita registrarse.

**2️⃣ Elegir Película** <br>
 El usuario selecciona una película de la cartelera. Se consulta a través de `PeliculaDAO`.

**3️⃣ Seleccionar Sala y Entradas** <br>
Se muestra la sala disponible para la película y se pide la cantidad de entradas.

**4️⃣ Seleccionar Butacas** <br>
El usuario elige las butacas entre las disponibles. Esto lo gestiona `ButacaDAO`.

**5️⃣ Crear Reserva** <br>
  Se crea la reserva y se asignan las butacas elegidas. Esto lo realiza `ReservaDAO`.

**6️⃣ Seleccionar Combos** <br>
  Se muestran los combos disponibles (snacks y bebidas). El usuario puede agregar los que desee mediante `CandyDAO`.

**7️⃣ Mostrar Resumen Final** <br>
Se presenta un resumen con todos los datos: cliente, película, sala, butacas, combos seleccionados y el total a pagar.

--- 

# 🧪 Funcionalidades del Sistema

**Capybara Films** está compuesto por distintas funcionalidades clave que permiten gestionar todo el proceso de reserva en un cine desde la consola, garantizando una experiencia fluida y validada en cada paso.
El sistema cubre desde el registro de clientes hasta la generación del ticket final, incluyendo funciones opcionales como la compra de combos. Cada acción está validada y respaldada por acceso a la base de datos con transacciones seguras.

El siguiente cuadro resume las principales funcionalidades del sistema, con una breve descripción y las clases involucradas:

|✨ Funcionalidad       |📝 Descripción breve                                       | 🧩 Elementos principales                        |
|-----------------------|------------------------------------------------------------|----------------------------------------------|
|👤 Registro de clientes  | Alta y validación de clientes con DNI                      | `Cliente`, `ClienteDAO`, `ServicioValidacion`|
|🎬 Catalogo de Películas | Muestra películas disponibles para reservar                | `Pelicula`, `PeliculaDAO`                    |
|💺 Reserva de Butacas    | Selección y validación de butacas                          | `Butaca`, `ButacaDAO`, `TipoButaca`          |
|🏛️ Asignación de Sala    | Asignación automática de sala                              | `Sala`, `SalaDAO`                            |
|🗂️ Reservas              | Registro completo de reserva con rollback si hay error     | `Reserva`, `ReservaDAO`, `DetalleReserva`    |
|🍿 Combos y snacks       | Agregado opcional de productos a la reserva                | `Candy`, `CandyDAO`, `TipoCandy`             |
|🎟️ Ticket/resumen final  | Muestra al usuario el detalle de su compra/reserva         | `Reserva.mostrar_resumen()`                  |
|💾 Persistencia          | Guarda los datos de forma segura y confiable               | `DatabaseConnection`                         |

---

# 🧩 Componentes y Funcionalidades

Cada funcionalidad del sistema está construida a partir de componentes específicos: clases, entidades y módulos que colaboran para cumplir su rol dentro de la app.

En esta sección vas a encontrar una descripción clara de qué hace cada parte del sistema, cómo se relaciona con los demás y dónde se encuentra en el proyecto.

|💡 Componentes |🧱 Clases/Entidades |📁 Ubicación |🎯 Responsabilidad | 
|--------------|------------------|---------------|----------------------|
|🚀 Punto de entrada| `main.py` | `CapybaraFilms/main.py`| Iniciar la app y coordinar el flujo completo|
|🔌 Conexión a base de datos| `DatabaseConnection` | `data/DatabaseConnection.py` | Manejo de conexiones a la base de datos|
|👤 Gestión de clientes | `Cliente`, `ClienteDAO` | `domain/entities/Cliente.py`, <br> `daos/ClienteDAO.py` | Alta, búsqueda y validación de clientes|
|🎬 Gestión de películas | `Pelicula`, `PeliculaDAO` | `domain/entities/Pelicula.py`, <br> `daos/PeliculaDAO.py`| Consulta y selección de películas|
|🏛️ Gestión de salas | `Sala`, `SalaDAO` | `domain/entities/Sala.py`, <br> `daos/SalaDAO.py` | Asignación de salas a películas |
|💺 Gestión de butacas| `Butaca`, `ButacaDAO` | `domain/entities/Butaca.py`, <br> `daos/ButacaDAO.py` | Consulta y asignación de asientos disponibles|
|🗂️ Sistema de reservas | `Reserva`, `ReservaDAO` | `domain/entities/Reserva.py`, <br> `daos/ReservaDAO.py` | Registro de reservas y estado de cada una|
|🍿 Ventas de combos|`Candy`, `CandyDAO` | `domain/entities/Cany.py`, <br> `daos/CandyDAO.py` | Gestión de productos extra como combos y snacks|
|🔧 Lógica del sistema | `CineServices` | `services/cine_services.py` | Coordina todos los pasos de la reserva|
|🛡️ Validaciones | `ServicioValidacion` | `services/ServicioValidacion.py` | Aplica validaciones como DNI y campos vacíos |

---

# 📋 Validaciones y Reglas de negocio

Además del flujo general y los componentes que vimos antes, **Capybara Films** aplica una serie de reglas de negocio y validaciones en cada paso del proceso, para asegurar que la información sea coherente y que la experiencia del usuario sea fluida.

Estas reglas están implementadas a lo largo de las diferentes capas del sistema: desde la validación de entradas del usuario, hasta restricciones internas para garantizar reservas correctas, películas válidas y butacas disponibles.

A continuación se muestra un resumen de las validaciones clave en cada paso del flujo:

🔢 Paso | ⚙️ Función ejecutada | 🧪 Validación aplicada | 📏 Regla de negocio
-- | -- | -- | --
1️⃣ Verificar cliente | `verificar_y_validar_cliente()` | `ServicioValidacion` | El cliente debe estar registrado antes de continuar
2️⃣ Elegir película | `elegir_pelicula()` | `CineServices` | La película debe existir y estar disponible en cartelera
3️⃣ Seleccionar sala y entradas | `seleccionar_sala_y_entradas()` | `CineServices` | La sala debe tener capacidad suficiente para las entradas solicitadas
4️⃣ Seleccionar butacas | `seleccionar_butacas()` | `ButacaDAO` | Las butacas deben estar libres y ser válidas
5️⃣ Crear reserva | `crear_reserva()` | `ReservaDAO` | La reserva debe bloquear las butacas para evitar conflictos (reserva atómica)
6️⃣ Seleccionar combos | `seleccionar_combos()` | `CandyDAO` | Los combos son opcionales y se validan si se seleccionan
7️⃣ Mostrar resumen | `mostrar_resumen()` | `Reserva` | Se confirma toda la información ingresada antes del pago

---

# 💻 Tecnologías Utilizadas

**Capybara Films** se basa en Python 3.x y un conjunto de tecnologías y patrones clave para su operación. Estos elementos aseguran la eficiencia y robustez del sistema, desde la conexión a la base de datos hasta la gestión de fechas y la interacción con el sistema operativo. <br>
El siguiente diagrama ilustra los componentes tecnológicos fundamentales:

```mermaid
graph TD
    %% Nodo Central
    A[**Python 3.x**<br>Entorno de Ejecución Principal]

    %% Patrones de Arquitectura
    subgraph Patrones de Arquitectura
        B[**Patrón DAO**<br>Acceso a Datos]
        C[**Arquitectura por Capas**<br>Separación de Responsabilidades]
        D[**Modelo de Dominio**<br>Entidades del Negocio]
    end

    %% Librerías de Python
    subgraph Librerías de Python
        E[**psycopg2**<br>PostgreSQL Driver]
        F[**datetime**<br>Manejo de Fechas/Horas]
        G[**os**<br>Operaciones de Consola]
    end

    %% Base de Datos
    H[**PostgreSQL**<br>Motor de Base de Datos]

    %% Conexiones
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G

    E --> H
```

## 🔧 Tecnologías y patrones principales:

* **Python 3.x**: Lenguaje principal de desarrollo, conocido por su simplicidad y potencia.

* **Patrones de Arquitectura**:

  * **DAO (Data Access Object)**: Para separar el acceso a la base de datos del resto de la lógica.

  * **Arquitectura en capas**: Divide el sistema en niveles bien definidos (presentación, servicios, acceso a datos, persistencia), lo que mejora la organización y mantenimiento del código.

  * **Modelo de dominio**: Representación clara de entidades como `Cliente`, `Película`, `Reserva`, entre otras. 

* **Librerías de Python**:

  * **psycopg2**: Driver oficial para conectarse a bases de datos PostgreSQL desde Python.

  * **datetime**: Facilita la gestión de fechas y horarios, útil para funciones como horarios de películas o generación de tickets.

  * **os**: Permite acceder a funcionalidades del sistema operativo, como limpiar consola o detectar rutas.

* **Base de datos**:
 
  * **PostgreSQL**: Motor de base de datos relacional que almacena toda la información del sistema.

---

# ⚠️ Manejo de Errores

**Capybara Films** fue diseñado con mecanismos de manejo de errores que aseguran que el sistema funcione de manera confiable incluso ante situaciones inesperadas. Estos mecanismos permiten evitar caídas, mantener la integridad de la base de datos y brindar una buena experiencia al usuario.

## 🛡️ Estrategias implementadas:

* **Captura de excepciones** <br>
Se utilizan bloques try-except para detectar y manejar errores en operaciones críticas, evitando que el programa se detenga de forma abrupta.

* **Mensajes claros para el usuario**<br>
Cuando ocurre un error, se informa lo sucedido con mensajes explicativos que ayudan al usuario a entender el problema sin mostrar detalles técnicos.

* **Rollback en transacciones**<br>
Si ocurre un fallo durante el proceso de reserva (por ejemplo, si no se puede asignar una butaca), el sistema revierte los cambios realizados para mantener la base de datos en un estado coherente.

* **Validación de entradas**<br>
Antes de realizar cualquier acción, los datos ingresados por el usuario son validados (por ejemplo, DNI, campos vacíos o formatos incorrectos), reduciendo la posibilidad de errores durante la ejecución.

* **Limpieza de recursos**<br>
El sistema se asegura de cerrar correctamente conexiones con la base de datos y liberar recursos, incluso si ocurre una excepción.

* **Degradación controlada**<br>
Ante errores que no son críticos, el sistema puede continuar con otras operaciones o permitir que el usuario intente una acción alternativa, sin forzar el cierre de la aplicación.


<div align="center"><a href="#inicio">⬆️ Volver arriba</a></div>
