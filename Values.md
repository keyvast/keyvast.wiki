# VALUES

## 1. SIMPLE VALUES

### 1.1 String

Strings are internally represented as Unicode strings.
In the script, string literals use double quotes, e.g

            "test"

Double quotes can be escaped inside the quotes by using
two quotes, e.g.

            "te""st"

represents the string te"st.


### 1.2 Integer

Integer values are internally represented as a 64 bit
Integer, e.g.

            1234


### 1.3 Float

Floating point values are internally represented as
64 bit floating point value, e.g.

            1234.5


### 1.4 Boolean

Boolean values can be 'true' and 'false' and the binary
operators (and, or, xor, not) can be applied to them.


### 1.5 DateTime

e.g.

            DATETIME("01/01/2010 01:02:03")


### 1.6 Binary

The binary type represents a list of bytes.
It can be constructed using the built-in BINARY and
BYTE functions, e.g.

            BINARY("XYZ") + BYTE(255)


### 1.7 Null

The null value is a special value that indicates no value.

If null is part of a mathematical or logical operation, the
result of the operation is null.


## 2. COMPOSITE VALUES

### 2.1 Dictionary

Dictionary values hold key-value pairs where the key is
a string and the value can be any of the types, e.g.

            {name:john,email:"john@test.com"}
            {recidx:1}

A value can be another dictionary, e.g.

            {name:john,location:{city:"NY"}}


### 2.2 List

Lists are ordered lists of any type, e.g.

            [1,"2",3,true]


### 2.3 Set

Sets are unordered lists of strings, e.g.

            SETOF(["a","b","c"])
