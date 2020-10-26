
updating map conv value and rebind the new value to conv.
```
iex(1)> conv = Map.put(conv, :resp_body, "Bears")
{method: "GET", path: "/wildthings", resp_body: "Bears"}
```

Shorthand syntax to update existing key value
```
iex(2)> conv = %{ conv | resp_body: "Bears, Lions, Tigers"}
```

Iterating Map
```
iex> person = %{name: "Izzy", age: "30ish", gender: "Female"}
 %{age: "30ish", gender: "Female", name: "Izzy"}
iex> Enum.each(person, fn ({key, value}) -> IO.puts value end)
```
`iex> Enum.each(cities, &IO.puts/1)`
