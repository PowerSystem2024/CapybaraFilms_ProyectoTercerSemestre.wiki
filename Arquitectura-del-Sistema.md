
```mermaid
graph TD
    subgraph Capa de Presentación
        A[🎬 main.py]
    end

    subgraph Capa de Servicios
        B[CineServices]
        C[ServicioValidacion]
    end

    subgraph Capa de Acceso a Datos
        D[📂 ClienteDAO]
        E[📂 PeliculaDAO]
        F[📂 SalaDAO]
        G[📂 ButacaDAO]
        H[📂 ReservaDAO]
        I[📂 CandyDAO]
    end

    subgraph Capa de Dominio
        subgraph Tipos/Enums
            TipoCandy[🍬 TipoCandy]
            Ubicacion[📍 Ubicacion]
            TipoButaca[🪑 TipoButaca]
            FormatoPelicula[🎬 FormatoPelicula]
        end
        Candy[🍭 Candy]
        Reserva[🎟️ Reserva]
        Sala[🏠 Sala]
        Butaca[🪑 Butaca]
        Pelicula[🎥 Pelicula]
        Cliente[👤 Cliente]
    end

    subgraph Capa de Persistencia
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

    I --> Candy
    Candy --> TipoCandy

    H --> Reserva

    F --> Sala

    G --> Butaca
    Butaca --> Ubicacion
    Butaca --> TipoButaca

    E --> Pelicula
    Pelicula --> FormatoPelicula

    D --> Cliente
```
