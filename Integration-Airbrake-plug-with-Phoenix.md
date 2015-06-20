1) Follow https://github.com/romul/airbrake_plug#installationusage

2) Create file `lib/you_project_name/airbrake.ex` with the following content:

```elixir
defmodule YourProjectName.Airbrake do
  def start_link do
    Airbrake.start
    {:ok, self}
  end
end
```

3) Change `lib/you_project_name.ex` file like:

```elixir
    children = [
      # Start the endpoint when the application starts
      supervisor(YourProjectName.Endpoint, []),
      # Start the Ecto repository
      worker(YourProjectName.Repo, []),
      worker(YourProjectName.Airbrake, []),
      # Here you could define other workers and supervisors as children
      # worker(YourProjectName.Worker, [arg1, arg2, arg3]),
    ]
```