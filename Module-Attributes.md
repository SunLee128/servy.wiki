Module Attributes 

documentation
```
@moduledoc "module description..."
@doc "function description.."
```

constant
```
@pages_path Path.expand("../../pages", __DIR__)

def route(%{method: "GET", path: "/about"} = conv) do
  @pages_path
  |> Path.join("about.html")
  |> File.read
  |> handle_file(conv)
end
```