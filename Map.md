```
# updating map conv value and rebind the new value to conv.
iex(1)> conv = Map.put(conv, :resp_body, "Bears")
{method: "GET", path: "/wildthings", resp_body: "Bears"}

# Shorthand syntax to update existing key value
iex(2)> conv = %{ conv | resp_body: "Bears, Lions, Tigers"}



```