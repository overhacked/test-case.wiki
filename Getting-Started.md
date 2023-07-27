* Add test-case to your project Cargo.toml:

```toml
test-case = "*"
```

* Import `test_case` to the scope you are using it in:

```rust
use test_case::test_case;
```

> Rust introduced it's own `test_case` to the stdlib. Due to that we must either use fully qualified path `test_case::test_case` or import `test_case` macro to the scope.

* Add test cases to your function

```rust
#[test_case(input => output_matcher ; "optional comment")]
fn testing_function(input: Type) -> ResultType {
    body!()
}
```

Test case syntax can be found [here](Syntax)

## Test Matrix

* Import `test_matrix` to the scope you are using it in:

```rust
use test_case::test_matrix;
```

* Add a test matrix to your function:

```rust
#[test_matrix(
    [-2, 2],
    [-4, 4]
    => output_matcher
)]
fn testing_function(input_1: i8, input_2: i8) {
    body!()
}
```

Test matrix syntax can be found [here](Matrix-Syntax)
