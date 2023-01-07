## Prerequisites
- [Git](https://git-scm.com)
- [Rust](https://rust-lang.org) with Cargo, which can be installed with the following command:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
``` 

- [tauri](https://tauri.app) which can be installed with the following cargo command:

```bash
cargo install tauri-cli
```

## Setting up the project
First you need to clone and go into this repository

```bash
git clone https://github.com/DiscordTauri/discord-tauri.git
cd discord-tauri
```

Then you can run the dev environment for testing the app using this command:

```bash
cargo tauri dev
``` 

## Building (with optimisations)
Now for building the project you can run:

```bash
cargo tauri build
```

And then to reduce the size (optional) even more, you can use `upx`

```bash
upx --best --lzma src-tauri/target/release/discord-tauri
```

Now you can use this binary, but you can also find full bundled installers in `src-tauri/target/release/bundle`