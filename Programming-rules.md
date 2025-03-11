# Programming Rules

## Architecture
The project follows Clean Architecture in Next.js.

## General Rules
- Follow TypeScript naming conventions ([Reference](https://gist.github.com/anichitiandreea/e1d466022d772ea22db56399a7af576b#spaces))
  - PascalCase: Classes and interfaces
  - camelCase: Variables and functions
  - UPPER_SNAKE_CASE: Constants
- Avoid using `any`. All types must be properly defined, including function and method arguments and return values.
- The project follows a class-based methodology:
  - Use cases, controllers, utilities, entities, etc., must be defined as classes that group related functionalities.
- Where getters and setters exist, they must be used instead of accessing object attributes directly.

## Architecture Layers

### Application Layer
- Defines the concrete implementation of use cases.
- Does not communicate directly with the database; uses dependency inversion to rely on repository interfaces.
- This layer defines:
  - **Repository interfaces** (one per entity).
  - **Service interfaces** (one per service).
  - **Use cases** (one per defined entity).
- Use cases **must only depend** on repositories, utilities, or services.

### Domain Layer
- Contains the application's entities.
- Entities **must not depend** on any external components.
- Each entity must define:
  - Attributes.
  - Getters and setters.
  - Methods specific to the entity.

### Infrastructure Layer
- Contains concrete implementations of services and repositories.
- Manages:
  - **Schemas and database connections**.
  - **Concrete repositories** that implement the interfaces defined in the Application layer.
- Infrastructure should be completely separated from business logic, allowing database changes without affecting the core application.

### Interface Adapters Layer
- Contains **controllers**, which must:
  - Retrieve input parameters (query params, path params, requests, etc.).
  - Redirect to a use case.
  - Return the obtained result in a `PageData` object.
- Each application component has its specific controller.

### Shared Layer
- Contains **utility functions** that are reusable across the application.
- Organized in classes with static methods or instances grouping related functionalities.

## Frontend and Pages
- The frontend is located in the `/app` folder.
- **Structure rules:**
  - No page should contain static code; internationalization is used for dynamic text.
  - Inside `/app`:
    - `[locale]/` stores language and region-adapted pages.
    - `components/` contains reusable UI elements.
  - A folder with `()` in its name is not included in the URL path.
  - Each folder with a `page.tsx` file represents an application page.

### Page Rules
- Each page must:
  - Define metadata (`title`, `description`).
  - Exclusively call the **corresponding controller** to fetch data.
  - Contain no business logic, only render the obtained data.
