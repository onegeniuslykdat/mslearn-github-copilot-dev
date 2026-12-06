# Library App

## Description

Library App is a .NET console application for managing library patrons and book loans. It supports searching for patrons, viewing patron loan details, renewing memberships, extending loans, and recording returned books. The solution separates application business rules, console presentation, and JSON-based infrastructure data access.

## Project Structure

- `AccelerateDevGHCopilot.sln`
- `src/`
  - `Library.ApplicationCore/`
    - `Entities/`
      - `Author.cs`
      - `Book.cs`
      - `BookItem.cs`
      - `Loan.cs`
      - `Patron.cs`
    - `Enums/`
      - `EnumHelper.cs`
      - `LoanExtensionStatus.cs`
      - `LoanReturnStatus.cs`
      - `MembershipRenewalStatus.cs`
    - `Interfaces/`
      - `ILoanRepository.cs`
      - `ILoanService.cs`
      - `IPatronRepository.cs`
      - `IPatronService.cs`
    - `Services/`
      - `LoanService.cs`
      - `PatronService.cs`
    - `Library.ApplicationCore.csproj`
  - `Library.Console/`
    - `Json/`
      - `Authors.json`
      - `BookItems.json`
      - `Books.json`
      - `Loans.json`
      - `Patrons.json`
    - `appSettings.json`
    - `CommonActions.cs`
    - `ConsoleApp.cs`
    - `ConsoleState.cs`
    - `Library.Console.csproj`
    - `Program.cs`
  - `Library.Infrastructure/`
    - `Data/`
      - `JsonData.cs`
      - `JsonLoanRepository.cs`
      - `JsonPatronRepository.cs`
    - `Library.Infrastructure.csproj`
- `tests/`
  - `UnitTests/`
    - `ApplicationCore/`
    - `LoanFactory.cs`
    - `PatronFactory.cs`
    - `UnitTests.csproj`

## Key Classes and Interfaces

- `Author`, `Book`, `BookItem`, `Loan`, and `Patron`
  - Define the library's core domain entities and their relationships.
- `ILoanRepository` and `IPatronRepository`
  - Define data operations for retrieving and updating loans and patrons.
- `ILoanService` and `IPatronService`
  - Define the business operations available for loan and patron management.
- `LoanService`
  - Returns and extends loans and applies loan eligibility rules.
- `PatronService`
  - Renews patron memberships and enforces membership renewal rules.
- `JsonLoanRepository` and `JsonPatronRepository`
  - Implement repository interfaces using the application's JSON data.
- `JsonData`
  - Loads, connects, and saves the library JSON records.
- `ConsoleApp`
  - Provides the interactive console workflow for searching patrons and managing selected loans.

## Usage

1. From the repository root, restore and build the solution:

   ```bash
   dotnet build AccelerateDevGHCopilot.sln
   ```

2. Run the console application:

   ```bash
   dotnet run --project src/Library.Console/Library.Console.csproj
   ```

3. Follow the prompts to search for patrons, select a patron, renew a membership, or extend or return a loan.

4. Run the unit tests:

   ```bash
   dotnet test tests/UnitTests/UnitTests.csproj
   ```

## License

This project is licensed under the MIT License. See the [LICENSE](../../../LICENSE) file for details.
