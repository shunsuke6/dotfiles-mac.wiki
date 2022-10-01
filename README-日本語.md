# dotfiles

Mac book の CLI で使用している dotfiles です。

ターミナルは Alacritty を使用しています。

現在移行したばかりで、動作できる状態にはしていますが、問題があるうまくいかない部分もあるかもしれません。

随時、修正していきます。

## 概要

![](https://user-images.githubusercontent.com/84017923/192322032-133ed1bd-316a-4547-9138-afbb187ec85c.png)

### コンテンツ

- neovim plugins(lua)
- tmux
- zsh
- zinit
- Alacritty
- asdf

## インストール方法

## 必要なソフトウェア

- git
- curl
- wget
- homebrew
- neovim

### packer のインストール

```bash
cd ~
git clone --depth 1 https://github.com/wbthomason/packer.nvim /
~/.local/share/nvim/site/pack/packer/start/packer.nvim
```

### git clone

```bash
git clone https://github.com/shunsuke6/dotfiles-mac.git .dotfiles
```

### gitcongfig の変更

```bash
cd .dotfiles
vi .gitconfig
  email = <your email address>
  name = <your user name>
```

### ローカライゼーションの変更

日本場合変更は不要。

- language

```bash
vi .zshrc
  export lang=ja_jp.utf-8`
```

- datetime

```bash
vi .config/nvim/lua/plugins/sidebar.lua
  format = "%b %d日 (%a) %h:%m"`
```

### install

dotfiles のディレクトリの作成。

```bash
./install.sh
```

アプリケーションを shell か手動でインストールする。

もし zsh を使ってないなら`chsh -s /usr/bin/zsh`を実行する。

自動でインストールする場合 `app-install.sh`を実行する。

アプリケーションリストは[ここ](#アプリのインストール)。

---

zsh プラグインといくつかのパッケージを github かスクリプトからインストールする。

```bash
exec zsh
```

asdf のプラグイン、.NET のツール、poetry,ghcup,rustup のインストール。

```bash
~/bin/update-devtools.sh
```

neovim プラグインのインストールと helptag の作成と lsp のインストール。

`.config/nvim/lua/plagins/null-ls.lua`を変更してリンターとフォーマッターの調節を推奨。

```bash
vi +packersync
   :helptags all
   :lspinstallinfo
   :checkhealth
```

もし PackerSync の実行で UI が止まるなら
[この Wiki](https://github.com/shunsuke6/dotfiles-mac/wiki/Mac-OS%E3%81%A7%E3%81%AEPakcer%E3%81%AE%E3%83%95%E3%83%AA%E3%83%BC%E3%82%BA%E8%A7%A3%E6%B6%88)
を見て下さい。

## アプリのインストール

```bash
./app-install.sh
```

Homebrew を使用してアプリをインストールします。

app list

- bashdb
- clang(llvm)
- cmake
- codespell
- composer
- colordiff
- cppcheck
- deno
- fd
- fzf
- gawk
- github-cli
- google-java-format
- imagemagick
- jq
- llvm
- luarocks
- maven
- nginx
- openssh
- ranger
- ripgrep
- shfmt
- shellcheck
- source-highlight
- stylua
- sqlfluff
- tidy

## 手動でインストールが必要なソフト

- [bemenu](https://github.com/Cloudef/bemenu)
- [editorconfig-checker](https://github.com/editorconfig-checker/editorconfig-checker)

## tmuxのセットアップ

Mac OS でのtmux-256colorセットアップが必要。

参照: [bbqtd/macos-tmux-256color.md](https://gist.github.com/bbqtd/a4ac060d6f6b9ea6fe3aabe735aa9d95)
