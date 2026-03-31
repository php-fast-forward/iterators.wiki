
Class GeneratorRewindableIterator.

An iterator that allows rewinding over a generator by caching its values.

This class wraps a generator or a closure returning a generator, enabling
multiple iterations over the generated sequence by caching its results.

## Usage Example:

***

* Full name: `\FastForward\Iterator\GeneratorRewindableIterator`
* Parent class: [`\FastForward\Iterator\CountableIterator`](./CountableIterator)

## Methods

### __construct

Initializes the GeneratorRewindableIterator with a generator or a closure returning a generator.

```php
public __construct(\Closure|\Generator $generator): mixed
```

**Parameters:**

| Parameter    | Type                     | Description                                                 |
|--------------|--------------------------|-------------------------------------------------------------|
| `$generator` | **\Closure\|\Generator** | a generator instance or a callable that returns a generator |

***

### rewind

Rewinds the iterator to the beginning.

```php
public rewind(): void
```

This method creates a new `IteratorIterator` instance wrapping the
`GeneratorCachingIteratorAggregate`, ensuring that the generator can be reused.

***

### current

Retrieves the current element from the iterator.

```php
public current(): mixed
```

**Return Value:**

the current element

***

### key

Retrieves the key of the current element.

```php
public key(): mixed
```

**Return Value:**

the key associated with the current element

***

### next

Advances the iterator to the next element.

```php
public next(): void
```

***

### valid

Checks if the current iterator position is valid.

```php
public valid(): bool
```

**Return Value:**

true if the current position is valid, false otherwise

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
