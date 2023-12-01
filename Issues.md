**This page is not frequently updated, so please also check issues opened and closed to find answer.**

## Telescope colorscheme preview not works

https://github.com/ayamir/nvimdots/pull/1085#issuecomment-1833612011

## `nvim-qt` command not showing

`lazy.nvim` will reset `rtp` for better performance. In this case, `nvim-qt`'s rtp got reset, so it's not shown in the command candidate.
Add `vim.api.nvim_command("set runtimepath+=" .. global.home .. "/path/to/nvim-qt/runtime")` after `require("core.pack")` in `core/init.lua` to add the `nvim-qt` rtp back.

## Clipboard for WSL2 users

Please refer to [the FAQ](https://github.com/neovim/neovim/wiki/FAQ#how-to-use-the-windows-clipboard-from-wsl) and add `win32yank.exe` to your path.

We don't use `clip.exe` to copy because it can't handle UTF-8 string correctly, details: https://github.com/ayamir/nvimdots/issues/762


## LSP servers don't autostart.

Please check [this file](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md) to make sure your directory can be detected as a working directory.

For example (gopls):

Your root directory need a `go.mod` and your `.go` file need to be created
first. Then LSP will autostart when you edit `.go` file next time.

## Disable `FormatOnSave` by default

Set `settings["format_on_save"] = false` in `lua/core/settings.lua`

## Copilot setup.

Make sure your github account is signed up for [copilot](https://copilot.github.com/).

Then use `Copilot auth` command to setup.

## Add snippets

I just copy `friendly-snippets`'s `package.json` to `snips` directory.

So you need add your snippets follow these steps:

1. Check the language's snippet file place defined in `package.json`.

![go.json place](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170133.png)

2. So create `snippets/go.json` and fill content like this:

`touch snippets/go.json`

![go.json content](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170354.png)

3. Finally, check the new snippets!

![result](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170622.png)

## LSP server start failed

You need to use the latest LTS version (such as `v16.13.2`) to make sure `LSP` installed from `npm` works normally.

Relevant debug info is located in `~/.cache/nvim/lsp.log`.

You can use `tail ~/.cache/nvim/lsp.log` to check latest error info.

## Change dashboard startup image

1. Prepare your original image.
2. Use [ascii-image-converter](https://github.com/TheZoraiz/ascii-image-converter) convert it to ascii image.
3. Replace content of `dashboard.section.header.val` defined in `lua/modules/configs/ui/alpha.lua` with your ascii image.
4. Resatrt `nvim`.

## Debug for c/cpp

Make sure first use `g++` or `clang++` with `-g` flag to get executable `a.out` file.

## Remove `nvimdots`

For *nix:

```shell
rm -rf ~/.config/nvim
rm -rf ~/.local/share/nvim
```

For Windows:

Delete these two folders: `~\AppData\Local\nvim` and `~\AppData\Local\nvim-data`.

## Issues while using clangd (C/C++ LSP)

Make sure to have the following tool available in `$PATH`
- clang++
- clang
- gcc
- g++

### MacOS/Unix

For MacOS users, this can often be achieved by installing LLVM (it comes with the whole suite):

```shell
brew install llvm
```

If you are using nix-darwin, then add `pkgs.llvm` to `environment.systemPackages`:

<details>

<summary>Example <code>darwin-configuration.nix</code></summary>

<br>

```nix
{ config, pkgs, lib, ... }:

let
  inherit (pkgs) callPackage fetchFromGitHub;
  inherit (builtins) fetchTarball;

  homeDir = builtins.getEnv "HOME";

in
{
  # auto gc
  nix = {
    gc = {
      automatic = true;
      options = "--max-freed $((25 * 1024**3 - 1024 * $(df -P -k /nix/store | tail -n 1 | awk '{ print $4 }')))";
    };
    package = pkgs.nixUnstable;

    # enable flake and experimental command
    extraOptions = ''
      auto-optimise-store = true
      experimental-features = nix-command flakes
      keep-outputs = true
      keep-derivations = true
      trusted-users = root ${username}
    '' + lib.optionalString (pkgs.system == "aarch64-darwin") ''
      extra-platforms = x86_64-darwin aarch64-darwin
    '';
  };

  environment = {
    systemPackages = with pkgs; [
    llvmPackages
    ];

    # add shell installed by nix to /etc/shells
    shells = with pkgs; [
      zsh
    ];

    # Setup environment variables to pass to zshrc
    variables = {
      PATH = "${pkgs.llvmPackages.out}/bin:$PATH";
    };
  };

  services = {
    # Auto upgrade nix package and the daemon service.
    nix-daemon.enable = true;
  };

}

```

</details>
