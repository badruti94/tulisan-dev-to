# Clean Architecture: Keeping a Growing Backend Organized

When a backend application is first created, everything feels easy. You can place routes, validation, database queries, and business rules in a single file. However, as the system grows, files become larger and responsibilities become increasingly mixed.

Have you ever opened a file and found HTTP validation, business rules, and database queries in the same place? Changing one part can easily affect the others. That is when a more structured architecture becomes valuable.

This article explains Clean Architecture through a practical TypeScript backend example.

## What Is Clean Architecture?

Clean Architecture is an architectural pattern that separates code by responsibility. It is not only about making folders look tidy; it protects the application's core rules from changes in external technologies.

Think of databases, HTTP, and frameworks as tools. The tools can be replaced, but the business rules should remain the same.

For example, these rules do not change when the application uses REST, GraphQL, PostgreSQL, or MySQL:

- A user's email must be unique.
- A password must meet security requirements.
- One order must not be processed twice.

Those rules should not be mixed with details from Express, TypeORM, or an HTTP library.

## The Four Layers Used in This Article

Clean Architecture has several variations in real projects. To keep this discussion approachable, we will use four main groups:

1. **Domain** — concepts and rules closest to the business.
2. **Application** — application workflows and use cases.
3. **Interface** — adapters that communicate with the outside world.
4. **Infrastructure** — implementations of external technologies.

