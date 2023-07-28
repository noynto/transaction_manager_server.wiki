```mermaid

classDiagram

Transaction "1" -- "1..*" Category

class Transaction{
+Integer identifier
+String label
+String description
+LocalDate actionDate
+LocalDate effectiveDate
+BigDecimal amount
+Category category
}

class Category{
+Integer identifier
+String key
+String value
}

```