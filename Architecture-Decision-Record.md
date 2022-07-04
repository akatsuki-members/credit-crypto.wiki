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



## Resources

* Why you should be using architecture decision records to document your project
    - https://www.redhat.com/architect/architecture-decision-records

* DOCUMENTING ARCHITECTURE DECISIONS
    - https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions