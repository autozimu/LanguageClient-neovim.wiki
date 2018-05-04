## Installation

1. [Install Eclipse JDT Language Server](https://github.com/eclipse/eclipse.jdt.ls#building-from-the-command-line)
1. Create executable `jdtls` in path, with content:
    ```
    java \
        -Declipse.application=org.eclipse.jdt.ls.core.id1 \
        -Dosgi.bundles.defaultStartLevel=4 \
        -Declipse.product=org.eclipse.jdt.ls.core.product \
        -noverify \
        -Xms1G \
        -jar {{ your java lsp installation }}/eclipse.jdt.ls/org.eclipse.jdt.ls.product/target/repository/plugins/org.eclipse.equinox.launcher_1.5.0.v20180207-1446.jar \
        -configuration {{ your java lsp installation }}/eclipse.jdt.ls/org.eclipse.jdt.ls.product/target/repository/config_linux/ \
        "$@"
    ```
1. Add to your vim config:
    ```
    let g:LanguageClient_serverCommands = {
        \ 'java': ['jdtls', '-Dlog.level=ALL'],
        \ }
    ```
All folders should be absolute.



## Browse dependencies
It is not possible right now to browse [dependencies](https://github.com/autozimu/LanguageClient-neovim/issues/392). Here is a workaround:

1. Unpack dependencies sources to project
   ```sh
   mvn dependency:unpack-dependencies -Dclassifier=sources -Dmdep.failOnMissingClassifierArtifact=false
   ```
2. Generate ctags file
   ```sh
   ctags-exuberant -R --language-force=java -f .tags ./test/nifi-test-processors/target/dependency
   ```
3. Point vim to ctags file
   ```vim
   set tags={{ wherever your .tags file is }}
   ```
4. Navigate to deps with `<C-]>`