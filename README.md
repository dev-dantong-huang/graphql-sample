# graphql-sample

A small sample project demonstrating how to build a GraphQL API in .NET using [HotChocolate](https://chillicream.com/docs/hotchocolate).

## Overview

The sample exposes a GraphQL server for querying bank-style accounts. It models two kinds of accounts:

- **Common accounts** — everyday accounts with a balance and available balance.
- **Credit cards** — accounts with a credit limit, interest rate, and linked control account.

Both account types implement a shared `IAccount` interface, so they can be queried either individually or together through a unified `accounts` query.

## Project structure

```
src/
└── Demo/
    ├── Program.cs          # App startup and GraphQL server configuration
    ├── Queries/             # GraphQL query resolvers
    ├── Models/              # Account domain models (IAccount, CommonAccount, CreditCard)
    ├── Filters/             # Custom filter types used with HotChocolate filtering
    └── Services/            # Account data access services
```

## Tech stack

- [.NET 7](https://dotnet.microsoft.com/)
- [HotChocolate.AspNetCore](https://www.nuget.org/packages/HotChocolate.AspNetCore) / [HotChocolate.Data](https://www.nuget.org/packages/HotChocolate.Data) for the GraphQL server and filtering support

## Getting started

### Prerequisites

- [.NET 7 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)

### Run the API

```bash
cd src/Demo
dotnet run
```

By default, the GraphQL endpoint is available at:

```
http://localhost:5000/graphql
```

Open this URL in a browser to use the built-in GraphQL IDE (Banana Cake Pop) to explore the schema and run queries.

## Example queries

Get all accounts, optionally filtered by access number:

```graphql
query {
  accounts(accessNumber: "123") {
    accessNumber
  }
}
```

Get common accounts filtered by name:

```graphql
query {
  commonAccounts(name: "Checking") {
    accountNumber
    name
    balance
    availableBalance
  }
}
```

Get credit cards filtered by card number:

```graphql
query {
  creditCards(cardNumber: "4111") {
    cardNumber
    controlAccountNumber
    creditLimit
    interestRate
  }
}
```

## License

This project is provided as-is for learning and demonstration purposes.
