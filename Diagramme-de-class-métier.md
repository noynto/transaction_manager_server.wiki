```mermaid

classDiagram

Transaction "1..*" -- "1" Category
Account "1" -- "1..*" Transaction
Account "1..*" -- "1" Currency
Transaction "1..*" -- "1" User
Account "1..*" -- "1" Account

class Transaction{
-Integer identifier
-String label
-String description
-LocalDate actionDate
-LocalDate effectiveDate
-BigDecimal amount
}

class Category{
-Integer identifier
-String key
-String value
}

class Account{
-Integer identifier
-String label
-String number
-BigDecimal balance
}

class Currency{
-Integer identifier
-String code
-String value
}

class User{
-Integer identifier
-String fullName
-String eMailAddress
-String providerIdentifier
}

```