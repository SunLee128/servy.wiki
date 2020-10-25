```
flow control 

def route(conv) do
  route(conv, conv.method, conv.path)
end

def route(conv, "GET", "/wildthings") do
  %{conv | resp_body: "Bears, Lions, Tigers"}
end

def route(conv, "GET", "/bears") do
  %{conv | resp_body: "Teddy, Smokey, Paddington"}
end

def route(conv, "GET", "/bigfoot") do
  %{conv | resp_body: "Teddy, Smokey, Paddington"}
end

#catch all clause needs to be at last - default value. 
def(conv, _method, path) do 
  %{conv | resp_body: "No #{path} here!"}
end

# or pass the map as an argument instead of 3 arguments

def route(%{method: "GET", path: "/wildthings"} = conv) do
  %{ conv | resp_body: "Bears, Lions, Tigers" }
end

def route(%{method: "GET", path: "/bears"} = conv) do
  %{ conv | resp_body: "Teddy, Smokey, Paddington" }
end

def route(%{ path: path} = conv) do
  %{ conv | status: 404, resp_body: "No #{path} here!" }
end