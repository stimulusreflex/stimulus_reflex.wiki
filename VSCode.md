# VSCode

These are our recommendations for configuring VSCode. 

## Extensions

* [Ruby](https://marketplace.visualstudio.com/items?itemName=rebornix.Ruby)
* [Prettier-Standard](https://marketplace.visualstudio.com/items?itemName=numso.prettier-standard-vscode)

## Settings 

Make sure to put these in a workspace specific settings file in case any of these options are different than what you have in your global settings. 

If you do not have a workspace specific settings file yet:

```sh
mkdir .vscode 
cd .vscode
touch settings.json
```

Open this file and add the following:

```
{
  "editor.formatOnSave": false,
  // Javascript specific settings
  "[javascript]": {
    "editor.formatOnSave": true,
    // https://github.com/numso/prettier-standard-vscode
    "editor.defaultFormatter": "numso.prettier-standard-vscode"
  },
  // Ruby specific settings
  "[ruby]": {
    "editor.formatOnSave": true,
    // https://github.com/rubyide/vscode-ruby
    "editor.defaultFormatter": "rebornix.ruby"
  },
  // PLUGIN SETTINGS: Ruby
  // Use built-in language server
  "ruby.useLanguageServer": true,
  // Time (ms) to wait after keypress before running enabled linters.
  "ruby.lintDebounceTime": 1500,
  //run non-lint commands with bundle exec
  "ruby.useBundler": true,
  "ruby.lint": {
    // enable standard via bundler
    "standard": {
      "useBundler": true
    }
  },
  // ruby formatter
  "ruby.format": "standard"
}
```