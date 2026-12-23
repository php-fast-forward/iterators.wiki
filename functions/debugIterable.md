
Prints a debug representation of an iterable object.

This function iterates over a `Traversable` object and prints each key-value pair,
along with an optional section title. If no section title is provided, the function
uses the class name of an object or `array` for arrays. Length is reported
as `unknown` when the iterable is not countable, preserving one-shot sources.

## Example Usage:

***

* Full name: `debugIterable`
* Defined in: `functions.php`

## Parameters

| Parameter   | Type             | Description                              |
|-------------|------------------|------------------------------------------|
| `$iterable` | **iterable**     | the iterable object to debug             |
| `$section`  | **string\|null** | an optional title for the output section |

## Return Value

**void**
