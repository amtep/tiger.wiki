# LSP Server

Tiger has a module that can serve as a Language Server Protocol server, which is something that you can add to your editor to provide various context-dependent services such as tab completion and looking up references.

Tiger's server is currently quite limited and can perform the following services:
* Provide info when hovering the mouse over a datatype expression in the localization files.

## Building the LSP server

The code for it is currently in the "lsp" branch on github, and is not available in the main branch or in releases.
You will have to build it yourself with the Rust compiler.

```
git checkout lsp
cargo build -p tiger-lsp --release
```

## Configuring your editor to use the LSP server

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
file-types = [{glob = "localization/*/*.yml"}, {glob = "localization/*/*/*.yml"}]
```
3. Create another `languages.toml` file in your mod that specifies which game the mod is for. On linux, the file would be in `.helix` at the top of your mod.
```toml
[language-server.tiger-lsp.config]
game = "ck3"
```
4. Move your cursor to something like `[GetPlayer]` in a localization file, and press SPACE followed by `k`. A small window saying "global promote GetPlayer: Character" should pop up.