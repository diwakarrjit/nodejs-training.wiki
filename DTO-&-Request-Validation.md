# Data transfer object
A data transfer object, commonly called a DTO, is an object used to validate data and define data structure sent into your Nest applications. DTOs are similar to interfaces, but differ from interfaces in the following ways:
* Interfaces are used for type-checking and structure definition.
* A DTO is used for type-checking, structure definition, and data validation.
* Interfaces disappear during compilation, as it’s native to TypeScript and doesn't exist in JavaScript.
* DTOs are defined using classes that are supported in native JavaScript. Hence, it remains after compilation.
DTOs alone can only do type-checking and structure definition. To run data validations using DTOs, you’ll need to use the NestJS ValidationPipe.

# Validation Mechanisms
Pipes are used to validate data in NestJS. Data passing through a pipe is evaluated, if it passes the validation test, it is returned unmodified; otherwise, an error is thrown.

NestJS has 8 inbuilt pipes, but you’ll be focusing on the **_ValidationPipe_ ** which makes use of the **_class-validator_** package, because it abstracts a lot of verbose code and makes it easy to validate data using decorators.