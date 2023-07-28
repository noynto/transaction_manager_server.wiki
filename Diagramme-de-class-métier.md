```mermaid

classDiagram

Transaction "0..n" -- "0..1" Category
Account "0..1" -- "0..n" Transaction
Account "0..n" -- "0..1" Currency
Transaction "0..n" -- "1" User
Account "0..n" -- "1" User
Link "0..n" -- "1" Provider
Link "1" -- "1" User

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
-String pictureUrl
-Locale locale
}

class Provider {
-Integer identifier
-String issuerUrl
-String key
}

class Link{
-Integer identifier
-String providerIdentifier
}

```