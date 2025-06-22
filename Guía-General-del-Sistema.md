# Introducción

Bienvenido a la guía general de Capybara Films, donde vas a encontrar una explicación clara de cómo está construido este sistema, cuáles son sus partes principales, y cómo se relacionan entre sí para permitir la gestión de un cine desde la consola.

Esta guía está pensada para ayudarte a entender los fundamentos del sistema, tanto si eres un desarrollador como si simplemente quieres conocer cómo funciona todo "por dentro".

# 🏗️ Arquitectura general del Sistema

**Capybara Films** está construido siguiendo una arquitectura por capas, lo que significa que cada parte del sistema tiene una responsabilidad clara y separada. Esto ayuda a mantener el código ordenado, más fácil de mantener y expandir en el futuro.

En este proyecto se aplica el patrón **DAO** (Data Access Object), que permite separar el acceso a la base de datos del resto de la lógica del programa. También se usa una base de datos PostgreSQL para guardar toda la información relacionada a clientes, películas, reservas, etc.

El siguiente diagrama muestra cómo se relacionan las distintas capas del sistema:

```mermaid
graph TD
    subgraph Presentación
        A[main.py]
    end

    subgraph Servicios y Validaciones
        B[CineServices]
        C[ServicioValidacion]
    end

    subgraph Acceso a Datos - DAOs
        D[ClienteDAO]
        E[PeliculaDAO]
        F[SalaDAO]
        G[ButacaDAO]
        H[ReservaDAO]
        I[CandyDAO]
    end

    subgraph Persistencia
        J[DatabaseConnection]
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

# 🧭 Flujo Principal del Sistema
El sistema sigue un proceso ordenado para gestionar una reserva en el cine, que se ejecuta paso a paso:

Verificar y validar que el cliente esté registrado.

Elegir la película que desea ver.

Seleccionar la sala y la cantidad de entradas.

Escoger las butacas disponibles.

Crear la reserva y asignar las butacas.

Seleccionar combos y snacks opcionales.

Mostrar el resumen final con todos los detalles y el precio total.

Este flujo asegura que cada paso sea validado y que el usuario tenga una experiencia completa y sencilla.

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

# 🧪 Funcionalidades del Sistema

Capybara Films ofrece varias funcionalidades para gestionar el cine desde la consola:

Registro de clientes: Permite ingresar y validar datos de nuevos clientes.

Catálogo de películas: Lista dinámica con las películas disponibles para reservar.

Gestión de salas y butacas: Asignación automática de salas y selección interactiva de butacas.

Sistema de reservas: Reserva segura y con capacidad de deshacer cambios si hay errores.

Venta de combos: Opcional, para agregar snacks y combos durante la reserva.

Generación de resumen: Muestra un ticket con todos los detalles de la reserva y el precio final.

Persistencia confiable: Guarda toda la información en la base de datos con transacciones ACID.

# 💻 Tecnologías Utilizadas

Este sistema está construido con herramientas y tecnologías enfocadas en la estabilidad y facilidad de uso:

Python 3.x: Lenguaje principal para todo el código.

PostgreSQL: Base de datos relacional donde se almacenan todos los datos.

psycopg2: Librería para conectar Python con PostgreSQL.

Patrón DAO (Data Access Object): Para separar la lógica de acceso a datos de la lógica de negocio.

Arquitectura por capas: Organiza el código en capas que manejan presentación, lógica y datos.

Mermaid (para documentación): Usado para crear diagramas visuales que explican la estructura y flujo del sistema.

# ⚠️ Manejo de Errores

Para mantener la robustez y evitar que el sistema se caiga, se implementaron varias estrategias de manejo de errores:

Captura de excepciones: Se usan bloques try-except para controlar errores inesperados durante consultas y operaciones.

Mensajes claros: Cuando ocurre un error, se informa al usuario con mensajes explicativos.

Rollback en transacciones: Si una reserva falla, se revierte para mantener la base de datos consistente.

Validación de datos: Antes de ejecutar operaciones, se validan los datos ingresados para prevenir errores.

Limpieza de recursos: Se asegura cerrar conexiones y liberar recursos aunque haya errores.

Degradación controlada: En casos de fallos, el sistema permite continuar con otras operaciones sin detenerse completamente.