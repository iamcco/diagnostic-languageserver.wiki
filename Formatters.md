### [mix credo](https://github.com/rrrene/credo)

``` jsonc
"mix_format": {
  "command": "mix",
  "args": ["format", "-"],
}
```

### [dart](https://github.com/dart-lang/sdk)

``` jsonc
"dartfmt": { 
    "command": "dartfmt", 
    "args": [ "--fix" ]
 }
```

### [standard](https://github.com/standard/standard)

``` jsonc
"standard": {
  "command": "./node_modules/.bin/standard",
  "args": ["--stdin", "--fix"],
  "rootPatterns": [".git"],
  "isStderr": false,
  "isStdout": true
}
```

### [stylelint](https://github.com/stylelint/stylelint)

``` jsonc
"stylelint": {
  "command": "./node_modules/.bin/stylelint",
  "args": ["--fix"],
  "rootPatterns": [".git"],
  "isStderr": false,
  "isStdout": true
}
```

### [brittany](https://github.com/lspitzner/brittany)

``` jsonc
"brittany": {
  "command": "brittany",
  "args": ["--write-mode=inplace"]
}
```

### [lua-format](https://github.com/Koihik/vscode-lua-format/tree/master/bin)

Binary download is recommended to install [lua-format](https://github.com/Koihik/vscode-lua-format/tree/master/bin).

```
"lua-format": {
  "command": "lua-format",
  "args": ["-i"]
}
```

### [terraform](https://www.terraform.io/)

```
"terraform": {
  "command": "terraform",
  "args": ["fmt", "-"]
}
```

### [shfmt](https://github.com/mvdan/sh#shfmt)

If any [EditorConfig](https://editorconfig.org/) files are found, they will be used to apply formatting options.

```
"shfmt": {
  "command": "shfmt"
}
```

### [purty](https://gitlab.com/joneshf/purty)

``` jsonc
"purty": {
  "command": "purty",
  "args": ["-"]
}
```

### [blade-formatter](https://github.com/shufo/blade-formatter)

```
"blade-formatter": {
  "command": "blade-formatter",
  "args": ["--stdin"]
}
```

### [fish_indent](https://fishshell.com/docs/current/cmds/fish_indent.html)

```
"fish_indent": {
  "command": "fish_indent"
}
```

### [prettier](https://github.com/prettier/prettier)

```jsonc
"prettier": {
  "command": "prettier", // installed globally, or "./node_modules/.bin/prettier" for local install
  "args": ["--stdin-filepath", "%filepath"],
  "rootPatterns": [
    ".prettierrc",
    ".prettierrc.json",
    ".prettierrc.toml",
    ".prettierrc.json",
    ".prettierrc.yml",
    ".prettierrc.yaml",
    ".prettierrc.json5",
    ".prettierrc.js",
    ".prettierrc.cjs",
    "prettier.config.js",
    "prettier.config.cjs"
  ]
}
```

### [prettier-standard](https://github.com/sheerun/prettier-standard)

```jsonc
"prettier_standard": {
  "command": "prettier-standard", // installed globally, or "./node_modules/.bin/prettier-standard" for local install
  "args": ["--stdin"]
}
```

### [prettier-eslint](https://github.com/prettier/prettier-eslint-cli)

```jsonc
"prettier_eslint": {
  "command": "prettier-eslint", // installed globally, or "./node_modules/.bin/prettier-eslint" for local install
  "args": ["--stdin"],
  "rootPatterns": [".git"]
}
```

### [xo](https://github.com/xojs/xo)

```jsonc
"xo": {
  "command": "xo", // installed globally, or "./node_modules/.bin/xo" for project local install
  "args": ["--fix", "--stdin", "--stdin-filename", "%filepath"],
  "rootPatterns": ["package.json"]
}
```

### [black](https://github.com/psf/black)

```jsonc
"black": {
  "command": "black",
  "args": ["--quiet", "-"]
}
```

### [autopep8](https://github.com/hhatto/autopep8)

```jsonc
"autopep8": {
  "command": "autopep8",
  "args": ["-"]
}
```

### [yapf](https://github.com/google/yapf)

```jsonc
"yapf": {
  "command": "yapf",
  "args": ["--quiet"]
}
```

### [isort](https://github.com/PyCQA/isort)

```jsonc
"isort": {
  "command": "isort",
  "args": ["--quiet", "-"]
}
```

### [ruff](https://docs.astral.sh/ruff/formatter/)

Ruff's standard formatter can be used as a drop-in replacement to black.

```jsonc
"ruff_fmt": {
  "command": "ruff",
  "args": [ "format", "--quiet", "-" ],
  "rootPatterns": [ "pyproject.toml", "ruff.toml" ]
}
```

To fix import sorts, invoke ruff's linter with the `--fix` option and the import rule selected.

```jsonc
"ruff_isort": {
  "command": "ruff",
  "args": [ "check", "--select", "I", "--fix", "--quiet", "-" ],
  "rootPatterns": [ "pyproject.toml", "ruff.toml" ]
}
```