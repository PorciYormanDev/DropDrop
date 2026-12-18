- DropDrop.Domain: Entidades, enums y reglas de negocio.
- DropDrop.Shared: Librería de clases ligera para DTOs, requests/responses yenums compartidos.
- DropDrop.Application: Casos de uso, interfaces de servicios/repositorios y orquestación (mapeado entre entidades y DTOs).
- DropDrop.Infrastructure: AppDbContext de EF Core con SQLite y las migraciones.
- DropDrop.Web y DropDrop.Web.Client: Frontera de presentación.

PROHIBIDO REFERENCIAR:
- DropDrop.Domain: Application, Infrastructure, Web, Web.Client
- DropDrop.Shared: Nada (DTOs y contratos puros)
- DropDrop.Application: Domain, Shared
- DropDrop.Infrastructure: Domain, Application
- DropDrop.Web.Client: Shared
- DropDrop.Web: Application, Infrastructure, Shared, Web.Client