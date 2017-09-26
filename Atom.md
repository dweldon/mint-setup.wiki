## packages
```sh
apm install Stylus \
atom-prettify \
autoclose-html \
busy-signal \
file-icons \
gruvbox-plus-syntax \
intentions \
javascript-snippets \
language-babel \
language-graphql \
language-jade \
language-vue \
linter \
linter-coffeelint \
linter-eslint \
linter-ui-default \
minimap \
script-runner \
toggle-quotes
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
    themes: [
      "one-dark-ui"
      "gruvbox-plus-syntax"
    ]
  editor:
    invisibles: {}
    scrollPastEnd: true
    showIndentGuide: true
  "exception-reporting":
    userId: "5efd2d5d-280d-4d5d-a265-909c48d004b8"
  "gruvbox-plus-syntax": {}
  "language-babel": {}
  linter: {}
  "linter-eslint":
    fixOnSave: true
    lintHtmlFiles: true
  "linter-ui-default":
    showPanel: true
  "toggle-quotes":
    quoteCharacters: "\"'`"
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