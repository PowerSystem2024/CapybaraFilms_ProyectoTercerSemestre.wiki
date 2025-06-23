
```mermaid
graph TD
    subgraph Capa de Presentación
        UI[Interfaz de Usuario<br>Terminal / Consola]
        main_py[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/python.svg' width='20' height='20' /> main.py<br>Punto de entrada]
    end

    subgraph Capa de Servicios
        CineServices[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/java.svg' width='20' height='20' /> CineServices<br>Lógica de negocio]
        ServicioValidacion[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/check.svg' width='20' height='20' /> ServicioValidacion<br>Validaciones]
    end

    subgraph Capa de Acceso a Datos
        CandyDAO[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/database.svg' width='20' height='20' /> CandyDAO]
        ReservaDAO[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/database.svg' width='20' height='20' /> ReservaDAO]
        SalaDAO[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/database.svg' width='20' height='20' /> SalaDAO]
        ButacaDAO[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/database.svg' width='20' height='20' /> ButacaDAO]
        PeliculaDAO[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/database.svg' width='20' height='20' /> PeliculaDAO]
        ClienteDAO[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/database.svg' width='20' height='20' /> ClienteDAO]
    end

    subgraph Capa de Dominio
        Candy[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/candy.svg' width='20' height='20' /> Candy]
        Reserva[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/ticket.svg' width='20' height='20' /> Reserva]
        Sala[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/theater.svg' width='20' height='20' /> Sala]
        Butaca[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/chair.svg' width='20' height='20' /> Butaca]
        Pelicula[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/film.svg' width='20' height='20' /> Pelicula]
        Cliente[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/user.svg' width='20' height='20' /> Cliente]
    end

    subgraph Tipos / Enums
        TipoCandy[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/enum.svg' width='20' height='20' /> TipoCandy]
        Ubicacion[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/enum.svg' width='20' height='20' /> Ubicacion]
        TipoButaca[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/enum.svg' width='20' height='20' /> TipoButaca]
        FormatoPelicula[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/enum.svg' width='20' height='20' /> FormatoPelicula]
    end

    subgraph Capa de Datos
        DatabaseConnection[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/settings.svg' width='20' height='20' /> DatabaseConnection<br>Gestor de conexión]
        PostgreSQL[<img src='https://raw.githubusercontent.com/walkxcode/MERMAID-CHEAT-SHEET/master/img/icons/postgresql.svg' width='20' height='20' /> PostgreSQL<br>Base de Datos]
    end

    UI --> main_py
    main_py --> CineServices
    main_py --> ServicioValidacion

    CineServices --> ClienteDAO
    CineServices --> PeliculaDAO
    CineServices --> ButacaDAO
    CineServices --> SalaDAO
    CineServices --> ReservaDAO
    CineServices --> CandyDAO

    ServicioValidacion --> ClienteDAO
    ServicioValidacion --> PeliculaDAO
    ServicioValidacion --> ButacaDAO
    ServicioValidacion --> SalaDAO
    ServicioValidacion --> ReservaDAO
    ServicioValidacion --> CandyDAO

    ClienteDAO --> DatabaseConnection
    PeliculaDAO --> DatabaseConnection
    ButacaDAO --> DatabaseConnection
    SalaDAO --> DatabaseConnection
    ReservaDAO --> DatabaseConnection
    CandyDAO --> DatabaseConnection

    DatabaseConnection --> PostgreSQL

    ClienteDAO -.-> Cliente
    PeliculaDAO -.-> Pelicula
    ButacaDAO -.-> Butaca
    SalaDAO -.-> Sala
    ReservaDAO -.-> Reserva
    CandyDAO -.-> Candy

    Pelicula -.-> FormatoPelicula
    Butaca -.-> TipoButaca
    Sala -.-> Ubicacion
    Candy -.-> TipoCandy

    CineServices -.-> Cliente
    CineServices -.-> Pelicula
    CineServices -.-> Butaca
    CineServices -.-> Sala
    CineServices -.-> Reserva
    CineServices -.-> Candy

```

(guardar para modificar luego)

```mermaid
graph TD
    subgraph Capa de Presentación
        main_py[main.py<br>Punto de Entrada<br>Orquestador del Flujo]
    end

    subgraph Capa de Servicios
        CineServices[CineServices<br>Lógica de Negocio]
        ServicioValidacion[ServicioValidacion<br>Validaciones]
    end

    subgraph Capa de Acceso a Datos
        ClienteDAO[ClienteDAO<br>Gestión de Clientes]
        PeliculaDAO[PeliculaDAO<br>Gestión de Películas]
        SalaDAO[SalaDAO<br>Gestión de Salas]
        ButacaDAO[ButacaDAO<br>Gestión de Butacas]
        CandyDAO[CandyDAO<br>Gestión de Combos]
        ReservaDAO[ReservaDAO<br>Gestión de Reservas]
    end

    subgraph Entidades de Dominio
        Cliente[Cliente]
        Pelicula[Película]
        Sala[Sala]
        Butaca[Butaca]
        Candy[Candy]
        Reserva[Reserva]
    end

    subgraph Capa de Infraestructura
        DatabaseConnection[DatabaseConnection<br>Conectividad PostgreSQL]
        PostgreSQL[PostgreSQL<br>Base de Datos]
    end

    main_py --> CineServices
    main_py --> ServicioValidacion

    CineServices --> ClienteDAO
    CineServices --> PeliculaDAO
    CineServices --> SalaDAO
    CineServices --> ButacaDAO
    CineServices --> CandyDAO
    CineServices --> ReservaDAO

    ServicioValidacion --> ClienteDAO
    ServicioValidacion --> PeliculaDAO
    ServicioValidacion --> SalaDAO
    ServicioValidacion --> ButacaDAO
    ServicioValidacion --> CandyDAO
    ServicioValidacion --> ReservaDAO

    ClienteDAO --> DatabaseConnection
    PeliculaDAO --> DatabaseConnection
    SalaDAO --> DatabaseConnection
    ButacaDAO --> DatabaseConnection
    CandyDAO --> DatabaseConnection
    ReservaDAO --> DatabaseConnection

    DatabaseConnection --> PostgreSQL

    ClienteDAO --> Cliente
    PeliculaDAO --> Pelicula
    SalaDAO --> Sala
    ButacaDAO --> Butaca
    CandyDAO --> Candy
    ReservaDAO --> Reserva

    CineServices --> Cliente
    CineServices --> Pelicula
    CineServices --> Sala
    CineServices --> Butaca
    CineServices --> Candy
    CineServices --> Reserva
```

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

    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    C --> I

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