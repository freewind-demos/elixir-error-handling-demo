# Elixir 错误处理

## 启动

```bash
elixir error.exs
```

## 教程

Elixir 错误处理使用 try/catch/rescue。

```elixir
try do
  1 / 0
rescue
  ArithmeticError ->
    IO.puts("除零错误")
after
  IO.puts("清理资源")
end
```
