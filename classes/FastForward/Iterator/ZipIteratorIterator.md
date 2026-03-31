
Class ZipIteratorIterator.

Combines multiple iterators into a single iterator, returning arrays of grouped values.

This iterator synchronously iterates over multiple traversable sources,
yielding an array where each element corresponds to the current value of each source.
The iteration stops when the **shortest** iterator is exhausted.

## Usage Example:

***

* Full name: `\FastForward\Iterator\ZipIteratorIterator`
* Parent class: [`\FastForward\Iterator\CountableIterator`](./CountableIterator)

## Methods

### __construct

Initializes the ZipIteratorIterator.

```php
public __construct(iterable $iterators): mixed
```

**Parameters:**

| Parameter    | Type         | Description                   |
|--------------|--------------|-------------------------------|
| `$iterators` | **iterable** | The iterators to be combined. |

**Throws:**

if fewer than two iterators are provided
- [`InvalidArgumentException`](../../InvalidArgumentException)

***

### current

Retrieves the current set of values from each iterator.

```php
public current(): array<int,mixed>
```

**Return Value:**

the array of current values from each iterator

***

### key

Retrieves the current key (index) of the iteration.

```php
public key(): int
```

**Return Value:**

the current index

***

### next

Moves to the next set of values in each iterator.

```php
public next(): void
```

***

### valid

Checks if all iterators still have valid elements.

```php
public valid(): bool
```

The iteration stops when the shortest iterator is exhausted.

**Return Value:**

true if valid elements exist, false otherwise

***

### rewind

Resets the iterator to the beginning.

```php
public rewind(): void
```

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
