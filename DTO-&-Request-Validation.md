# Data transfer object
A data transfer object, often referred to as a DTO, serves as an object employed for the validation of data and the specification of data structures transmitted to your Nest applications. While DTOs share similarities with interfaces, they diverge from interfaces in the following aspects:
* Interfaces are employed for both type-checking and defining the structure of data.
* A DTO serves the purposes of type-checking, defining data structure, and validating data.
* Interfaces vanish during compilation because they are inherent to TypeScript and do not exist in JavaScript.
* DTOs are defined using classes, which are supported in native JavaScript, and therefore, they persist even after compilation.

DTOs alone can only do type-checking and structure definition. To run data validations using DTOs, you’ll need to use the NestJS ValidationPipe.

# Validation Mechanisms
Pipes are used to validate data in NestJS. Data passing through a pipe is evaluated, if it passes the validation test, it is returned unmodified; otherwise, an error is thrown.

NestJS has 8 inbuilt pipes, but you’ll be focusing on the **_ValidationPipe_** which makes use of the **_class-validator_** package, because it abstracts a lot of verbose code and makes it easy to validate data using decorators.