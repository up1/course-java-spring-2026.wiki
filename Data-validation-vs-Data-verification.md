# Data validation vs Data verification

|  Feature | Data validation  |  Data verification |
|---|---|---|
|Primary Goal | Check structural shape and data formats | Check business rules and truth metrics |
|Context | Independent of application state | Dependent on context or external databases. |
|Questions Asked | Is email a string?" or "Is age a number?" | Is this email registered?" or "Is the user over 18?" |
|Execution Phase | At the boundaries (API entry, Form submit) | In the domain layer (Services, Use Cases) |