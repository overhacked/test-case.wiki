Test case is small testing framework for rust.

Example:

```rust
#[test_case("value" => "expected_result" ; "comment")]
fn tested_function(s: &str) -> &str {
    todo!()
}
```

[Matrix](Matrix-Syntax) Example:

```rust
#[test_matrix(
    ["maybe", "works"],
    1..=10
    ==> "expected result"
)]
fn tested_function(a: &str, b: u16) {
    todo!()
}
```
