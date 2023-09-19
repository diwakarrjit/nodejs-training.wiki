# Data transfer object
A data transfer object, often referred to as a DTO, serves as an object employed for the validation of data and the specification of data structures transmitted to your Nest applications. While DTOs share similarities with interfaces, they diverge from interfaces in the following aspects:
* Interfaces are employed for both type-checking and defining the structure of data.
* A DTO serves the purposes of type-checking, defining data structure, and validating data.
* Interfaces vanish during compilation because they are inherent to TypeScript and do not exist in JavaScript.
* DTOs are defined using classes, which are supported in native JavaScript, and therefore, they persist even after compilation.

DTOs alone can only do type-checking and structure definition. To run data validations using DTOs, you’ll need to use the NestJS ValidationPipe.

# Providers (Services, Repositories, Factories and so on.)
Providers are a fundamental concept in Nest. Many of the basic Nest classes may be treated as a provider – services, repositories, factories, helpers, and so on. The main idea of a provider is that it can be injected as a dependency; this means objects can create various relationships with each other.

## Scopes
Providers normally have a lifetime ("scope") synchronized with the application lifecycle. When the application is bootstrapped, every dependency must be resolved, and therefore every provider has to be instantiated. Similarly, when the application shuts down, each provider will be destroyed. However, there are ways to make your provider lifetime request-scoped as well.

Scope | Description
--|--
DEFAULT | A single instance of the provider is shared across the entire application. The instance lifetime is tied directly to the application lifecycle. Once the application has bootstrapped, all singleton providers have been instantiated. Singleton scope is used by default.
| REQUEST | A new instance of the provider is created exclusively for each incoming request. The instance is garbage-collected after the request has completed processing.
| TRANSIENT | Transient providers are not shared across consumers. Each consumer that injects a transient provider will receive a new, dedicated instance.


# Validation Mechanisms
Pipes are used to validate data in NestJS. Data passing through a pipe is evaluated, if it passes the validation test, it is returned unmodified; otherwise, an error is thrown.

NestJS has 8 inbuilt pipes, but you’ll be focusing on the **_ValidationPipe_** which makes use of the **_class-validator_** package, because it abstracts a lot of verbose code and makes it easy to validate data using decorators.