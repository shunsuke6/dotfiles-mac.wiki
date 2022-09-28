Packer seems to have a freezing on Mac OS.

It Happens with sync and update commands, when the number of plug-ins exceeds 70.

You can see the details [Packer.nvim Issue#202](https://github.com/wbthomason/packer.nvim/issues/202)

Probably due to the mac's ulimit default of 256.

## Solution Overview

Solution Overview is ...

- [change ulimit](#change-ulimit)

- [change file displacer limit](#change-file-displacer-limit)

- [setting max_jobs](#setting-max_jobs)

'change file displacer limit would' be best but it would permanently change the OS configuration.

The easy one is 'change ulimit'.

I have not tried 'setting max_jobs'.

## change-ulimit

Run ulimit change.

```sh
$ ulimit -S -n 200048
```

Than try the PackerSync again.

```
$ vi +PackerSync
```

This is temporary and will return to 256 after reloading of zsh.

I think it would be a good idea to add it to .zshrc.

```sh
echo 'ulimit -S -n 200048' >> ~/.zshrc
```

## change-file-displacer-limit

create xml file

```sh
$ vi /Library/LaunchDaemons/limit.maxfiles.plist
```
Contents include.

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

Changed owner to root

```sh
$ sudo chown root:wheel /Library/LaunchDaemons/limit.maxfiles.plist
```

Validation

```sh
$ sudo launchctl load -w /Library/LaunchDaemons/limit.maxfiles.plist
```

Confirmation of change

```
$ ulimit -n
64000
```

Than try the PackerSync again.

```
$ vi +PackerSync
```

resource:

- [https://github.com/wbthomason/packer.nvim/pull/889](https://github.com/wbthomason/packer.nvim/pull/889)
- [https://github.com/akinsho/dotfiles/blob/7e6f90b79a4b64589616daac50674b8fe49d5d6a/neorg/macos.norg](https://github.com/akinsho/dotfiles/blob/7e6f90b79a4b64589616daac50674b8fe49d5d6a/neorg/macos.norg)

## setting-max_jobs

I have not tried.

perhaps...

```
$ vi ~/.config/nvim/lua/plugin.lua
```
Around line 4

```lua
    use({
        "wbthomason/packer.nvim",
        opt = true,
    })
```
Change ↑ to the following...

```lua
    use({
        "wbthomason/packer.nvim",
        opt = true,
        config = {display = {open_cmd = 'leftabove 75vnew \\[packer\\]'}, max_jobs = 10},
    })
```