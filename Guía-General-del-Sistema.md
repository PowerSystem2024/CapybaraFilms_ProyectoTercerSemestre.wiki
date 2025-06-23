<div align="center">

![banner-sistema](https://github.com/user-attachments/assets/ba019916-a643-4723-9dc9-83dc501f5bde)

</div>


# 🎯 Introducción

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
### 🔍 Explicación paso a paso del flujo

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

# 🧩 Funcionalidades y Componentes Clave del Sistema 

| Funcionalidad         | Descripción breve                                           | Elementos principales                   |
|-----------------------|-------------------------------------------------------------|------------------------------------------|
| Registro de clientes  | Alta y validación de clientes con DNI                      | `Cliente`, `ClienteDAO`, `ServicioValidacion` |
| Cartelera interactiva | Muestra películas disponibles para reservar                 | `Pelicula`, `PeliculaDAO`                |
| Reserva de butacas    | Selección y validación de butacas                          | `Butaca`, `ButacaDAO`, `Sala`            |
| Reservas              | Registro completo de reserva con rollback si hay error     | `Reserva`, `ReservaDAO`                  |
| Combos y snacks       | Agregado opcional de productos a la reserva                | `Candy`, `CandyDAO`, `TipoCandy`         |
| Ticket/resumen final  | Muestra al usuario el detalle de su compra/reserva         | `Reserva.mostrar_resumen()`              |
| Persistencia          | Guarda todo en la base de datos con seguridad y ACID       | `DatabaseConnection`, `PostgreSQL`       |

|💡 Componentes |🧱 Clases/Entidades |📁 Ubicación |🎯 Responsabilidad | 
|--------------|------------------|---------------|----------------------|
|Punto de entrada| `main.py` | `CapybaraFilms/main.py`| Iniciar la app y coordinar el flujo completo|
|Conexión a base de datos| `DatabaseConnection` | `data/DatabaseConnection.py` | Manejo de conexiones a la base de datos|
|Gestión de clientes | `Cliente`, `ClienteDAO` | `domain/entities/Cliente.py`, <br> `daos/ClienteDAO.py` | Alta, búsqueda y validación de clientes|
|Gestión de películas | `Pelicula`, `PeliculaDAO` | `domain/entities/Pelicula.py`, <br> `daos/PeliculaDAO.py`| Consulta y selección de películas|
|Gestión de salas | `Sala`, `SalaDAO` | `domain/entities/Sala.py`, <br> `daos/SalaDAO.py` | Asignación de salas a películas |
|Gestión de butacas| `Butaca`, `ButacaDAO` | `domain/entities/Butaca.py`, <br> `daos/ButacaDAO.py` | Consulta y asignación de asientos disponibles|
|Sistema de reservas | `Reserva`, `ReservaDAO` | `domain/entities/Reserva.py`, <br> `daos/ReservaDAO.py` | Registro de reservas y estado de cada una|
|Ventas de combos|`Candy`, `CandyDAO` | domain/entities/Cany.py`, <br> `daos/CandyDAO.py` | Gestión de productos extra como combos y snacks|
|Lógica del sistema | `CineServices` | `services/cine_services.py` | Coordina todos los pasos de la reserva|
|Validaciones | `ServicioValidacion` | `services/ServicioValidacion.py` | Aplica validaciones como DNI y campos vacíos |

# 🧪 Funcionalidades del Sistema

Capybara Films ofrece varias funcionalidades para gestionar el cine desde la consola:

Registro de clientes: Permite ingresar y validar datos de nuevos clientes.

Catálogo de películas: Lista dinámica con las películas disponibles para reservar.

Gestión de salas y butacas: Asignación automática de salas y selección interactiva de butacas.

Sistema de reservas: Reserva segura y con capacidad de deshacer cambios si hay errores.

Venta de combos: Opcional, para agregar snacks y combos durante la reserva.

Generación de resumen: Muestra un ticket con todos los detalles de la reserva y el precio final.

Persistencia confiable: Guarda toda la información en la base de datos con transacciones ACID.

---

# 🧩 Componentes Principales
Capybara Films está compuesto por varios módulos y clases que trabajan juntos para cumplir con las funciones del sistema. Cada componente tiene una tarea específica:

main.py: Es el punto de entrada del programa, donde comienza el flujo principal.

ServicioValidacion: Valida que los datos ingresados por el usuario sean correctos.

CineServices: Contiene la lógica principal del sistema, coordinando las acciones del usuario.

DAOs (Data Access Objects): Clases encargadas de manejar la comunicación con la base de datos. Incluyen:

ClienteDAO (gestión de clientes)

PeliculaDAO (gestión de películas)

SalaDAO (gestión de salas)

ButacaDAO (gestión de butacas)

ReservaDAO (gestión de reservas)

CandyDAO (gestión de combos y snacks)

DatabaseConnection: Maneja la conexión y operaciones con la base de datos PostgreSQL.

---

# 📋 Validaciones y Reglas del Sistema
Para garantizar que todo funcione correctamente, Capybara Films aplica reglas importantes en cada etapa:

El cliente debe estar registrado para poder reservar.

La película seleccionada debe existir y estar disponible.

La sala debe tener capacidad suficiente para las entradas solicitadas.

Las butacas elegidas deben estar libres y ser válidas.

La reserva se realiza de forma atómica para evitar errores o duplicados.

Los combos son opcionales y se pueden agregar después de seleccionar las butacas.

Se muestra siempre un resumen final para confirmar toda la reserva antes de finalizar.

Estas reglas se implementan en las distintas capas del sistema para evitar errores y asegurar la integridad de los datos.

---

# 💻 Tecnologías Utilizadas

Este sistema está construido con herramientas y tecnologías enfocadas en la estabilidad y facilidad de uso:

Python 3.x: Lenguaje principal para todo el código.

PostgreSQL: Base de datos relacional donde se almacenan todos los datos.

psycopg2: Librería para conectar Python con PostgreSQL.

Patrón DAO (Data Access Object): Para separar la lógica de acceso a datos de la lógica de negocio.

Arquitectura por capas: Organiza el código en capas que manejan presentación, lógica y datos.

Mermaid (para documentación): Usado para crear diagramas visuales que explican la estructura y flujo del sistema.

---

# ⚠️ Manejo de Errores

Para mantener la robustez y evitar que el sistema se caiga, se implementaron varias estrategias de manejo de errores:

Captura de excepciones: Se usan bloques try-except para controlar errores inesperados durante consultas y operaciones.

Mensajes claros: Cuando ocurre un error, se informa al usuario con mensajes explicativos.

Rollback en transacciones: Si una reserva falla, se revierte para mantener la base de datos consistente.

Validación de datos: Antes de ejecutar operaciones, se validan los datos ingresados para prevenir errores.

Limpieza de recursos: Se asegura cerrar conexiones y liberar recursos aunque haya errores.

Degradación controlada: En casos de fallos, el sistema permite continuar con otras operaciones sin detenerse completamente.