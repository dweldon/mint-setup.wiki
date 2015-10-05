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
* language-jade
* Stylus
* script-runner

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
    showInvisibles: true
  "theme-switch":
    profiles: [
      "one-light-ui solarized-light-syntax"
      "one-dark-ui one-dark-syntax"
    ]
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