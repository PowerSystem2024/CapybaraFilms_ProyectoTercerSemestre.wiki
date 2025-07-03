<h1 align="center" id="formatopelicula"> 📄 FormatoPelicula.py</h1>

<h1 id="propositoformato">1. Propósito y Responsabilidades</h1>

La enumeración `FormatoPelicula` define los formatos de proyección disponibles para películas en el sistema **Capybara Films**, con costos adicionales asociados y manejo robusto de errores.

## 🔸 Responsabilidades principales:

* Definir formatos de proyección disponibles (2D y 3D).
* Encapsular costos adicionales por formato.
* Proporcionar acceso seguro a propiedades con manejo de errores.
* Garantizar consistencia en el sistema de precios de formatos.

<h1 id="valoresformato">2. Valores y Estructura de Precios</h1>

Formato | Tipo | Precio Extra | Descripción
-- | -- | -- | --
`DOS_D` | "2D" | $0 | Formato 2D sin costo adicional
`TRES_D` | "3D" | $1,000 | Formato 3D con costo adicional

<h1 id="metodosformato">3. Métodos Clave con Ejemplos de Uso</h1>

## 🔸 Acceso Seguro a Propiedades:
```python
    # Propiedad para acceder al tipo de formato de manera segura
    @property
    def tipo(self):
        try:
            return self._tipo
        except AttributeError:
            # Lanza excepción si el atributo no está definido correctamente
            raise ReservaException("El tipo del formato de película no está definido correctamente.")
```
###### Fuente: [`FormatoPelicula.py:22-27`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/types/FormatoPelicula.py#L22-L27)

## 🔸 Conversión de Formato en Pelicula:

```python
    def convertir_formato(self, formato):
        """Convierte un valor como '2D' o '3D' en un miembro del enum FormatoPelicula."""
        for miembro in FormatoPelicula:
            if miembro.get_tipo() == formato:
                return miembro
        raise ValueError(f"Formato inválido: {formato}")  # Lanzar una excepción si el formato no es válido
```
###### Fuente: [`Pelicula.py:13-18`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/Pelicula.py#L13-L18)

<h1 id="erroresformato">4. Manejo de Errores Avanzado</h1>

La enumeración `FormatoPelicula` implementa manejo robusto de errores mediante excepciones personalizadas:

## 🔸 Reservadamente personalizada: 
```python
# Excepción personalizada para manejar errores específicos de reservas
class ReservaException(Exception):
    """Excepción personalizada para errores en reservas."""
    pass
```
###### Fuente: [`FormatoPelicula.py:5-7`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/types/FormatoPelicula.py#L5-L7)

## 🔸 Validación en propiedades y métodos:

* Las propiedades tipo y precio_extra incluyen manejo de AttributeError.
* Los métodos `get_tipo()` y `get_precio_extra()` proporcionan acceso alternativo con validación.
* Todas las fallas lanzan `ReservaException` con mensajes descriptivos.

<h1 id="integracionformato">5. Integración con Otras Entidades</h1>

```mermaid
graph TD
    PeliculaDAO --> FormatoPeliculaNode
    CineServices --> FormatoPeliculaNode

    FormatoPeliculaNode["FormatoPelicula (Enum)
    DOS_D: $0
    TRES_D: $1,000
    + get_tipo()
    + get_precio_extra()"]

    FormatoPeliculaNode --> Pelicula["Pelicula
    - formato: FormatoPelicula
    + convertir_formato()"]
    FormatoPeliculaNode --> ReservaException["ReservaException
    Custom Domain Exception"]
```

## 🔸 Relaciones:

* **Con Pelicula**: Define el formato de proyección y costos adicionales.
* **Con ReservaException**: Utiliza excepción personalizada para errores de dominio.
* **Con PeliculaDAO:** Persistencia de información de formato.
* **Con CineServices**: Selección de películas con diferentes formatos.

