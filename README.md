# GoGo

A comprehensive, reusable and efficient concurrent-safe generics utility functions and data structures library for Go.

## Features

- Concurrent-safe utility functions
- Generic data structures
- Efficient implementations
- Easy to use API

## Installation

```bash
go get github.com/your-username/gogu
```

## Usage

```go
import "github.com/your-username/gogu"

// Example usage
result := gogu.Map([]int{1, 2, 3}, func(x int) int {
    return x * 2
})
// result: []int{2, 4, 6}
```

## Functions

- `Map`: Applies a function to each element of a slice
- `Filter`: Filters elements based on a predicate
- `Reduce`: Reduces a slice to a single value
- `Contains`: Checks if a slice contains a value
- `Unique`: Returns unique elements from a slice

## License

MIT
