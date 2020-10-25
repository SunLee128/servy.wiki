```
iex(1)> [method, path, vesrion] = String.split(first_line, " ")
["GET", "/wildthings", "HTTP/1.1"]

#Pattern matching maps
iex(1)> conv = %{method: "GET", path:"/wildlife"}
%{method: "GET", path:"/wildlife"}
iex(2)> %{path: "/wildlife"} = conv
%{method: "GET", path:"/wildlife"}



#scan for conv.path "/wildlife" and change it to "/wildthings".

def rewrite_path(%{path: "/wildlife} = conv) do
  %{conv | path: "/wildthings"}
end

def rewrite_path(conv), do: conv

```