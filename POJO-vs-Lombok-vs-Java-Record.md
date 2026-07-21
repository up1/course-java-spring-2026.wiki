## POJO vs Lombok vs Java Record

Feature | Plain Old Java Object (POJO) | Project Lombok | Java Record
-- | -- | -- | --
Primary Intent | Unrestricted Java Class | Boilerplate Reduction Library | Immutable Data Carrier
Mutability | Mutable by default | Fully configurable | Strictly Immutable
Inheritance | Supports extends/implements | Supports extends/implements | Interfaces only (implicitly final)
Dependencies | None (Native) | Third-party plugin | None (Native Java 16+)
Methods Generated | Manual / IDE Generated | Hidden via Annotations | Native implicit Accessors



