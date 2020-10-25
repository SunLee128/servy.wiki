```
defmodule Recurse do
  def loopy([head|tail]) do
    IO.puts "Head: #{head}, Tail: #{instect(tail)}"
    loopy(tail)
  end

  def loopy([]) do: IO.puts "Done"
end
```
`Recurse.loopy([1,2,3,4,5])`

```
defmodule Lists do
  def len([]), do: 0
  def len([h|t]), do: 1 + len(t)

  def sum([]), do: 0
  def sum([h|t]), do: h + sum(t)
  
  def double([]), do: []
  def double([h|t]), do: [h*2 | double(t)]

  def square([]), do: []
  def square([h|t]), do: [h*h | square(t) ]

  def map([], _func), do: []
  def map([h|t], func) do
    [func.(h) | map(t, func)]
  end
end
```