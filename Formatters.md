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

### [brittany](https://hackage.haskell.org/package/brittany)

``` jsonc
"brittany": {
  "command": "brittany",
  "args": ["--write-mode=inplace"]
}
```