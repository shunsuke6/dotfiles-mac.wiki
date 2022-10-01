PackerをMac OSでフリーズしてしまうようです。

プラグインの数が70を超えると、`PackerSync`と`PackerSync`のコマンドで発生してしまうようです。

ここで詳細に書いてあります。[Packer.nvim Issue#202](https://github.com/wbthomason/packer.nvim/issues/202)

おそらくMacのulimit fileのデフォルトが256であることが原因だと思われます。

※私が使用しているArch LinuxとWSLのUbuntuは共に1024でした。

## 解決策の概要

解決策は、

- [ulimitの変更](#ulimitの変更)

- [ファイルディスプレーサの限界値の変更](#ファイルディスプレーサの限界値の変更)

- [max_jobsの設定](#max_jobsの設定)

'ファイルディスプレーサの限界値の変更' をするとほとんど解決するようですが、OSの設定を恒久的に変更することになります。

'ulimitの変更'が一番簡単だと思います。

max_jobsの設定は試していません。

## ulimitの変更

ulimitの変更は以下を実行します。

```sh
$ ulimit -S -n 200048
```

その後、`PackerSync`を再度試してみてください。

```
$ vi +PackerSync
```

この変更は一時的なものなので、zshの再読み込み後は256に戻ります。

.zshrcに追記するのがいいと思います。

```sh
echo 'ulimit -S -n 200048' >> ~/.zshrc
```

## ファイルディスプレーサの限界値の変更

xmlファイルを作成します。

```sh
$ vi /Library/LaunchDaemons/limit.maxfiles.plist
```
内容は以下の通りです。

```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
         "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
      <key>Label</key>
      <string>limit.maxfiles</string>
      <key>ProgramArguments</key>
      <array>
         <string>launchctl</string>
         <string>limit</string>
         <string>maxfiles</string>
         <string>64000</string>
         <string>524288</string>
      </array>
      <key>RunAtLoad</key>
      <true/>
      <key>ServiceIPC</key>
      <false/>
   </dict>
   </plist>
```

オーナーをrootに変更。

```sh
$ sudo chown root:wheel /Library/LaunchDaemons/limit.maxfiles.plist
```

設定を有効化します。

```sh
$ sudo launchctl load -w /Library/LaunchDaemons/limit.maxfiles.plist
```

変更が適用されているか確認します。

```
$ ulimit -n
64000
```

その後、`PackerSync`を再度試してみてください。

```
$ vi +PackerSync
```

参考:

- [https://github.com/wbthomason/packer.nvim/pull/889](https://github.com/wbthomason/packer.nvim/pull/889)
- [https://github.com/akinsho/dotfiles/blob/7e6f90b79a4b64589616daac50674b8fe49d5d6a/neorg/macos.norg](https://github.com/akinsho/dotfiles/blob/7e6f90b79a4b64589616daac50674b8fe49d5d6a/neorg/macos.norg)

## max_jobsの設定

試していないが、おそらくこのようにすればいいと思う。

```
$ vi ~/.config/nvim/lua/plugin.lua
```
4行目付近

```lua
    use({
        "wbthomason/packer.nvim",
        opt = true,
    })
```
↑の部分をこのように変更します。

```lua
    use({
        "wbthomason/packer.nvim",
        opt = true,
        config = {display = {open_cmd = 'leftabove 75vnew \\[packer\\]'}, max_jobs = 10},
    })
```