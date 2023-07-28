```mermaid

classDiagram

Transaction "1" -- "1..*" Category
Account "1" -- "1..*" Transaction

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

```