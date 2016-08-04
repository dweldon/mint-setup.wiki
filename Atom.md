## packages
```sh
apm install Stylus \
atom-csscomb \
atom-prettify \
autoclose-html \
javascript-snippets \
language-babel \
language-jade \
linter \
linter-coffeelint \
linter-eslint \
minimap \
react-snippets \
script-runner \
theme-switch

npm install -g eslint \
babel-eslint \
eslint-config-airbnb \
eslint-plugin-react \
eslint-plugin-import \
eslint-plugin-jsx-a11y \
eslint-plugin-flowtype
```

### .eslintrc.json
```json
{
  "extends": "airbnb",
  "rules": {
    "max-len": ["error", 80, 2]
  }
}
```

## config.cson
```coffee
"*":
  "atom-csscomb":
    executeOnSave: true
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
    eslintRulesDir: "/home/dave/Work"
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