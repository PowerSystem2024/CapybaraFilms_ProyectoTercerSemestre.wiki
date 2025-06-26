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
