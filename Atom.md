## packages
```sh
apm install Stylus \
atom-prettify \
autoclose-html \
file-icons \
javascript-snippets \
language-babel \
language-jade \
language-vue \
linter \
linter-coffeelint \
linter-eslint \
minimap \
script-runner \
theme-switch
```

## config.cson
```coffee
"*":
  "autoclose-html": {}
  "bracket-matcher":
    autocompleteSmartQuotes: false
  core:
    autoHideMenuBar: true
    telemetryConsent: "limited"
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
    lintHtmlFiles: true
  "theme-switch":
    profiles: [
      "one-light-ui one-light-syntax"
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