
This is an automatically generated documentation for **A robust and optimized library for advanced PHP Iterators.**.

## Namespaces

### \FastForward\Iterator

#### Classes

| Class                                                                                                   | Description                                                                                                                      |
|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| [`ChainIterableIterator`](./classes/FastForward/Iterator/ChainIterableIterator)                         | An iterator that chains multiple iterable sources together into a single unified iterator.                                       |
| [`ChunkedIteratorAggregate`](./classes/FastForward/Iterator/ChunkedIteratorAggregate)                   | Splits an iterable into fixed-size chunks.                                                                                       |
| [`ClosureFactoryIteratorAggregate`](./classes/FastForward/Iterator/ClosureFactoryIteratorAggregate)     | Provides an iterator implementation based on a closure factory.                                                                  |
| [`ClosureIteratorIterator`](./classes/FastForward/Iterator/ClosureIteratorIterator)                     | An extended IteratorIterator that applies a closure transformation
to each element during iteration.                             |
| [`ConsecutiveGroupIterator`](./classes/FastForward/Iterator/ConsecutiveGroupIterator)                   | Groups elements dynamically based on a user-defined condition.                                                                   |
| [`CountableFilterIterator`](./classes/FastForward/Iterator/CountableFilterIterator)                     | Provides a filter iterator implementation that is also countable.                                                                |
| [`CountableIterator`](./classes/FastForward/Iterator/CountableIterator)                                 | Provides a base iterator implementation that is also countable.                                                                  |
| [`CountableIteratorAggregate`](./classes/FastForward/Iterator/CountableIteratorAggregate)               | Provides a base implementation for iterator aggregate objects that are also countable.                                           |
| [`CountableIteratorIterator`](./classes/FastForward/Iterator/CountableIteratorIterator)                 | Provides an iterator wrapper that is also countable.                                                                             |
| [`FileExtensionFilterIterator`](./classes/FastForward/Iterator/FileExtensionFilterIterator)             | A filter iterator that only accepts files matching specified extensions.                                                         |
| [`GeneratorCachingIteratorAggregate`](./classes/FastForward/Iterator/GeneratorCachingIteratorAggregate) | A caching iterator aggregate designed to wrap a generator and cache its results.                                                 |
| [`GeneratorRewindableIterator`](./classes/FastForward/Iterator/GeneratorRewindableIterator)             | An iterator that allows rewinding over a generator by caching its values.                                                        |
| [`GroupByIteratorIterator`](./classes/FastForward/Iterator/GroupByIteratorIterator)                     | Groups elements from an iterator based on a callback function.                                                                   |
| [`InterleaveIteratorIterator`](./classes/FastForward/Iterator/InterleaveIteratorIterator)               | Interleaves elements from multiple iterators in a round-robin fashion.                                                           |
| [`IterableIterator`](./classes/FastForward/Iterator/IterableIterator)                                   | A normalized iterator wrapper that ensures any iterable (array or Traversable)
is treated as a standard \Iterator.               |
| [`LookaheadIterator`](./classes/FastForward/Iterator/LookaheadIterator)                                 | An iterator that allows peeking at the next value(s) and stepping back to the previous value(s)
without advancing the iteration. |
| [`RangeIterator`](./classes/FastForward/Iterator/RangeIterator)                                         |                                                                                                                                  |
| [`RepeatableIteratorIterator`](./classes/FastForward/Iterator/RepeatableIteratorIterator)               | An iterator that enables repeated iteration over a finite subset of an infinite iterator.                                        |
| [`SlidingWindowIteratorIterator`](./classes/FastForward/Iterator/SlidingWindowIteratorIterator)         | Provides a sliding window over an iterator with sequential keys.                                                                 |
| [`TrimIteratorIterator`](./classes/FastForward/Iterator/TrimIteratorIterator)                           | An iterator that trims each value within a `iterable`.                                                                           |
| [`UniqueIteratorIterator`](./classes/FastForward/Iterator/UniqueIteratorIterator)                       | Filters duplicate values from an iterator, ensuring uniqueness.                                                                  |
| [`ZipIteratorIterator`](./classes/FastForward/Iterator/ZipIteratorIterator)                             | Combines multiple iterators into a single iterator, returning arrays of grouped values.                                          |

#### Traits

| Trait                                                                                             | Description                                                       |
|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| [`CountableIteratorIteratorTrait`](./classes/FastForward/Iterator/CountableIteratorIteratorTrait) | Provides counting behavior for iterators and iterator aggregates. |

#### Functions

| Function                                       | Description                                          |
|------------------------------------------------|------------------------------------------------------|
| [`debugIterable()`](./functions/debugIterable) | Prints a debug representation of an iterable object. |
