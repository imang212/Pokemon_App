<p align="left">
  <img src="https://img.shields.io/badge/.NET-9.0-512BD4?style=flat&logo=.net&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-13.0-239120?style=flat&logo=c-sharp&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/EF%20Core-ORM-512BD4?style=flat&logo=.net&logoColor=white" />
  <img src="https://img.shields.io/badge/API-PokeAPI-EF5350?style=flat" />
</p>

# Pokedex Explorer: .NET & Entity Framework Demo

<img width="782" height="590" alt="pokemon_app2" src="https://github.com/user-attachments/assets/79535247-310d-49d1-a138-f9b509dfd55f" />
<p></p>
<img width="784" height="591" alt="pokemon_app3" src="https://github.com/user-attachments/assets/438cfabf-96e0-4c7a-bbd3-e1e2fab4d0e7" />
<p></p>

**Pokedex Explorer** is a high-performance desktop application built with **WPF** and **Entity Framework Core**. It features a robust data pipeline that migrates complex astronomical-style data from **PokéAPI** into a structured **PostgreSQL** relational database, optimized for real-time filtering and search.

## Project Structure
```bash
├── PokedexExplorer/                              # Main WPF Application
│   ├── PokedexExplorer/Data/                     # DbContext, PokéAPI fetcher, search, and detail logic
│   ├── PokedexExplorer/Model/                    # Entity Framework data models (Pokemon, Move, etc.)
│   ├── PokedexExplorer/App.xaml                  # Application resources and startup
│   ├── PokedexExplorer/MainWindow.xaml           # Main UI layout
│   ├── PokedexExplorer/PokedexExplorer.csproj    # Project build file
│   └── PokedexExplorer.sln                       # Visual Studio solution
├── ORM_presentation_CZ.pdf                       # Project presentation in Czech
├── ORM_presentation_EN.pdf                       # Project presentation in English
├── TUTORIAL.md                                   # Step-by-step educational guide
├── TUTORIAL_CZ.md                                # Step-by-step educational guide in Czech
├── LICENSE                                       # BSD 3-Clause License
└── README.md                                     # Project readme
```

## Key Features
- **Data Ingestion:** Custom script to fetch and reformat PokéAPI (NoSQL-like) data into PostgreSQL.
- **ORM Mastery:** Implementation of **Code-First** approach with Entity Framework.
- **Advanced Filtering:** Real-time search by Name, Type, Abilities, Moves, and physical stats.
- **Complex Modeling:** Handles 1:N and M:N relationships (Evolution chains, Pokémon-Move sets).

## Prerequisites
Before you begin, ensure you have the following installed on your system:
- **Operating System**: Windows 10/11, Ubuntu 20.04+, or macOS.
- **PostgreSQL 17**: A relational database server to store Pokémon data. Download [here](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
- **Visual Studio 2022**: With the **.NET Desktop Development** workload installed (for WPF support). You can download from this [page](https://visualstudio.microsoft.com/cs/)
- **.NET 9.0 SDK**: The latest .NET runtime and software development kit. It will be downloaded with Visual Studio

## Quick Start
### 1. Database initialization
The raw PostgreSQL data cluster (`pokemondb/`) is not tracked in this repository. To run the application with your own PostgreSQL instance:
1. Ensure PostgreSQL 17 is installed and running (the app defaults to port `5433`; update `PokemonDbContext.cs` if your server uses port `5432` or different credentials).
2. Configure the credentials passed to `new PokemonDbContext(username, password)` in `PokedexExplorer/PokedexExplorer/MainWindow.xaml.cs` (currently `"skyre"`, `""`).
3. On the first run against an empty database, set `INITIALIZE_TABLES = true` and `INITIALIZE_DATA = true` in `PokedexExplorer/PokedexExplorer/MainWindow.xaml.cs` to create the schema and fetch data from PokéAPI (set them back to `false` afterwards).

For detailed instructions, see [TUTORIAL.md](TUTORIAL.md) (or [TUTORIAL_CZ.md](TUTORIAL_CZ.md)).

### Database configuration (if needed)
**Adjusting Port and Credentials**

In `PokedexExplorer/PokedexExplorer/Data/PokemonDbContext.cs`, locate the `OnConfiguring` method and adjust the connection string to match your PostgreSQL setup:

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder) {
    optionsBuilder.UseNpgsql("Host=localhost;Port=5433;Username=" + this.name + ";Password=" + password + ";Database=postgres;Client Encoding=UTF8;");
}
```

## Building and Running the Project
You can build and run the application in visual studio or directly from the command line using the .NET CLI.:
1. Open a Windows PowerShell terminal in the root directory of the repository.
2. Execute the following command in console:
```powershell
dotnet run --project .\PokedexExplorer\PokedexExplorer\PokedexExplorer.csproj
```
or 
```powershell
dotnet run --project <your_repository_path>\PokedexExplorer\PokedexExplorer\PokedexExplorer.csproj
```

What happens during `dotnet run`:
- **Restore:** The system automatically downloads all required **NuGet dependencies** (Npgsql, EF Core, etc.).
- **Build:** Compiles the C# code into an executable application.
- **Execution:** Launches the **Pokedex Explorer WPF** window.

> Now you can enjoy your pokemon exploring.

## Learn with this Project
Here is a comprehensive educational, step-by-step tutorial for anyone who wants to learn how to build this from scratch:

### [ Read the Full Step-by-Step Tutorial here](TUTORIAL.md)

## Disclaimer & Attribution
*Educational project only. Not affiliated with Nintendo/The Pokémon Company.*
- **Data:** [PokéAPI](https://pokeapi.co/) (BSD 3-Clause License).
- **Sprites:** Owned by Nintendo, used here under educational fair use.
