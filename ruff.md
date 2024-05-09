```lua
ruff = {
  command = 'ruff',
  debounce = 500,
  args = { 'check', '--output-format', 'json', '%filepath' },
  rootPatterns = { 'pyproject.toml', 'ruff.toml' },
  sourceName = 'ruff',
  parseJson = {
    line = 'location.row',
    column = 'location.column',
    endLine = 'end_location.row',
    endColumn = 'end_location.column',
    message = '${message} [${code}]',
    security = 'fix.applicability'
  },
  securities = {
    safe = 'warning',
    unsafe = 'error'
  }
}
```