```
defmodule Servy.Conv do

  #Struct name is the same as the module name. One struct per module. 
  defstruct [method: "", path:"", resp_body: "", status: nil]

  def full_status(conv) do
    "#{conv.status} #{status_reason(conv.status)}"
  end

  defp status_reason(code) do
  end
end
```
```
iex(1)> conv = %Servy.Conv{}
%Servy.Conv{method: "", path:"", resp_body: "", status: nil}
iex(2)>conv = %Servy.Conv{method: "GET", path:"/bears", resp_body: "", status: nil}
%Servy.Conv{method: "GET", path:"/bears", resp_body: "", status: nil}
iex(3)>conv.method
"GET"
iex(4)>conv[:path]
UndefinedFunctionError
iex(5)>conv = %Servy.Conv{ status: 200}
%Servy.Conv{method: "GET", path:"/bears", resp_body: "", status: 200}

pattern matching
iex(6)>%Servy.Conv{method: "GET"} = conv
%Servy.Conv{method: "GET", path:"/bears", resp_body: "", status: 200}
iex(7)>%Servy.Conv{method: method} = conv
%Servy.Conv{method: "GET", path:"/bears", resp_body: "", status: 200}
iex(8)>method
"GET"
```
