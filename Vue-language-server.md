# [Vue language server](https://github.com/vuejs/vetur/tree/master/server)
Since vetur (provider of `vue-language-server`) does not have any wiki explaining their config for other LSPs. This documentation is a starting point to get `vls` running on LanguageClient-neovim.

## Requirements
+ Node.js and npm
+ [LanguageClient-neovim](https://github.com/autozimu/LanguageClient-neovim/blob/next/INSTALL.md)

## Installation
Install `vls` via terminal (`sudo` might be required if permission was denied):
```bash
npm i vue-language-server -g
```

## Client Configuration
Vue language server will provide the binary `vls` on your global `$PATH`. To get `vls` to run on any `.vue` file, add the server commands option:
```vim
let g:LanguageClient_serverCommands = {
    " other server commands...
    \ 'vue': ['vls'],
    \ }
```
If it wasn't installed globally, you can specify the exact path of the executable by replacing `['vls']` with `['/path/to/your/vls']`.

## Server Configuration
If all goes well then `vls` should start working once you open a `.vue` file in vim. __But in the case it does not, it will be required to provide `vls` with some default server configs__. So following that, first specify the `settings.json` by making sure to load settings in your vimrc/init.vim:

```vim
let g:LanguageClient_loadSettings=1

" Below is optional, if you want it available globally,
" else by default settings.json will reside in you project root directory ($PROJECT_ROOT/.vim/settings.json)
let g:LanguageClient_settingsPath='/full/path/to/settings.json'
```

Add default server configs to `settings.json` for `vls`:
```json
{
    "initializationOptions": {
        "config": {
            "vue": {
                "useWorkspaceDependencies": false,
                "validation": {
                    "template": true,
                    "style": true,
                    "script": true
                },
                "completion": {
                    "autoImport": false,
                    "useScaffoldSnippets": false,
                    "tagCasing": "kebab"
                },
                "format": {
                    "defaultFormatter": {
                        "js": "none",
                        "ts": "none"
                    },
                    "defaultFormatterOptions": {},
                    "scriptInitialIndent": false,
                    "styleInitialIndent": false
                }
            },
            "css": {},
            "html": {
                "suggest": {}
            },
            "javascript": {
                "format": {}
            },
            "typescript": {
                "format": {}
            },
            "emmet": {},
            "stylusSupremacy": {}
        }
    }
}
```

### Future Updates
If there are any issues or features needed in the future with `vls` I'll try and update this page as soon as I or anyone else willing to can edit this page.

## References
+ [Latest vue-language-server (vue-ls) fails to initialize](https://github.com/tomv564/LSP/issues/565)
+ [vue-language-server fails to start if initializationOptions is undefined](https://github.com/vuejs/vetur/issues/1188)