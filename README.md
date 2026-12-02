# Java payment polymorphism

Java coursework simulating payment messages through method overloading, overriding, and a polymorphic array.

## Coursework identity

Original repository: `sanalif/105223004_LP9`. This README retains the original assignment identifier. Repository name: `java-payment-polymorphism`.

## Features

- PaymentMethod base class with two processPayment overloads
- CreditCard, EWallet, and BankTransfer overrides
- Loops dispatching amount-only and amount-plus-currency calls

## Source map

- `src/BankTransfer.java`
- `src/CreditCard.java`
- `src/EWallet.java`
- `src/Main.java`
- `src/PaymentMethod.java`

## Requirements

- JDK with javac and java; exact supported version is not specified
- Java standard library only; no external library imports found

VS Code Java support is optional. The checked-in settings use `src` and `bin` and reference `lib/**/*.jar`; no JAR files are included in the collected inventory.

## Installation and run status

No installation or run procedure has been verified for this snapshot. Executable setup commands are intentionally withheld from this draft. Review the requirements and known limitations first; an isolated build or preview is needed before publishing a tested procedure.

## Known limitations and review findings

- Payment methods only print messages; no gateway integration or funds transfer is implemented.
- Amounts and currency strings are not validated (src/PaymentMethod.java:2-7 and corresponding overrides).
- Compiled bin artifacts are tracked without an ignore file; README is generic VS Code boilerplate.
- No automated tests or build-tool manifest are present in the collected snapshot.

## Suggested follow-up (not implemented)

- Label this clearly as a simulation, not a payment service.
- If extending beyond the lesson, validate amount/currency and use an appropriate decimal representation.
- After approval, ignore generated class files and remove tracked build artifacts.
- Add project-specific setup notes and focused tests while retaining the original assignment identifier.

## Review scope and evidence

Static review of the downloaded default-branch snapshot only; no commit-history scan, dependency installation, compilation, or runtime execution was performed. No source files or remote repositories were modified.

- `src/PaymentMethod.java:1-9`
- `src/CreditCard.java:1-11`
- `src/EWallet.java:1-11`
- `src/BankTransfer.java:1-11`
- `src/Main.java:4-19`

## Attribution and licensing

This is documentation for the existing coursework in `sanalif/105223004_LP9`; it does not assert new authorship or relicense the code. No license file was present in the collected snapshot. No license changes are proposed or applied; confirm reuse permissions with the owner.

## Preserved original README

The original VS Code starter guidance and its existing documentation link are retained below for attribution and context.


## Getting Started

Welcome to the VS Code Java world. Here is a guideline to help you get started to write Java code in Visual Studio Code.

## Folder Structure

The workspace contains two folders by default, where:

- `src`: the folder to maintain sources
- `lib`: the folder to maintain dependencies

Meanwhile, the compiled output files will be generated in the `bin` folder by default.

> If you want to customize the folder structure, open `.vscode/settings.json` and update the related settings there.

## Dependency Management

The `JAVA PROJECTS` view allows you to manage your dependencies. More details can be found [here](https://github.com/microsoft/vscode-java-dependency#manage-dependencies).
## Repository identity

Current repository: `sanalif/java-payment-polymorphism`. Original repository identifier: `105223004_LP9`. The original coursework context and contribution history are retained.
