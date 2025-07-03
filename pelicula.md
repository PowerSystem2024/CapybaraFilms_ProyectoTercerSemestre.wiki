<h1 align="center" id="pelicula">📄 Pelicula.py</h1>

<h1 id="propositopelicula">1. Propósito y Responsabilidades</h1>

La entidad `Pelicula` encapsula toda la información relacionada con las películas disponibles en el sistema de cine.

## 🔸 Responsabilidades principales:

* Almacenar información completa de películas (título, director, duración, etc.)
* Gestionar formatos de proyección (2D/3D)
* Proporcionar métodos de acceso y modificación controlados
* Convertir formatos de string a enumeraciones

<h1 id="atributospelicula">2. Atributos Principales</h1>

Atributo | Tipo | Propósito | Validación
-- | -- | -- | --
`id_pelicula` | int | Identificador único | Asignado por BD
`nombre` | str | Título de la película | Requerido
`director` | str | Director de la película | Requerido
`duracion` | int | Duración en minutos | Número positivo
`genero` | str | Género cinematográfico | Texto libre
`idioma` | str | Idioma de la película | Texto libre
`formato` | FormatoPelicula | Formato de proyección | Enum 2D/3D

<h1 id="metodospelicula">3. Métodos Clave con Ejemplos de Uso</h1>

## 🔸 Conversión de Formato:

```python
pelicula = Pelicula(1, "Avatar", "James Cameron", 180, "Sci-Fi", "Inglés", "3D")  
formato_enum = pelicula.convertir_formato("3D")  # Convierte string a enum
```

###### Fuente: [`Pelicula.py:13-18`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/Pelicula.py#L13-L18)

## 🔸 Métodos Getter/Setter:
```python
pelicula.set_nombre("Avatar: El Camino del Agua")  
pelicula.set_duracion(192)  
print(f"Película: {pelicula.get_nombre()}, Duración: {pelicula.get_duracion()} min")
```
###### Fuente: [`Pelicula.py:20-25`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/Pelicula.py#L20-L25)

## 🔸 Gestión de Formato:
```python
    def get_formato(self) -> FormatoPelicula:
        """Devuelve el formato de la película."""
        return self.formato

    def set_formato(self, formato: FormatoPelicula):
        """Establece un nuevo formato a la película."""
        self.formato = formato
```
###### Fuente: [`Pelicula.py:59-65`](https://github.com/PowerSystem2024/CapybaraFilms_ProyectoTercerSemestre/blob/main/CapybaraFilms/domain/entities/Pelicula.py#L59-L65)

<h1 id="errorespelicula">4. Manejo de Errores</h1>

La entidad `Pelicula` implementa manejo de errores específico:

* **Formato inválido**: Lanza `ValueError` si el formato no existe en el enum.
* **Validación de tipos**: Los setters incluyen type hints para validación.
* **Conversión segura**: El método `convertir_formato()` valida antes de convertir.

<h1 id="integracionpelicula">5. Integración con Otras Entidades</h1>

```mermaid
graph TD
    Sala --> PeliculaNode
    PeliculaDAO --> PeliculaNode
    CineServices --> PeliculaNode

    subgraph PeliculaSubgraph
        PeliculaNode["Pelicula
        - nombre: str
        - director: str
        - duracion: int
        - formato: FormatoPelicula"]
    end

    PeliculaNode --> FormatoPelicula["FormatoPelicula DOS_D/TRES_D"]
```
## 🔸 Relaciones:

* **Con FormatoPelicula**: Enum para formatos de proyección con precios adicionales
* **Con Sala**: Asociación película-sala para proyecciones
* **Con PeliculaDAO**: Persistencia y consultas del catálogo
* **Con CineServices**: Selección de películas en el flujo de reserva

<h1 id="textualpelicula">6. Representación Textual </h1>

La representación `__str__` proporciona una vista completa de todos los atributos de la película, útil para debugging y logging del sistema.

<h1 id="patronespelicula">7. Patrones de Diseño Implementados</h1>

**Encapsulación:** Todos los atributos tienen métodos getter/setter dedicados.
**Type Safety:** Integración con enums para garantizar valores válidos.
**Domain Validation:** Validación de formatos en el nivel de dominio.

Ambas entidades (`Butaca` y `Pelicula`) demuestran principios sólidos de diseño de dominio, manteniendo la lógica de negocio encapsulada y proporcionando interfaces claras para su uso en las capas superiores del sistema.