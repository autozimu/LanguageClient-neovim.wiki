# [Vue language server](https://github.com/vuejs/vetur/tree/master/server)
I've had a lot of trouble getting this working with LanguageClient-neovim, probably because vetur (provider of `vue-language-server`) does not have any wiki explaining their config for other LSPs. This documentation is for those who were not able to get `vls` running on LanguageClient-neovim.

## Requirements
+ Node.js and npm
+ [LanguageClient-neovim](https://github.com/autozimu/LanguageClient-neovim/blob/next/INSTALL.md)

## Installation
```sh
# sudo if permissions denied
$ npm i vue-language-server -g
```

## Client Configuration
Once `vue-language-server` is installed, it will provide the binary `vls` on your `$PATH`. Now in your vimrc/init.vim file add:
```vim
let g:LanguageClient_serverCommands = {
    " other server commands...
    \ 'vue': ['vls'],
    \ }
```
If it wasn't installed globally, you can specify the exact path of the executable by replacing `['vls']` with `['/path/to/your/vls']`.

## Server Configurations
Apparently, `vls` should start working once you open a `.vue` file in vim. But it did not work for me, so after a little digging around I stumbled upon this [ISSUE](https://github.com/tomv564/LSP/issues/565) where it was required to provide `vls` with some default configs. So following that, first specify the `settings.json` file. Make sure to load settings file in your vimrc/init.vim:

```vim
" Vimrc/init.vim
let g:LanguageClient_loadSettings = 1

" Below is optional, if you want it available globally,
" else settings.json will reside in you project root directory ($PROJECT_ROOT/.vim/settings.json)
let g:LanguageClient_settingsPath = $HOME . '/path/to/settings.json'
```

Now in the `settings.json` file, add the default configs for vue:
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

According to the issue (in the link above), they initially had "vetur" instead of "vue" in their `settings.json`, but it will gave me an error of `validation is undefined (Unhandled Promise Error)` but still worked fine. However, if it's changed from "vetur" to "vue" then the error is gone (for now at least). If "vue" did not work for you then you may change it back to "vetur".

### Future Updates
Hope that helps anyone not able to get `vue-language-server` working properly with LanguageClient-neovim. If there are any issues in the future with `vls` I'll try and update this page as soon as possible. Or anyone else is welcome to edit this page to help others to get `vls` working properly with LanguageClient-neovim... if `vls` breaks again 😕 

## References
+ [Latest vue-language-server (vue-ls) fails to initialize](https://github.com/tomv564/LSP/issues/565)
+ [vue-language-server fails to start if initializationOptions is undefined](https://github.com/vuejs/vetur/issues/1188)
