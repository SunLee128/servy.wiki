```
iex> greeting = fn (place) -> "Hello, #{place}!" end
iex> greeting.("World")
"Hello, World!"
```

- Capture Operator
```
iex> captured_greeting = &("Hello #{&1}!")
iex> greeting = fn (name) -> "Hello #{name}!" end
iex> captured_greeting.("World")
"Hello World!"
iex> greeting.("World")
"Hello World!"
```
