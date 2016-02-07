## install
```sh
sudo add-apt-repository ppa:webupd8team/atom
sudo apt-get update
sudo apt-get install atom
```

## packages
```sh
apm install Stylus
apm install atom-prettify
apm install javascript-snippets
apm install language-babel
apm install language-jade
apm install linter
apm install linter-coffeelint
apm install linter-jscs
apm install minimap
apm install script-runner
apm install theme-switch
```

## config.cson
```coffee
"*":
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
  "linter-eslint": {}
  "linter-jscs":
    fixOnSave: true
  "theme-switch":
    profiles: [
      "one-light-ui solarized-light-syntax"
      "one-dark-ui one-dark-syntax"
    ]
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

## git
```sh
git config --global core.editor "atom --wait"
```