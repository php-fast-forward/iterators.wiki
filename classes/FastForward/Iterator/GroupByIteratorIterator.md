
Class GroupByIteratorIterator.

Groups elements from an iterator based on a callback function.

This iterator aggregates elements into associative arrays where the keys are
determined by a user-defined function (`$groupBy`). Each key contains an array
of elements that share the same computed group.

## Usage Example:

***

* Full name: `\FastForward\Iterator\GroupByIteratorIterator`
* Parent class: [`\FastForward\Iterator\CountableIteratorIterator`](./CountableIteratorIterator)

## Methods

### __construct

Initializes the GroupByIteratorIterator.

```php
public __construct(iterable $iterator, \Closure $groupBy): mixed
```

**Parameters:**

| Parameter   | Type         | Description                                               |
|-------------|--------------|-----------------------------------------------------------|
| `$iterator` | **iterable** | the iterator containing values to be grouped              |
| `$groupBy`  | **\Closure** | a function that determines the group key for each element |

***

### rewind

Rewinds the iterator and reprocesses the grouping.

```php
public rewind(): void
```

This ensures that the grouping is correctly recomputed when the iterator is reset.

***

### current

Retrieves the current group of elements.

```php
public current(): array<int,mixed>
```

**Return Value:**

the current group of elements

***

### key

Retrieves the key of the current group.

```php
public key(): mixed
```

**Return Value:**

the computed key representing the current group

***

### next

Advances to the next group in the iterator.

```php
public next(): void
```

***

### valid

Checks if the current position is valid.

```php
public valid(): bool
```

**Return Value:**

true if a valid group exists, false otherwise

***

## Inherited methods

### count

Counts the number of elements in the iterable.

```php
public count(): int
```

If the inner iterator implements Countable, it uses that. Otherwise, it
counts the elements by iterating through them.

**Return Value:**

the number of elements in the iterable

***
