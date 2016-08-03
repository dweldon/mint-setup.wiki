## packages
```sh
apm install Stylus
apm install atom-prettify
apm install autoclose-html
apm install javascript-snippets
apm install language-babel
apm install language-jade
apm install linter
apm install linter-coffeelint
apm install linter-eslint
apm install minimap
apm install react-snippets
apm install script-runner
apm install theme-switch

npm install -g eslint babel-eslint eslint-plugin-react eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-flowtype
```

## config.cson
```coffee
"*":
  "autoclose-html": {}
  "bracket-matcher":
    autocompleteSmartQuotes: false
  core:
    autoHideMenuBar: true
  editor:
    invisibles: {}
    scrollPastEnd: true
    showIndentGuide: true
  "language-babel": {}
  linter:
    errorPanelHeight: 194
    showErrorInline: false
  "linter-eslint":
    fixOnSave: true
    useGlobalEslint: true
  "theme-switch":
    profiles: [
      "one-light-ui solarized-light-syntax"
      "one-dark-ui one-dark-syntax"
    ]
  "tree-view":
    hideVcsIgnoredFiles: true
  welcome:
    showOnStartup: false
  whitespace:
    ignoreWhitespaceOnCurrentLine: false
    keepMarkdownLineBreakWhitespace: false
".jade.source":
  whitespace:
    removeTrailingWhitespace: true
".source.styl":
  whitespace:
    removeTrailingWhitespace: true
```