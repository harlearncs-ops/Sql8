
## 1. Introduction

In DBMS, a Function and a Procedure are database objects used to store SQL statements.  
They help in reusing code and improving performance.

A Function must return a value.  
A Procedure may or may not return a value.

---

## 2. Function

A Function is used to perform a task and return a single value.

### Syntax

```sql
CREATE FUNCTION function_name (parameters)
RETURNS datatype
AS
BEGIN
    SQL statements
    RETURN value;
END;
```

### Example

```sql
CREATE FUNCTION GetSquare (@num INT)
RETURNS INT
AS
BEGIN
    RETURN @num * @num;
END;
```

### Call Function

```sql
SELECT dbo.GetSquare(5);
```

---

## 3. Procedure

A Procedure is used to perform a set of SQL operations.

### Syntax

```sql
CREATE PROCEDURE procedure_name
AS
BEGIN
    SQL statements
END;
```

### Example

```sql
CREATE PROCEDURE ShowStudents
AS
BEGIN
    SELECT * FROM Students;
END;
```

### Execute Procedure

```sql
EXEC ShowStudents;
```

---

## 4. Difference Between Function and Procedure

- Function must return a value.
- Procedure does not need to return a value.
- Function can be used inside SELECT statement.
- Procedure cannot be used inside SELECT statement.
- Function is mainly for calculations.
- Procedure is mainly for performing actions.

---

## 5. Conclusion

Functions and Procedures help in organizing SQL code.  
They improve reusability, security, and performance in database systems.
