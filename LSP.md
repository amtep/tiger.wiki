# LSP Server

Tiger has a module that can serve as a Language Server Protocol server, which is something that you can add to your editor to provide various context-dependent services such as tab completion and looking up references.

Tiger's server is currently quite limited and can perform the following services:
* Provide info when hovering the mouse over a datatype expression in the localization files.
* Tab completion for datatype expressions (still missing game concepts and game item name suggestions).

## Building the LSP server

The code for it is currently in the "lsp" branch on github, and is not available in the main branch or in releases.
You will have to build it yourself with the Rust compiler.

```
git checkout lsp
cargo build -p tiger-lsp --release
```

## Configuring your editor to use the LSP server

### IntelliJ

1. Install the [LSP4IJ plugin](https://plugins.jetbrains.com/plugin/23257-lsp4ij)
<img width="745" height="479" alt="2026-04-05_16 58 51-453176_idea64" src="https://github.com/user-attachments/assets/c953e790-f5ab-45d7-8af6-2cbbb1939dca" />
<img width="1212" height="386" alt="2026-04-05_17 20 05-1175ed_%pn" src="https://github.com/user-attachments/assets/afc1877c-c2e6-4a7b-8870-6094653b737c" />


2. Open the "Language Server Console" and right click to create a new language server
<img width="883" height="548" alt="2026-04-05_17 01 26-6cb4b8_idea64" src="https://github.com/user-attachments/assets/5c94097f-e741-4247-99b4-a14130a9cc48" />

3. Name the server however you want and provide the path to the `tiger-lsp.exe`
<img width="731" height="591" alt="2026-04-05_17 03 38-4c562e_idea64" src="https://github.com/user-attachments/assets/1ad31d60-a16a-46d8-914a-6a4626357b91" />

4. Under "Mappings" setup which files should be parsed as which language
- `*.yml` > `pdx-localization`
<img width="1060" height="310" alt="2026-04-05_17 16 23-5bef79_idea64" src="https://github.com/user-attachments/assets/402a0123-3827-4e3b-b4ea-5acefaafa0e8" />



### Helix

1. Copy the executable from `target/release/tiger-lsp` to somewhere in your `PATH`. On linux this could be `$HOME/.local/bin/`.
2. Create or edit the `languages.toml` file for Helix. On linux it would be in `$HOME/.config/helix`.
```toml
[language-server.tiger-lsp]
command = "tiger-lsp"

[[language]]
name = "pdx-localization"
scope = "source.pdx-localization"
comment-tokens = "#"
language-servers = ["tiger-lsp"]
file-types = [{glob = "localization/**/*.yml"}]
```
3. Create another `languages.toml` file in your mod that specifies which game the mod is for. On linux, the file would be in `.helix` at the top of your mod.
```toml
[language-server.tiger-lsp.config]
game = "ck3"
```
4. Move your cursor to something like `[GetPlayer]` in a localization file, and press SPACE followed by `k`. A small window saying "global promote GetPlayer: Character" should pop up.