![Clean Architecture diagram: HTTP connects to Interface, Interface connects to Application, Application uses Domain abstractions, and Infrastructure implements those abstractions](https://raw.githubusercontent.com/badruti94/tulisan-dev-to/main/assets/clean-architecture.svg)

*Diagram showing Clean Architecture and the dependency direction.*

The diagram highlights an important rule: outer layers depend on inner layers, while inner layers must not depend on outer layers.

### 1. Domain

The domain is the core of the application. It contains business concepts such as `User`, `Order`, or `Invoice`.

In TypeScript, the domain may contain:

- **Entities** — objects with identity and domain behavior.
- **Value objects** — objects whose values have meaning, such as `Email` or `Money`.
- **Repository interfaces** — contracts for operations the application needs to store or retrieve data.

Example repository contract:

```ts
export interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
}
```

At this level, we declare that the application needs a way to find and store users. We have not decided whether the data will live in PostgreSQL, Redis, or an in-memory array.

A domain entity does not need to map one-to-one to a database table. A domain entity is a business model, while a database table is a persistence model. The two can differ when the requirements of the domain and the storage technology are also different.

### 2. Application

The application layer contains use cases or business workflows.

For example, registering a user might follow this process:

```text
Register a new user
1. Validate the request data.
2. Search for a user by email.
3. Reject the request if the email is already registered.
4. Create the User entity.
5. Save the user through the repository.
```

A use case does not know about HTTP routes, web frameworks, or an ORM. It communicates through domain abstractions and application services.

```ts
export class RegisterUserUseCase {
  constructor(private readonly users: UserRepository) {}

  async execute(input: RegisterUserInput): Promise<User> {
    const existingUser = await this.users.findByEmail(input.email);

    if (existingUser) {
      throw new UserAlreadyExistsError();
    }

    const user = User.create(input);
    await this.users.save(user);

    return user;
  }
}
```

This layer also uses DTOs to describe data entering or leaving a use case. A DTO is not an entity. It is a data shape created for a specific boundary or requirement.

For example:

- `RegisterUserInput` contains the `email` and `password` received from a client.
- `UserResponse` contains safe public data that may be returned to a client.
- Converting DTOs to JSON is usually handled by the interface layer.

### 3. Interface

The interface adapter layer connects the application to the outside world. It includes HTTP controllers, GraphQL resolvers, CLIs, presenters, and similar components.

This layer is responsible for:

- receiving a request;
- validating the input format;
- invoking a use case;
- converting the use-case result into a response;
- translating application errors into appropriate HTTP responses.

```ts
export class RegisterUserController {
  constructor(private readonly registerUser: RegisterUserUseCase) {}

  async handle(request: RegisterUserRequest): Promise<RegisterUserResponse> {
    const input = RegisterUserValidation.parse(request.body);
    const user = await this.registerUser.execute(input);

    return {
      status: 201,
      body: {
        id: user.id,
        email: user.email,
      },
    };
  }
}
```

Validation here usually checks input format—for example, whether an email is valid or a field is empty. A uniqueness rule such as “this email is already registered” belongs in the use case because it depends on application data and business workflow.

### 4. Infrastructure

Infrastructure contains technical details and external libraries, including:

- databases and ORMs;
- logging;
- caching;
- email providers;
- queues;
- HTTP adapters;
- repository implementations.

For example, the `UserRepository` declared in the domain can be implemented with TypeORM:

```ts
export class TypeOrmUserRepository implements UserRepository {
  constructor(private readonly repository: Repository<UserEntity>) {}

  async findById(id: string): Promise<User | null> {
    const entity = await this.repository.findOne({ where: { id } });
    return entity ? User.rehydrate(entity) : null;
  }

  async findByEmail(email: string): Promise<User | null> {
    const entity = await this.repository.findOne({ where: { email } });
    return entity ? User.rehydrate(entity) : null;
  }

  async save(user: User): Promise<void> {
    const entity = UserMapper.toPersistence(user);
    await this.repository.save(entity);
  }
}
```

With this structure, TypeORM appears only in infrastructure. If the ORM or database changes, the use case and domain rules do not need to be rewritten.

## Following a Single Request

Suppose a client sends a request to register a user:

```text
HTTP Request
    ↓
Controller / Presenter
    ↓
RegisterUserUseCase
    ↓
UserRepository (abstraction)
    ↓
TypeOrmUserRepository (implementation)
    ↓
Database
```

The execution flow starts from the outside and moves inward. When the use case needs a repository, it calls the repository contract declared near the domain.

The complete flow can be summarized as follows:

1. The controller receives the request.
2. A DTO or validation converts the request into safe input data.
3. The use case executes the application rules.
4. The use case communicates with the repository through an abstraction.
5. The infrastructure implementation accesses the database.
6. The result returns to the controller and is sent as JSON.

## The Dependency Rule

The most important rule in Clean Architecture is the **Dependency Rule**:

> Source-code dependencies must point inward. Domain code must not know about technologies in the outer layers.

In practice:

| Layer | May depend on |
| --- | --- |
| Domain | No other application layer |
| Application | Domain |
| Interface | Application and Domain |
| Infrastructure | Interface, Application, and Domain |

Infrastructure may implement an interface declared by the domain. This lets execution reach the database while source-code dependencies continue to point toward the core.

If a dependency points the wrong way—for example, a domain entity imports TypeORM—the domain becomes coupled to an external library. Replacing that library will force changes in the application's core.

## Example Folder Structure

The following structure is only an example. Folder names and the number of layers can change as long as responsibilities and dependency directions remain clear.

```text
src/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   └── repositories/
├── application/
│   ├── use-cases/
│   └── dto/
├── interface/
│   ├── controllers/
│   ├── presenters/
│   └── validations/
└── infrastructure/
    ├── database/
    ├── repositories/
    └── external-services/
```

Folders do not determine architecture. Dependencies between parts determine whether code is genuinely separated or merely moved into another directory.

## What Are the Benefits?

Clean Architecture helps when:

- business rules need to be tested without an HTTP server;
- a database or ORM may need to be replaced;
- one use case is used by multiple interfaces;
- the system begins to contain many modules;
- team members need clear boundaries for their code.

However, Clean Architecture also has a cost:

- more files and abstractions;
- a simple flow may require several classes or interfaces;
- new team members need time to understand the structure;
- decision-making can be slower for a small project.

Architecture should support system requirements; it should not become a goal by itself.

## When Is Clean Architecture a Good Fit?

Clean Architecture is suitable for applications with complex business rules or applications expected to grow over a long period.

For a small script, a one-function utility, or a simple CRUD application, introducing four layers from the start can be overengineering. It is also valid to begin with a simpler structure and refactor when responsibilities become unclear.

Signs that it may be time to introduce clearer boundaries include:

- one file has too many responsibilities;
- changing the database forces changes to business rules;
- testing a use case requires a server, framework, or database;
- a small change frequently affects many modules;
- developers struggle to decide where new code belongs.

## Conclusion

Clean Architecture does not make a system bug-free or automatically fast. It helps separate core rules from technology details so that changes become more controlled.

The main ideas to remember are:

- the domain contains core concepts and rules;
- the application orchestrates use cases;
- the interface connects the application to the outside world;
- infrastructure provides technical implementations;
- source-code dependencies point inward;
- abstractions protect core rules.

Start with the problem and the requirements, not with the number of folders. Once responsibilities become clear, Clean Architecture can help a project remain understandable as it grows.
