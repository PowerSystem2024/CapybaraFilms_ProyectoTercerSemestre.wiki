<h1 align="center" id="ubicacion"> 📄 Ubicacion.py</h1>

<h1 id="propositoubicacion">1. Propósito y Responsabilidades</h1>

La clase `Ubicacion` es un value object que representa la posición física de una butaca en el cine, encapsulando las coordenadas de fila, columna y referencia a la butaca.

## 🔸Responsabilidades principales:

* Encapsular coordenadas de posición (fila, columna).
* Mantener referencia al número de butaca.
* Proporcionar métodos de acceso y modificación controlados.
* Servir como value object para posicionamiento.

<h1 id="atributosubicacion">2. Atributos Principales</h1>

Atributo | Tipo | Propósito | Rango
-- | -- | -- | --
`fila` | int | Número de fila en la sala | 1-12
`columna` | int | Número de columna en la sala | 1-12
`butaca` | int | Número identificador de la butaca | Variable

<h1 id="metodosubicacion">3. Métodos Clave con Ejemplos de Uso</h1>

## 🔸 Acceso a Coordenadas:

```python
ubicacion = Ubicacion(6, 8, 45)  
fila = ubicacion.get_fila()      # 6  
columna = ubicacion.get_columna()  # 8  
butaca = ubicacion.get_butaca()    # 45
```

###### Fuente: [`Ubicacion.py:12-13`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/types/Ubicacion.py#L12-L13)

## 🔸 Modificación de Posición:

```python 
ubicacion.set_fila(7)      # Cambiar fila  
ubicacion.set_columna(9)   # Cambiar columna  
ubicacion.set_butaca(50)   # Cambiar número de butaca
```
###### Fuente: [`Ubicacion.py:16-17`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/types/Ubicacion.py#L16-L17)

## 🔸 Representación Textual: Ubicacion.py:33-34

```python 
    def __str__(self):
        return f"Ubicacion(fila={self.fila}, columna={self.columna}, butaca={self.butaca})"
```
###### Fuente: [`Ubicacion.py:33-34`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/types/Ubicacion.py#L33-L34)

<h1 id="integracionubicacion">4. Integración con Otras Entidades</h1>

```mermaid
graph TD
    CineServices["CineServices
    _solicitar_ubicacion"] --> UbicacionNode
    ButacaDAO --> UbicacionNode

    UbicacionNode["Ubicacion - Value Object
    - fila: int
    - columna: int
    - butaca: int
    + get_fila
    + get_columna"]

    UbicacionNode --> Butaca["Butaca
    - ubicacion: Ubicacion"]
```

## 🔸 Relaciones:

* **Con Butaca**: Encapsula la posición física de cada butaca.
* **Con CineServices**: Utilizado en `_solicitar_ubicacion()` para capturar coordenadas del usuario.
* **Con ButacaDAO**: Persistencia y consultas de ubicaciones de butacas.

<h1 id="patronesubicacion">5. Patrones de Diseño Implementados</h1>

## 🔸 Value Object Pattern:

* Representa un concepto de valor sin identidad propia.
* Encapsula coordenadas relacionadas en una sola estructura.
* Proporciona inmutabilidad conceptual para posiciones.

## 🔸 Encapsulation:

* Métodos getter/setter para acceso controlado.
* Representación textual clara para debugging.
* Separación clara entre datos y comportamiento.

Ambos tipos (`FormatoPelicula` y `Ubicacion`) demuestran diferentes enfoques en el diseño de tipos de dominio: `FormatoPelicula` como enumeración con manejo robusto de errores y `Ubicacion` como value object simple pero efectivo para encapsular coordenadas.
