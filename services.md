![arquitc](https://github.com/user-attachments/assets/85686a6b-4e1a-40da-a049-2f796ad59096)

<h1 id="inicio">🎯 Introducción</h1>

La **Capa de Servicios** (`services`) es un componente fundamental del sistema **Capybara Films**, responsable de encapsular la lógica de negocio central y orquestar los flujos de trabajo clave de la aplicación. Actúa como un intermediario vital entre la interfaz de usuario y la capa de acceso a datos, asegurando que las operaciones se realicen de manera consistente y validada.

Dentro de esta capa, se distinguen dos clases principales que colaboran para ofrecer una funcionalidad robusta:

* **CineServices**: Orquesta el proceso completo de reserva de cine, gestionando las interacciones con el usuario y aplicando las reglas de negocio principales.

* **ServicioValidacion**: Se encarga de la validación exhaustiva de los datos de entrada del usuario y la gestión del ciclo de vida de los clientes (búsqueda y registro).

A continuación, se detalla la arquitectura, funcionalidades y responsabilidades de cada uno de estos servicios.

## 📖 Contenido: 
* [CineServices](#cineservices)
* [ServicioValidacion](#serviciovalidacion)


<h1 align="center" id="cineservices">📄 CineServices.py </h1>

<h1> 1. Propósito y Alcance</h1>

La clase `CineServices` es el orquestador principal de las operaciones del cine. Sus responsabilidades clave incluyen:

* **Orquestación del Flujo de Reserva**: Coordina todos los pasos del proceso de reserva, desde la selección de la película hasta la finalización.
* **Gestión de Interacciones con el Usuario**: Maneja las entradas y salidas en la consola, guiando al usuario a través del proceso.
* **Aplicación de Reglas de Negocio**: Asegura que todas las operaciones cumplan con las reglas definidas del negocio (ej., butacas disponibles, validación de datos).
* **Coordinación de Componentes**: Interactúa con los servicios de validación y los objetos de acceso a datos (DAOs) para ejecutar las operaciones.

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

<h1> 2. Arquitectura de Integración de CineServices</h1>

`CineServices` actúa como el orquestador principal del sistema de reservas de cine, coordinando la interacción entre el usuario y todas las capas del sistema. Esta clase centraliza la lógica de negocio del proceso de reserva, delegando operaciones específicas de datos a los DAOs correspondientes y aplicando validaciones a través de `ServicioValidacion`.

La clase maneja el flujo completo desde la verificación del cliente hasta la selección de butacas y combos, integrando múltiples componentes del sistema de manera cohesiva.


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

<h1> 3. Gestión del Flujo de Trabajo Principal</h1>

## 🔸 Proceso de Verificación del Cliente
El flujo de trabajo de verificación del cliente maneja tanto el inicio de sesión de clientes existentes como el registro de nuevos clientes a través de un proceso integrado. El método `verificar_y_validar_cliente()` implementa este proceso integral con validación de DNI, búsqueda de clientes existentes y registro guiado que incluye validación de nombre, apellido y correo electrónico.  

```mermaid
graph TD
    A[Usuario ingresa DNI] --> B{**¿DNI válido?** <br/> 8 dígitos numéricos <br> CineServices};
    B -- No --> C[❌ **Mostrar error** <br/> Pedir DNI nuevamente];
    C --> A;
    B -- Si --> D[🔎 **Buscar cliente en BD** <br> ClienteDAO <br> buscar_por_dni];

    D --> E{**¿Cliente existe?**};
    E -- Si --> F[😍 **Mostrar bienvenida** <br/> Retornar cliente];
    E -- No --> G{**¿Desea registrarse?**};

    G -- No --> H[💔 **Terminar proceso** <br> return None];
    G -- Si --> I[📝 **Pedir nombre**];

    I --> J{**¿Nombre válido?** <br> ServicioValidacion <br> es_nombre_valido};
    J -- No --> K[❌ **Mostrar error**];
    K --> I;
    J -- Si --> L[📝 **Pedir apellido**];

    L --> M{**¿Apellido válido?** <br> ServicioValidacion <br> es_nombre_valido};
    M -- No --> N[❌ **Mostrar error**];
    N --> L;
    M -- Si --> O[📧 **Pedir email**];

    O --> P{**¿Email válido?** <br/> CineServices <br> Contiene @ y .};
    P -- No --> Q[❌ **Mostrar error**];
    Q --> O;
    P -- Si --> R[💾 **Crear cliente en BD** <br> ClienteDAO <br> crear_cliente];

    R --> S[**Verificar creación exitos**a <br> ClienteDAO <br> buscar_por_dni];
    S --> T[🎉 **Registro exitoso** <br/> return cliente_creado];
```

### ◼ Detalles Técnicos del Proceso:  
- **Validación de DNI**: Se realiza directamente en CineServices usando `dni.isdigit()` y verificación de longitud.  
- **Validación de nombres**: Utiliza `ServicioValidacion.es_nombre_valido()` para nombres y apellidos.  
- **Validación de email**: Implementa verificación básica de '@' y '.' en CineServices.  
- **Verificación post-creación**: Confirma el registro exitoso buscando nuevamente el cliente.

## 🔸 Selección de Película y Sala
El proceso de selección de película se integra con la disponibilidad de salas y la gestión de capacidad para asegurar opciones de reserva viables.

Método | Propósito | Validaciones Clave
-- | -- | --
`elegir_pelicula()` | Muestra las películas disponibles y maneja la selección. | Validación de rango, manejo de errores, verificación de lista vacía.
`seleccionar_sala_y_entradas()` | Asocia salas con películas y valida la capacidad. | Disponibilidad de butacas, límites de cantidad, validación de salas existentes.
`solicitar_cantidad_entradas()` | Obtiene la cantidad de entradas deseada del usuario. | Validación numérica usando `ServicioValidacion.es_numero()`, números positivos.

### ◼ Integración entre Métodos
Importante: El método `seleccionar_sala_y_entradas()` no utiliza `solicitar_cantidad_entradas()` como método separado. En su lugar, solicita directamente la cantidad de entradas usando `input()`

### ◼ Flujo de Datos en el Contexto Principal

El flujo completo en `main.py` muestra cómo estos métodos se integran:

1. **Selección de Película**: [`main.py:49-53`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L49-L53)
   * Retorna objeto `Pelicula` seleccionada
   * Validación de selección exitosa antes de continuar

2. **Selección de Sala y Entradas**: [`main.py:56-60`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/main.py#L56-L60)
   * Usa la película para buscar salas disponibles.
   * Retorna tupla `(sala, cantidad_entradas)`.
   * Validación de disponibilidad antes del siguiente paso.

### ◼ Validaciones Específicas Implementadas

#### En `elegir_pelicula()`:
* **Manejo de listas vacías**: Verificación implícita en el bucle de enumeración
* **Validación de índices**: [`cine_services.py:121-124`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L121-L124)
* **Manejo de errores de entrada**: Captura de ValueError para entradas no numéricas

#### En `seleccionar_sala_y_entradas()`:
* **Verificación de disponibilidad de butacas**: [`cine_services.py:141-146`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L141-L146)
* **Validación de cantidad positiva**: Verifica que `cantidad_entradas > 0`
* **Límites de capacidad**: Compara con `cantidad_butacas_disponibles`

#### En `solicitar_cantidad_entradas()`:
* **Validación numérica**: [`cine_services.py:35`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L35)
* **Números positivos**: `Validación de cantidad > 0`

## 🔸 Selección y Visualización de Butacas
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
### ◼ Dependencias del Método de Selección de Butacas:
El flujo de trabajo de selección de butacas combina la visualización de la matriz con la selección interactiva de posiciones, la verificación de disponibilidad y las actualizaciones del estado de la base de datos para las butacas reservadas.

### ◼ Visualización de la Matriz de Butacas:
El método `mostrar_matriz_butacas()` crea una representación en cuadrícula de 12x12 de la disposición de los asientos de la sala que incluye: 
* **Filas premium**: Las filas 6, 7 y 8 se marcan como premium con "P"
* **Escaleras visuales**: Se insertan entre las columnas 3-4 y 9-10 para realismo
* **Estados visuales**: "X" para ocupadas, "P" para premium disponibles, " " para comunes disponibles

```
 🎥🎭  Buscando sala...  
  
 🪑🎬   Seleccione su butaca:   
  
Las filas 6, 7 y 8 son premium ⭐⭐⭐  
  
1	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
2	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
3	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
4	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
5	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
6	[P] [P] [P] Escalera  [P] [P] [P] [P] [P] Escalera  [P] [P]   
  
7	[P] [P] [P] Escalera  [P] [P] [P] [P] [P] Escalera  [P] [P]   
  
8	[P] [P] [P] Escalera  [P] [P] [P] [P] [P] Escalera  [P] [P]   
  
9	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
10	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
11	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
  
12	[ ] [ ] [ ] Escalera  [ ] [ ] [ ] [ ] [ ] Escalera  [ ] [ ]   
```

### ◼ Proceso de Selección Interactiva:
El método `seleccionar_butacas()` implementa un bucle iterativo completo:

1. **Visualización inicial**: `mostrar_matriz_butacas()` renderiza el estado actual de la sala

2. **Solicitud de ubicación**: `_solicitar_ubicacion()` valida coordenadas (1-12 para fila y columna) [`cine_services.py:155-169`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L155-L169)

3. **Verificación de disponibilidad**: `butaca_esta_disponible()` y `get_butaca()` confirman el estado [`cine_services.py:171-176`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L171-L176)

4. **Actualización de estado**: `ButacaDAO.actualizar_estado()` persiste la reserva [`cine_services.py:206-207`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L206-L207)

5. **Repetición**: El proceso se repite para cada entrada solicitada

### ◼ Integración con Sistema de Precios:
El método `obtener_precio_por_categoria()` usa el enum `TipoButaca` para determinar precios dinámicamente:

* **Butacas comunes**: $4,000 
* **Butacas premium**: $6,500 
 
## 🔸 Sistema de Selección de Combos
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

### ◼ Arquitectura de Selección de Combos:
El método `seleccionar_combos()` itera a través de los valores del enumerado `TipoCandy` para mostrar las opciones disponibles con sus precios, manejando selecciones múltiples y la validación de entrada.

### ◼ Tipos de Combos Disponibles:
El sistema utiliza el enum TipoCandy que define tres categorías de combos:

* **CHICO**: Combo Chico = 🍿 Pochoclo chico + 🥤 bebida 500cc - 5,000.
* **MEDIANO**: Combo Mediano = 🍿 Pochoclo mediano + 2 🥤 bebidas 500cc - 8,000.
* **GRANDE**: Combo Grande = 🍿 Pochoclo grande + 4 🥤 bebidas 500cc - 10,000.

### ◼ Flujo de Selección Interactiva:
El método implementa un bucle interactivo completo que incluye: 

1. **Mostrar menú**: Enumera todos los combos disponibles con precios usando `enumerate(TipoCandy, start=1)`.
2. **Entrada de usuario**: Acepta selección numérica (0 para terminar).
3. **Validación**: Verifica rango válido y maneja errores de entrada.
4. **Confirmación**: Muestra combo agregado y limpia pantalla.
5. **Repetición**: Permite seleccionar múltiples combos hasta que el usuario elija salir.

### ◼ Validaciones Implementadas:
* **Rango numérico**: Verifica que la opción esté entre 0 y `len(TipoCandy)`
* **Manejo de ValueError**: Captura entradas no numéricas con mensajes de error descriptivos
* **Opción de salida**: Permite terminar el proceso seleccionando 0

### ◼ Integración con el Flujo Principal:
El método se integra en el flujo principal del sistema como paso opcional después de la selección de butacas:

Los combos seleccionados se asocian directamente al objeto `Reserva` y se incluyen en el cálculo del precio total y el resumen final de la compra.

<h1>4. Integración de Datos </h1>

## 🔸 Coordinación de DAOs
La clase CineServices se integra con múltiples objetos de acceso a datos (DAOs) para realizar operaciones de negocio complejas.

DAO | Métodos que lo Utilizan en CineServices | Propósito
-- | -- | --
`ClienteDAO` | `verificar_y_validar_cliente()` | Búsqueda y creación de clientes.
`PeliculaDAO` | `elegir_pelicula()` | Acceso al catálogo de películas.
`SalaDAO` | `seleccionar_sala_y_entradas()` | Asociaciones sala-película.
`ButacaDAO` | `mostrar_matriz_butacas()`, `seleccionar_butacas()` | Gestión de butacas y actualizaciones de estado.
`CandyDAO` | `seleccionar_combos()` | Inventario de productos de confitería.

## 🔸 Gestión del Estado de las Entidades
La capa de servicio gestiona los cambios de estado de las entidades, particularmente para las reservas de butacas:

```python
# Patrón de actualización del estado de la butaca desde seleccionar_butacas()
butaca_seleccionada.set_estado(False)
butaca_dao.actualizar_estado(butaca_seleccionada.id_butaca, False)
```
Este patrón asegura que tanto el estado del objeto en memoria como la persistencia en la base de datos permanezcan sincronizados durante el proceso de reserva.

## 🔸 Transacciones Multi-DAO
El sistema implementa operaciones complejas que requieren coordinación entre múltiples DAOs:

**Ejemplo: Creación de Reserva**

* `ReservaDAO` colabora con `ButacaDAO` y `ClienteDAO` para construir objetos completos.
* Maneja transacciones que involucran múltiples tablas (`reserva` y `detalle_reserva`)
* Construye entidades complejas agregando datos de diferentes fuentes

## 🔸 Validación Integrada
La capa de datos implementa validación antes de la persistencia:

* `ClienteDAO` integra `ServicioValidacion` para validar nombres antes de crear clientes.
* Verificación de duplicados de DNI antes de inserción
* Validación en múltiples capas del sistema para garantizar integridad de datos

## 🔸 Manejo de Errores Distribuido
El sistema implementa manejo robusto de errores a través de todas las capas:

* Captura de excepciones específicas (`psycopg2.Error`, `ValueError`).
* Propagación controlada de errores desde DAOs hacia servicios.
* Mensajes de error contextualizados para diferentes tipos de fallas.
* Recuperación graceful ante fallos de base de datos.

## 🔸 Flujo de Datos del Sistema
El flujo principal demuestra la integración completa:

1. **Entrada**: Datos del usuario → `CineServices`
2. **Procesamiento**: `CineServices` → múltiples DAOs
3. **Persistencia:** DAOs → Base de datos
4. **Construcción**: DAOs → Entidades de dominio
5. **Salida**: Entidades → Presentación al usuario

## 🔸 Gestión de Dependencias
El sistema usa un patrón consistente de inyección de dependencias:

* Instanciación centralizada de `DatabaseConnection`.
* Inyección de conexión a todos los DAOs.
* Paso de DAOs como parámetros a métodos de servicio.
* Gestión unificada del ciclo de vida de las conexiones.

<br>

---
---

<br>
<h1 align="center" id="serviciovalidacion">📄 ServicioValidacion.py</h1>

<h1>1. Propósito y Alcance</h1>

La clase `ServicioValidacion` es una utilidad de validación centralizada que proporciona métodos estáticos para garantizar la integridad de datos en el sistema **Capybara Films**. Sus responsabilidades clave incluyen:

* **Validación de Entrada de Usuario**: Proporciona métodos estáticos para validar diferentes tipos de datos de entrada.
* **Normalización Unicode**: Maneja caracteres especiales y acentos para validación consistente.
* **Integración con Servicios**: Actúa como biblioteca compartida utilizada por `CineServices` y DAOs.
* **Inicialización de Dependencias**: Aunque principalmente estática, inicializa conexiones de base de datos para uso futuro.

## Métodos de ServicioValidacion

Método | Tipo | Descripción
-- | -- | --
`__init__()` | Instancia | Inicializa conexión a base de datos y ClienteDAO con manejo de errores.
`es_numero(cadena)` | Estático | Verifica si una cadena contiene solo dígitos numéricos.
`es_nombre_valido(cadena)` | Estático | Valida nombres con normalización Unicode y verificación alfabética.

<h1>2. Arquitectura de Integración de `ServicioValidacion`</h1>

`ServicioValidacion` actúa como una biblioteca de utilidades de validación que se integra con múltiples componentes del sistema. Aunque inicializa componentes de base de datos, su valor principal reside en sus métodos estáticos que son utilizados ampliamente por otros servicios.

```mermaid
graph TD
    subgraph Capa de Servicios
        ServicioValidacion
        CineServices
    end

    subgraph Capa de Acceso a Datos
        ClienteDAO
        DatabaseConnection
    end

    subgraph Métodos Estáticos
        es_nombre_valido
        es_numero
    end

    subgraph Tipos de Validación
        Normalizacion_Unicode
        Validacion_de_Nombres
        Validacion_Numerica
    end

    ServicioValidacion --> ClienteDAO
    ServicioValidacion --> es_nombre_valido
    ServicioValidacion --> es_numero

    CineServices --> DatabaseConnection
    CineServices --> es_numero

    ClienteDAO --> DatabaseConnection

    es_nombre_valido --> Normalizacion_Unicode
    es_nombre_valido --> Validacion_de_Nombres

    es_numero --> Validacion_Numerica
```

<h1>3. Gestión de Inicialización y Dependencias</h1>

## 🔸 Constructor e Inicialización

El constructor de `ServicioValidacion` maneja la inicialización de dependencias con manejo robusto de errores.

### ◼ Proceso de Inicialización:

1. **Conexión a Base de Datos**: Establece `DatabaseConnection` para acceso futuro.
2. **Inicialización de DAO**: Crea instancia de `ClienteDAO` con la conexión establecida.
3. **Manejo de Errores**: Captura excepciones durante la inicialización.
4. **Logging de Errores**: Proporciona mensajes descriptivos para resolución de problemas.

### ◼ Dependencias Importadas:
La clase importa las dependencias necesarias para su funcionamiento

* **ClienteDAO:** Para operaciones de datos del cliente.
* **DatabaseConnection**: Para conectividad con PostgreSQL.
* **unicodedata**: Para normalización de caracteres Unicode.

<h1>4. Métodos de Validación Estática</h1>

## 🔸 Validación Numérica - `es_numero()`

El método `es_numero()` proporciona validación simple pero efectiva para entradas numéricas.

### ◼ Implementación Técnica:
* **Método Nativo**: Utiliza if ServicioValidacion.es_numero(entrada_usuario):  
    cantidad = int(entrada_usuario)str.isdigit()` de Python.
* **Retorno Booleano**: True para cadenas que contienen solo dígitos, False en caso contrario.
* **Simplicidad**: Implementación directa sin validaciones adicionales.

### ◼ Uso en el Sistema:

El método se utiliza en `CineServices` para validar entradas de cantidad.

```pyton
if ServicioValidacion.es_numero(entrada_usuario):  
    cantidad = int(entrada_usuario)
```

## 🔸 Validación de Nombres - `es_nombre_valido()`

El método `es_nombre_valido()` implementa validación robusta con soporte Unicode completo [`ServicioValidacion.py:19-25`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L19-L25) :

### ◼ Integración en Validación de Clientes:
El método se utiliza extensivamente en el proceso de registro de clientes:

#### En CineServices [`cine_services.py:251`] :(https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L251) :

```python
if not ServicioValidacion.es_nombre_valido(nombre):  
    print("❌ Nombre inválido: Debe contener solo letras y espacios.")
```

#### En ClienteDAO [`ClienteDAO.py:13-18`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/daos/ClienteDAO.py#L13-L18) :

```python
if not ServicioValidacion.es_nombre_valido(cliente.nombre):  
    print(f"❌ Nombre inválido: {cliente.nombre}. No se registrará el cliente.")  
    return
```

<h1> 5. Integración con el Sistema de Validación</h1>

## 🔸 Patrón de Uso en `CineServices`
`ServicioValidacion` se integra como biblioteca de utilidades en el flujo principal de `CineServices`:

### ◼ Validación de Registro de Cliente:
El proceso de registro utiliza múltiples validaciones:

**1. Validación de DNI**: Realizada directamente en `CineServices` (8 dígitos numéricos).
**2. Validación de Nombres**: Utiliza `ServicioValidacion.es_nombre_valido()` para nombre y apellido.
**3. Validación de Email**: Implementada directamente en CineServices (contiene `@` y `.`) [`cine_services.py:266-267`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/cine_services.py#L266-L267).

◼ Validación de Entradas Numéricas:
Para cantidades de entradas, se utiliza la validación numérica:

if ServicioValidacion.es_numero(entrada_usuario):  
    cantidad = int(entrada_usuario)  
    if cantidad > 0:  
        return cantidad


La clase `ServicioValidacion` proporciona utilidades de validación de entrada estáticas para garantizar la integridad de datos en el sistema **Capybara Films**. Esta clase actúa como una biblioteca de validación compartida utilizada por otros servicios y DAOs del sistema.

<h1>1. Arquitectura y Propósito</h1>

La clase `ServicioValidacion` sirve como un servicio de validación centralizado que proporciona métodos estáticos para validar diferentes tipos de entrada de usuario. Aunque inicializa una conexión a base de datos y un ClienteDAO, su funcionalidad principal reside en sus métodos estáticos de validación.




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


#### Métodos de `ServicioValidacion`

| Método                         | Tipo      | Descripción                                                                 |
|--------------------------------|-----------|-----------------------------------------------------------------------------|
| [`buscar_o_registrar_cliente()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L19) | Instancia | Interactúa con la base de datos para registrar o buscar un cliente por DNI.|
| [`es_solo_digitos()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L87)            | Estático  | Similar a `es_numero()`. Verifica si una cadena contiene solo dígitos.     |
| [`es_numero()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L92)                  | Estático  | Verifica si el dato ingresado es un número. Equivale a `isdigit()`.        |
| [`es_nombre_valido()`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/services/ServicioValidacion.py#L97)           | Estático  | Verifica que el nombre solo tenga letras y espacios.                       |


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

