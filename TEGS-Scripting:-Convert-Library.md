The Convert library provides constants and functions relevant to converting data types into other data types.

# Constants

N/A

# Functions

## ToBoolean

Converts a specified value to an equivalent [Boolean](TEGS-Scripting-Language#11-booleans) value.

### Convert.ToBoolean(Boolean)

```js
Boolean Convert.ToBoolean(Boolean value)
```

**Parameters**

`value` [Boolean](TEGS-Scripting-Language#11-booleans)

The specified value.

**Returns**

[Boolean](TEGS-Scripting-Language#11-booleans)

`value` is returned unchanged.

### Convert.ToBoolean(Integer)

```js
Boolean Convert.ToBoolean(Integer value)
```

**Parameters**

`value` [Integer](TEGS-Scripting-Language#12-integers)

The specified value.

**Returns**

[Boolean](TEGS-Scripting-Language#11-booleans)

`true` if `value` is not zero; otherwise, `false`.

### Convert.ToBoolean(Double)

```js
Boolean Convert.ToBoolean(Double value)
```

**Parameters**

`value` [Double](TEGS-Scripting-Language#13-doubles)

The specified value.

**Returns**

[Boolean](TEGS-Scripting-Language#11-booleans)

`true` if `value` is not zero; otherwise, `false`.

### Convert.ToBoolean(String)

```js
Boolean Convert.ToBoolean(String value)
```

**Parameters**

`value` [String](TEGS-Scripting-Language#14-strings)

The specified value.

**Returns**

[Boolean](TEGS-Scripting-Language#11-booleans)

`true` if `value` equals [Boolean.TrueString](./TEGS-Scripting:-Boolean-Library#TrueString), or `false` if value equals [Boolean.FalseString](./TEGS-Scripting:-Boolean-Library#FalseString).

**Exceptions**

`value` is not equal to [Boolean.TrueString](./TEGS-Scripting:-Boolean-Library#TrueString) or [Boolean.FalseString](./TEGS-Scripting:-Boolean-Library#FalseString).

## ToDouble

TODO

## ToInteger

TODO

## ToString

TODO