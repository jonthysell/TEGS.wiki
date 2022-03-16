TEGS provides an easy-to-use scripting language for Graph authors to define:

1. The changes to state variables when Vertices execute
2. The conditions, parameters, and delay when Edges execute
3. The values to be traced to output at each step of a running Simulation

The language is loosely based on C# to make it relatively easy to convert graphs into independent .NET applications.

# 1. Data Types

There are four data types available to Graph authors:

## 1.1 Booleans

A *Boolean* represents a `true` or `false` value.

## 1.2 Integers

An *Integer* represents a 32-bit integral value.

## 1.3 Doubles

A *Double* represents a 32-bit floating-point number.

## 1.4 Strings

A *String* represents an array of UTF-16 characters.