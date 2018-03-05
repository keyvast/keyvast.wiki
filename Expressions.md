# EXPRESSIONS

## 1. Mathematical operators

The usual mathematical operators (plus, minus, multiply and
divide) are available for numeric values.

When plus is applied to string values, the strings are
concatenated.


## 2. Comparison operators

The comparison operators are:

            =  <>  <  >  <= >=


## 3. Logical operators

The logical operators available are:

            AND  OR  XOR  NOT


## 4. If expression

If can be used in a value expression, e.g.

            SET @a = IF @x = @y THEN 1 ELSE 0


## 5. In expression

In returns true if a value exists in a collection, e.g.

            SET @a = "a" IN SETOF(["a","b"])


