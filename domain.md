<h1 id="inicio">arriba</h1>

## 📖 Contenido:
* [ 📁 **Domain/**](#domain)
  * [1. Proposito y Responsabilidades](#proposito)
  * [2. Arquitectura del Dominio](#arquitecturadeldominio)
  * [3. Integración con el Sistema](#integracionconelsistema)
* [ 🔑 **Entidades Principales**](#entidadesprincipales)
  * [📄 **Cliente.py**](#cliente)
     * [1. Propósito y Responsabilidades](#propositocliente)
     * [](#)
     * [](#)
     * [](#)
     * [](#)


<h1 id="domain" align="center">📁 Domain/</h1>

La Capa de Dominio constituye el corazón del sistema **Capybara Films**, encapsulando la lógica de negocio fundamental y las reglas que gobiernan las operaciones de reserva de cine. Esta capa implementa los principios de **Domain-Driven Design** _(DDD)_, manteniendo la independencia de la infraestructura y enfocándose exclusivamente en los conceptos del negocio.

<h1 id="proposito">1. Propósito y Responsabilidades</h1>

La capa de dominio tiene como objetivo principal modelar los conceptos del mundo real del negocio cinematográfico en código, proporcionando:

* **Entidades de Negocio**: Representan los objetos principales del dominio como `Cliente.py` , `Reserva.py` , `Butaca.py` , `Pelicula.py` , `Sala.py` y `Candy.py`.

* **Reglas de Negocio**: Implementa validaciones y lógica específica del dominio directamente en las entidades, como las validaciones de DNI en [`Cliente.py:37-40`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/Cliente.py#L36-L40) y el cálculo de precios en [`Reserva.py:28-55`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/Reserva.py#L28-L55).

* **Tipos de Dominio**: Define enumeraciones y value objects que garantizan consistencia y type safety, incluyendo `TipoButaca.py` , `TipoCandy.py` , `FormatoPelicula.py` y `Ubicacion.py`.

<h1 id="arquitecturadeldominio">2. Arquitectura del Dominio</h1>

El diseño sigue patrones establecidos de DDD:

* **Aggregate Root**: La entidad `Reserva` actúa como agregado raíz, coordinando todas las operaciones relacionadas con una reserva de cine.
* **Value Objects**: `Ubicacion` proporciona inmutabilidad para las posiciones de butacas.
* **Domain Services**: La lógica de negocio está distribuida entre las entidades apropiadas.
* **Enumerations**: Los tipos como `TipoButaca` y `TipoCandy` encapsulan tanto valores como comportamiento relacionado.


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

<h1 id="integracionconelsistema">3. Integración con el Sistema</h1>

Esta capa se integra de manera limpia con las otras capas del sistema:

* **Servicios**: `cine_services.py` orquesta las operaciones utilizando las entidades de dominio
* **Acceso a Datos**: Los DAOs persisten y recuperan las entidades manteniendo su integridad
* **Presentación**: `main.py` coordina el flujo de usuario a través de las capas superiores

La separación clara de responsabilidades permite que la lógica de negocio permanezca estable e independiente de cambios en la infraestructura o la presentación, facilitando el mantenimiento y la evolución del sistema.

---

<h1 align="center" id="entidadesprincipales"> 🔑 Entidades Principales </h1>

---

<h1 align="center" id="cliente"> 📄 Cliente.py</h1>

<h1 id="propositocliente">1. Propósito y Responsabilidades</h1>

La entidad `Cliente` representa a los usuarios del sistema de cine con validaciones integradas para garantizar la integridad de los datos.

<h1 id="responsibilidadesclientes">2. Responsabilidades principales</h1>

* Almacenar información personal del cliente (DNI, nombre, apellido, email).
* Validar datos de entrada según reglas de negocio.
* Proporcionar acceso controlado a los atributos mediante getters/setters.
* Servir como identificador único para las reservas.

<h1 id="atributosclientes">3. Atributos Principales</h1>

Atributo | Tipo | Propósito | Validación
-- | -- | -- | --
`id_cliente` | int | Identificador único en BD | Asignado automáticamente
`dni` | str | Documento de identidad | Solo números, 8 dígitos
`nombre` | str | Nombre del cliente | No vacío, solo letras y espacios
`apellido` | str | Apellido del cliente | No vacío, solo letras y espacios
`email` | str | Correo electrónico | Debe contener '@' y '.'

<h1 id="metodosclientes">4. Métodos Clave con Ejemplos de Uso</h1>

## 🔸 Validación de DNI:

```python
# Ejemplo de uso  
cliente = Cliente()  
try:  
    cliente.set_dni("12345678")  # Válido  
    cliente.set_dni("1234567a")  # Lanza ValueError  
except ValueError as e:  
    print(f"Error: {e}")
```

## 🔸 Validación de Nombres:

```python
# Ejemplo de uso  
try:  
    cliente.set_nombre("Juan Carlos")  # Válido  
    cliente.set_nombre("")  # Lanza ValueError  
except ValueError as e:  
    print(f"Error: {e}")
```

## 🔸 Validación de Email:

```python
falta esto
```

<h1 id="erroresclientes">5. Manejo de Errores</h1>

La entidad `Cliente` implementa validación defensiva mediante excepciones `ValueError`:

* **DNI inválido**: "El DNI debe contener solo números"
* **Nombre/Apellido vacío**: "El nombre/apellido no puede estar vacío"
* **Email inválido**: "El email no es válido"

<h1 id="integracioncliente">6. Integración con Otras Entidades</h1>

```mermaid
classDiagram
    ServicioValidacion : +es_nombre_valido()

    class Cliente {
        - dni: str
        - nombre: str
        - apellido: str
        - email: str
    }

    class Reserva {
        - cliente: Cliente
    }

    class ClienteDAO {
        +buscar_por_dni()
    }

    ServicioValidacion --> Cliente

    Cliente "1" --o "1" Reserva : cliente
    Cliente --> ClienteDAO
```

## 🔸 Relaciones:

* **Con Reserv**a: Un cliente puede tener múltiples reservas.
* **Con ClienteDAO**: Persistencia y recuperación de datos.
* **Con ServicioValidacion**: Validación adicional de nombres.


---

<div align="center"><a href="#inicio">⬆️ Volver arriba</a></div>