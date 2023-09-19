### Installing and using Nest CLI
_npm install -g @nestjs/cli_

this will install nest globally. Once it is installed test it by running help command . Help command will display all available nest commands.

_nest --help_

Now create a project with below command. This will create a directory with the same name and place the code inside it.

_nest new nest-backend-api_

Now its time to test the new web server. try running below command

_npm run start:dev_

if anyone interested in reading more about the nest cli. Please use this link to explore more about it.
https://docs.nestjs.com/cli/usages


## Project Directory Structure
Entire application source code reside under src folder. and **main.ts** file is the entry point of the application.

It is recommended to create modules inside a NestJS project. AppModule is default module of the NestJS project. Also, It is a recommended practice because it aligns with the framework's design principles, promotes code organization, separation of concerns, and modularity in the application.

![image](https://github.com/diwakarrjit/nodejs-training/assets/198263/c28b59b7-3345-4e21-8999-8790434f9af4)

The Module is comprised of controllers, services, entities and other building blocks.
Modules are defined in their own module files, and the class decorator @Module is used to describe them

cli command to create a module

_nest g module user_

cli command to create a controller inside module

_nest g controller user/user --flat_