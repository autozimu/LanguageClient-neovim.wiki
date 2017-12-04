# [CQuery](https://github.com/jacobdufault/cquery)

 CQuery is a Low-latency language server for large C++ code-bases, powered by libclang.

## Building

 See https://github.com/jacobdufault/cquery#build-cquery

## Configuration
```vimscript
let g:LanguageClient_serverCommands = {
\ 'cpp': ['yourCQueryDirectory/build/app', '--language-server']                                                                                                                                                                              
\ }
let g:LanguageClient_loadSettings = 1
```
## Workspace configuration
Add in your project a file under `.vim/settings.json` with this content
```
{
        "initializationOptions": {
                "cacheDirectory": "/tmp/cquery",
		"resourceDirectory": "/absolute/path/yourCQueryDirectory/clang_resource_dir"
        }
}
```
_Change `cacheDirectory` according to your needs_