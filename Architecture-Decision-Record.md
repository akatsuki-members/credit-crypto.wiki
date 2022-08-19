> Documenting architectural decisions helps a project succeed by helping current and future contributors understand the reasons for doing things a certain way.

## How to use?

* Please follow this template to add decision records.

    | Why?          | What/How?     | Status        | Consequences |
    | ------------- | ------------- | ------------- | ------------- |
    | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
    | Content Cell  | Content Cell  | Content Cell  | Content Cell  |

    ```yaml
    Number/Date: A unique increasing number and date that usually follows the ADR-nnnn pattern to help sort them from old to new
    Title: Indicates the content
    Context (Why): Describes the current situation and why you made this decision or thought it necessary—some variations explicitly break out an "alternatives covered" section to ensure all considerations get recorded
    Decision (What/How): Describes the what and how of the feature
    Status: Describes the status; note that ADRs can be superseded later by newer ADRs
    Consequences: Describes the effect of the decision, listing positive and negative aspects
    ```

## Decisions

### Foundational

1. [04/07/2022] we don’t make things easy to do, we make things easy to understand.

    - Why? 
        * Maintainability and extensibility are important to guarantee project evolution.
    - What/How?
        * Avoiding Frameworks.
        * Writing clean code.
        * Avoiding interface pollution. 
        * Avoid unnecessary abstractions.
    - Status
        * Pending for approval
    - Consequences
        * [+] Increase maintainability.
        * [+] Increase extensibility.

### Testing

