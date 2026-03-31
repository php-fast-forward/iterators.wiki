
Class FileExtensionFilterIterator.

A filter iterator that only accepts files matching specified extensions.

This iterator is designed to traverse a directory and filter files
by their extension. It supports both `FilesystemIterator` and `RecursiveIterator`.

## Usage Example:

***

* Full name: `\FastForward\Iterator\FileExtensionFilterIterator`
* Parent class: [`\FastForward\Iterator\CountableFilterIterator`](./CountableFilterIterator)

## Methods

### __construct

Initializes the FileExtensionFilterIterator.

```php
public __construct(\FilesystemIterator|\RecursiveDirectoryIterator $iterator, string $extensions): mixed
```

**Parameters:**

| Parameter     | Type                                                 | Description                    |
|---------------|------------------------------------------------------|--------------------------------|
| `$iterator`   | **\FilesystemIterator\|\RecursiveDirectoryIterator** | the directory iterator to wrap |
| `$extensions` | **string**                                           | The allowed file extensions.   |

***

### accept

Determines whether the current file should be accepted.

```php
public accept(): bool
```

- Directories are accepted only if the underlying iterator is recursive.
- Files are accepted only if their extension matches the allowed list.

**Return Value:**

true if the file is accepted, false otherwise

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
