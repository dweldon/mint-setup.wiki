## install
```sh
sudo add-apt-repository ppa:webupd8team/atom
sudo apt-get update
sudo apt-get install atom
```

## .bashrc
```
alias a='atom'
```

## packages
```sh
apm install atom-prettify
apm install language-jade
apm install linter-coffeelint
apm install minimap
apm install Stylus
apm install script-runner
apm install theme-switch
```

## config.cson
```coffee
"*":
  welcome:
    showOnStartup: false
  whitespace:
    ignoreWhitespaceOnCurrentLine: false
    keepMarkdownLineBreakWhitespace: false
  core:
    autoHideMenuBar: true
    themes: [
      "one-light-ui"
      "solarized-light-syntax"
    ]
  editor:
    invisibles: {}
    scrollPastEnd: true
    showIndentGuide: true
  "theme-switch":
    profiles: [
      "one-light-ui solarized-light-syntax"
      "one-dark-ui one-dark-syntax"
    ]
  "bracket-matcher":
    autocompleteBrackets: false
    autocompleteSmartQuotes: false
  linter:
    errorPanelHeight: 172
    showErrorInline: false
".source.styl":
  whitespace:
    removeTrailingWhitespace: true
".jade.source":
  whitespace:
    removeTrailingWhitespace: true
```

## git
```sh
git config --global core.editor "atom --wait"
```