1. [29/06/2022] We are going to use [testify](https://github.com/stretchr/testify) as the testing Library for Go.

    - Why? 
        * Sometimes `testing` native library doesn't provide out-of-the-box functionalities to make complex comparissons and mocking.
        * Comparing complex structs and slices demands lots of time.
        * Mocking structs and functionalities could be cumbersome.
    - What/How?
        * We are going to try using `testing` native library as possible and `testify` only for complex and time consuming tasks.
        * Testify supports create mock objects.
        * Testify is a mature Go library that supports complex object comparissons. 
        * The project is working at this date on a new version.
        * We are not going to use suite capabilities since debugging them is so complex.
    - Status
        * Pending for approval
    - Consequences
        * [+] Using testify in some escenarios like mocking and comparing could reduce lots of time.
        * [-] Coding assertions where you need to compare slices, maps and structs using native library could be cumbersome.
        * [-] Project will have a dependency with `testify`.

### Logs

1. [03/07/2022] We are going to add plenty of logs to our applications.

    - Why? 
        * Application debugging doesn't just happen at the time of development, it happens in the QA and production environments.
        * Debugging a bug in the production environment without proper feedback is a nightmare.
    - What/How?
        * We are going to handle DEBUG, INFO, WARNING and ERROR levels.
        * Each log should have json format.
        * Each log should show the following fields: application, package, receiver (if exists) and function/method.
        * Each function should log when it is called in INFO.
        * Each function should print the given parameters when an ERROR happens and print what it was trying to do.
        * If the function creates and executes an sql command, it must log the SQL with parameters if an error occurs.
        * If the function calls an external endpoint or platform and it gets an error, all the information related to the call must be printed.
        * Functions can print at DEBUG level any information developers need to debug errors in lower environments.
        * All apps need to log when they start and shut down.
        * All apps must print the listening ports if any exists.
        * All apps must print the reason why the app can't start. Missing env vars, configurations and so on.
    - Status
        * Pending for approval
    - Consequences
        * [+] Applications easy to debug in superior environments.
        * [+] Developers can check application behaviour using DEBUG level.
        * [-] Without proper logging implementation application performance may degraded.

### Package Logs

1. [03/07/2022] We are going to use [zerolog](https://github.com/rs/zerolog#) as logger to the application

    - Why? 
        * To do debugging in dev/test/prod we need a logger solution that easily provide details of the logs events with a configurable format
        * We need a nice log with a nice performance.
        * The logs should have a level configuration and support panic and fatal problems to improve the error management
    - What/How?
        * We did the next analysis:
            
            ZAP 
            [+] Nice documentation developed by Uber
            [+] Greater performance
            [+] Support structured JSON  
            [+] Contains log level information, timestamp, file name, line number and log messages
            [+] Could be customized to support more human friendly read    

            LOGRUS 
            [-] it has a bad performance hence this quality requirement reject this package.

            APEX/LOG
            [-] it has a bad performance hence this quality requirement reject this package.

            LOG15
            [-] it has a bad performance hence this quality requirement reject this package.

            ZEROLOG
            [+] Inspired in ZAP but with better performance (benchmarks confirm that)
            [+] Very easy understanding and simplicity of the API
            [+] Support seven logs levels PANIC, FATAL, ERROR, WARN, INFO, DEBUG, TRACE
            [+] Support contextual logging
            [+] Support structured JSON

    - Status
        * Pending for approval
    - Consequences
        * [+] Applications easy to debug in superior environments.
        * [+] Developers can check application behaviour using DEBUG level.
        * [+] Easy integration with monitoring tools.

### DBML

1. [06/07/2022] We are going to do a ER diagrams writing code

    - Why? 
        * We need a good documentation of the Database to improve the onboarding of new members to the team.
        * We need to do the diagrams writing code to have a portable solution.
        * We need a standard codification to do the db diagrams and besides allow the SQL export to differents databases. 
    - What/How?
        * DBML (Database Markup Language) is an open-source DSL language designed to define and document database schemas and structures. It is designed to be simple, consistent and highly-readable.
        * The sql export should support auto-incremental sequences
        * The sql export should support index creation
        * The sql export should support default values in table creation.
        * The sql export should support enumerated values.
    - Status
        * Approved
    - Consequences
        * [+] Easy members onboarding
        * [+] Easy documentation review
        * [+] Easy exportable sql to another databases.
        * [-] Changes in the ER should be executed using the dbml.

### SQL

1. [06/07/2022] We are going to use the idiomatic way to use a SQL-like with database/sql package and use also SQLX, this is the reason:

    - Why? 
        * We need to integrate with the db using an idiomatic way to use SQL.
        * We need a lightweight interface to a row-oriented database
    - What/How?
        * We did a validation of this package/libraries: 

            GORM
            [+] CRUD functions already implemented.
            [-] Must learn to write queries using gorm's function
            [-] Run slowly on high load

            SQLC:
            [+] Very fast and easy to use
            [+] Authomatic code generation
            [+] Catch sql query errors before generating code
            [-] Only supports for now Postgresql. MySQL is experimented

            SQLX:
            [+] Quite fast & easy to use
            [+] Fields mapping via query text & struct tags
            [-] Failure won't occur until runtime
            
            DATABASE / SQL:
            [+] Very fast & straightforward
            [+] Manual mapping sql fields to variable
            [+] Idiomatic way to write SQL
            [-] Easy to make mistakes, not caught until runtime.

            Hence  according with the previous evaluation we need to discard:
            SQLC should be discard because only supports Postgresql and the project is not mature.
            GORM should be discard because has a several performance issues in high traffic, increase the time between 3 to 5 times.

            By the way the correct decision should be between the standard library DATABASE/SQL or SQLX, both has NFRs/quality attributes like nice performance, the recommendation is to use the idiomatic way DATABASE/SQL and also SQLX.

    - Status
        * Approved
    - Consequences
        * [+] Easy database integration
        * [+] Idiomatic sql-like

### Monorepo 

1. [02/09/2022] We are going to use monorepo instead polyrepo due the following reasons: 

    - Benefits of monorepos
      
        * The monorepo approach has several advantages:

            [+] Easy visibility: If you are working on a microservice that calls other microservices, you can look at the code, understand how it works, and determine if bugs are happening in your own code or in another team’s microservice
            [+] Code sharing: Teams duplicating code for various microservices causes additional engineering overhead. If common models, shared libraries, and helper code are all stored in a single repository, teams can share them among many microservices
            [+] Improved collaboration: A monorepo removes barriers and silos between teams, making it easier to design and maintain sets of microservices that work well together
            [+] Standardization: With monorepos, it is easier to standardize code and tooling across the teams. You can impose branch policies to keep your main branch clean, limit access to specific branches, enforce naming guidelines, include code reviewers, and enforce best practices. Branch policies keep in-progress work isolated from completed work
            [+] Discoverability. A monorepo offers a single view of the whole code. You can review status for the whole repository, screen all branches, and keep track of modifications much more easily in monorepos than in polyrepos
            [+] Release management. A monorepo retains all the information about how to deploy the whole system. An automated build and deploy pipeline doesn’t hide deployment knowledge within each team the way it does in a polyrepo
            [+] Easier refactoring. Direct access to all microservices makes it easier to refactor the code in a monorepo. Also, you can change the code structure. Moving the source code between folders and subfolders is much easier than moving the source code between multiple repositories

    - Challenges of monorepos

        * Despite these benefits, monorepos create several challenges. Changing a common code can impact many application components, and the source conflicts can be difficult to merge. Your deployment process can be more challenging, and you need to scale your source control management system

        * Depending on your situation, the benefits of monorepos may outweigh their challenges

### Security token based authentication

1. [06/07/2022] We are going to use PASETO for token based authentication

    - Why? 
        * We need to secure the communication of the APIs
        * We need to evaluate the security issues regarding to the differents specifications to select the appropiate tool
    - What/How?
        * We did a validation of this reference: 

            JWT
            [+] Good Documentation
            [+] Easy to understand
            [+] Easy to implement
            [-] Discovered several security issues
            [-] the token in the header reveal the algorithm used to build the token 

            PASETO:
            [+] The industry is moving on PASETO which promises to bring better security app. 
            [+] PASETO, or Platform Agnostic Security Token is one of the most successful design that are being widely accepepted as the best secured alternative to jwt.
            [+] Stronger algorithms
            [+] No more "alg" header or "none" algorithm
            [+] Easy to implement 

            Hence  according with the previous evaluation we need to use PASETO.

    - Status
        * Approved
    - Consequences
        * [+] Better security of our app
        * [+] Non-trivial forgery + Stronger algorithms



## Resources

* Why you should be using architecture decision records to document your project
    - https://www.redhat.com/architect/architecture-decision-records

* DOCUMENTING ARCHITECTURE DECISIONS
    - https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

* Monorepo
    - https://circleci.com/blog/monorepo-dev-practices/


