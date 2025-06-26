## 🚧 En progreso 🚧

# 🎯 Introducción

Esta sección profundiza en la arquitectura por capas implementada en **Capybara Films**. Si todavía no leíste la [📘 Guía general del sistema](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/wiki/Gu%C3%ADa-General-del-Sistema#arquitectura-general-del-sistema), allí vas a encontrar una introducción más visual y resumida.

A continuación, se detalla el propósito y funcionamiento de cada una de las capas del sistema desde una perspectiva más técnica, incluyendo decisiones de diseño, responsabilidades, y cómo interactúan entre sí.

## Contenido: 

---

# Diagrama de la Arquitectura del Sistema

>📌 El sistema sigue una arquitectura por capas, combinada con el patrón DAO para el acceso a datos. Esta organización favorece la separación de 
> responsabilidades y facilita el mantenimiento y la escalabilidad del proyecto.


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

# Capa de Presentación

La Capa de Presentación actúa como el punto de entrada del sistema y coordina el flujo principal de trabajo del proceso de reserva. En esta aplicación, está representada únicamente por el archivo `main.py`.

Este módulo no contiene lógica de negocio, sino que se encarga de orquestar las llamadas a los distintos servicios del sistema, manejar errores, y asegurar que los pasos se ejecuten en orden.

|Componentes | Funcionalidad | Métodos clave |
|------------|---------------|---------------|
|`main.py`  |  Orquestación del flujo, manejo de errores, limpieza de recursos | `main()` |

## 📋 Pasos del flujo de trabajo orquestados por `main.py`

* Verificación o registro del cliente a través de [`cine_services.verificar_y_validar_cliente()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L40).

* Selección de película con [`cine_services.elegir_pelicula()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L47).

* Selección de sala y cantidad de entradas mediante [`cine_services.seleccionar_sala_y_entradas()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L54).

* Selección de butacas con [`cine_services.seleccionar_butacas()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L61).

* Creación de la reserva con [`reserva_dao.crear_reserva()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L69).

* Selección de combos utilizando [`cine_services.seleccionar_combos()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L76).

* Visualización del resumen final con [`reserva.mostrar_resumen()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L89).

<br>

---

# Capa de Servicios
La Capa de Servicios se encarga de coordinar la lógica de negocio del sistema y gestionar los flujos de interacción entre el usuario y las distintas partes de la aplicación.

Está compuesta por dos servicios principales:

Servicios | Funcionalidad | Dependencias clave
-- | -- | --
`CineServices` | Flujo de reserva, interacción con el usuario, orquestación de pasos | Todos los DAO, `ServicioValidacion`
`ServicioValidacion` | Validaciones, control de integridad, registro o recuperación de clientes | `DatabaseConnection`, `ClienteDAO`, `Cliente`

> 📌 Esta capa **no realiza consultas SQL directas**, sino que se comunica con la base de datos **a través de los objetos DAO (Data Access Objects)** definidos en la capa de acceso a datos.

## Diagrama de Capa de Servicios

El siguiente diagrama presenta una visión general de los métodos que componen los servicios principales de esta capa.
Esto permite identificar rápidamente qué responsabilidades gestiona cada clase y cómo se distribuyen las operaciones dentro de la lógica de negocio.

```mermaid

graph LR
    subgraph Capa de Servicios
        CineServices_component[CineServices]
        ServicioValidacion_component[ServicioValidacion]
    end

    subgraph Métodos de CineServices
        verificar_y_validar_cliente 
        elegir_pelicula
        seleccionar_sala_y_entradas
        seleccionar_butacas
        seleccionar_combos
        limpiar_pantalla
    end

    subgraph Métodos de ServicioValidacion
        es_numero
        es_solo_digitos
        es_nombre_valido
        buscar_o_registrar_cliente
    end

    CineServices_component --> verificar_y_validar_cliente
    CineServices_component --> elegir_pelicula
    CineServices_component --> seleccionar_sala_y_entradas
    CineServices_component --> seleccionar_butacas
    CineServices_component --> mostrar_matriz_butacas
    CineServices_component --> seleccionar_combos
    CineServices_component --> solicitar_cantidad_entradas
    CineServices_component --> butaca_esta_disponible
    CineServices_component --> get_butaca
    CineServices_component --> _solicitar_ubicacion
    CineServices_component --> obtener_precio_por_categoria
    CineServices_component --> limpiar_pantalla

    ServicioValidacion_component --> es_numero
    ServicioValidacion_component --> es_solo_digitos
    ServicioValidacion_component --> es_nombre_valido
    ServicioValidacion_component --> buscar_o_registrar_cliente


```

---

# Capa de Acceso a Datos

La **Capa de Acceso a Datos** implementa el patrón **DAO** *(Data Access Object)* para lograr una separación clara entre la lógica de negocio y las operaciones de base de datos.
Cada entidad del dominio tiene una clase DAO asociada, que se encarga exclusivamente de consultar, modificar o persistir datos en la base de datos.

Clase DAO | Entidad | Operaciones principales
-- | -- | --
`ClienteDAO` | Cliente | `buscar_por_dni()`, `crear_cliente()`
`PeliculaDAO` | Pelicula | `obtener_todas()`
`SalaDAO` | Sala | `buscar_por_pelicula()`
`ButacaDAO` | Butaca | `butacas_por_sala()`, `actualizar_estado()`, `cantidad_butacas_disponibles()`
`ReservaDAO` | Reserva | `crear_reserva()`
`CandyDAO` | Candy | Operaciones de gestión de combos

>📌 Esta capa permite que los servicios trabajen con los datos sin preocuparse por los detalles técnicos de las consultas SQL ni la estructura de la base de datos.

---

# Capa de Dominio

La Capa de Dominio representa el núcleo lógico del sistema. Contiene las entidades de negocio y tipos de dominio que modelan los conceptos fundamentales del cine. Esta capa encapsula las reglas de negocio y mantiene su independencia respecto a las demás capas, evitando preocupaciones técnicas.

```mermaid
graph TD
    subgraph Capa de Dominio
        subgraph Entidades Principales
            Reserva --> Cliente
            Reserva --> Butaca
            Reserva --> Sala
            Reserva --> Candy
            Pelicula
        end

        subgraph Tipos de Dominio
            Butaca --> TipoButaca
            Butaca --> Ubicacion
            Candy --> TipoCandy
            Pelicula --> FormatoPelicula
        end
    end
```

## 🔑 Entidades Principales

### 👤 Cliente
La entidad Cliente representa a los usuarios del sistema. Incluye validaciones integradas para garantizar la integridad de los datos.
📄 Ubicación en código: Cliente.py:3-10

Validaciones clave:

* Validación de DNI (solo números) – Cliente.py:37-40

* Validación de nombres y apellidos (no vacíos) – Cliente.py:17-30

* Validación básica de email – Cliente.py:47-50

### 🎟️ Reserva
Reserva actúa como agregado raíz, coordinando todos los componentes de una transacción de reserva de cine.
📄 Reserva.py:8-26

Funcionalidades destacadas:

* Cálculo automático del precio total – Reserva.py:28-55

* Generación de resumen detallado – Reserva.py:57-103

### 🪑 Butaca
Butaca representa los asientos del cine y gestiona su disponibilidad y ubicación.
📄 Butaca.py:1-8

Gestión de estado:

* Disponibilidad (ocupada/libre) – Butaca.py:9-19

* Ubicación en sala – Butaca.py:30-34

### 🎬 Pelicula
Gestiona la información de cada película disponible, incluyendo su título, duración, formato y descripción.
📄 Pelicula.py:3-11

### 🏟️ Sala
Representa cada una de las salas físicas del cine. Incluye identificadores y asociaciones con películas.
📄 Sala.py:2-13

### 🍿 Candy
Modela los productos de confitería disponibles en el cine (combos).
📄 Candy.py:3-8

## 🧩 Tipos de Dominio
### 🎫 TipoButaca
Enumeración que define las categorías de asientos con precios preestablecidos.
📄 TipoButaca.py:3-9

Categorías disponibles:

* COMUN: $4000 (asiento estándar)

* PREMIUM: $6500 (asiento mejorado)

### 🍭 TipoCandy
Enumeración que describe los tipos de combos de confitería, sus componentes y precios.
📄 TipoCandy.py:4-14

### 🎥 FormatoPelicula
Define los formatos en los que se puede proyectar una película (2D, 3D, etc.) junto con su costo adicional.
📄 FormatoPelicula.py:10-18

### 📍 Ubicacion
Tipo de valor que representa la posición espacial de una butaca (fila y columna).
📄 Ubicacion.py:1-8

## Integración con otras capas
La Capa de Dominio interactúa con el resto del sistema de la siguiente forma:

Capa | Uso de la Capa de Dominio
-- | --
Capa de Servicios | Implementa la lógica de negocio utilizando las entidades de dominio
Capa de Datos (DAO) | Convierte registros de base de datos en objetos de dominio (y viceversa)
Capa de Presentación | Consume las entidades de forma indirecta, a través de los servicios expuestos al usuario

---

# Capa de Persistencia

La **Capa de Persistencia** se encarga de proporcionar la conectividad con la base de datos y la gestión de transacciones, aislando los detalles técnicos del resto del sistema.

### Responsabilidades principales:
* Conexión a la base de datos mediante la clase `DatabaseConnection`, utilizando el adaptador psycopg2 para PostgreSQL.

* Manejo automático de transacciones gracias al decorador `@contextmanager`.

* Reintentos en caso de errores, como pérdida de conexión.

* Seguridad transaccional con commits y rollbacks automáticos.

## Diagrama de la Capa de Persistencia

```mermaid
graph TD
    subgraph Clase DatabaseConnection
        ejecutar_consulta[ejecutar_consulta<br>Ejecutar Modificaciones] --> manejar_cursor
        obtener_datos[obtener_datos<br>Ejecutar Consultas] --> manejar_cursor
        _conectar[_conectar<br>Configuración Inicial de Conexión]
        manejar_cursor[manejar_cursor<br>Manejador de Contexto] --> _validar_conexion_activa[_validar_conexion_activa<br>Verificación de Salud de Conexión]
        cerrar_conexion[cerrar_conexion<br>Limpieza]
    end

    subgraph Gestión de Conexiones
        psycopg2[psycopg2<br>Adaptador PostgreSQL]
        psycopg2 --> PostgreSQL_Database[(PostgreSQL)]
    end
    _conectar --> psycopg2
```

---

# ✅ Beneficios de la Arquitectura
La arquitectura en capas adoptada por el sistema ofrece múltiples ventajas clave:

* Separación de responsabilidades: Cada capa cumple un rol específico y bien definido, lo que permite una organización clara del código.

* Inversión de dependencias: Las capas superiores dependen de abstracciones y no de implementaciones concretas, facilitando el desacoplamiento.

* Testabilidad: La lógica de negocio está aislada de las dependencias externas, lo que permite realizar pruebas de manera más sencilla y controlada.

* Mantenibilidad: Las modificaciones en una capa tienen un impacto mínimo sobre las demás, reduciendo el riesgo de errores colaterales.

* Escalabilidad: Cada capa puede ser optimizada, ampliada o reemplazada de forma independiente sin afectar al sistema completo.

Además, el uso del patrón DAO (Data Access Object) permite una abstracción limpia en el acceso a la base de datos, mientras que la capa de servicios encapsula flujos de trabajo de negocio complejos que interactúan con múltiples entidades del dominio.

 
---
(Usar estas tablas en /Services)

### 📋 Métodos por servicio

A continuación, se detallan los métodos principales implementados en cada uno de los servicios de esta capa. Esta descripción permite comprender rápidamente las responsabilidades internas de cada componente.


#### Métodos de `CineServices`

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


