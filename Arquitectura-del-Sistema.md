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