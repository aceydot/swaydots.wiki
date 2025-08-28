### Arch Linux

Read this first:

>  [!IMPORTANT]
> It is strongly recommended to back up your system with a tool like `timeshift` or `snapper` first.

> [!NOTE]
> The install script assumes you already installed Arch. It doesn't install any hardware stuff like NVIDIA drivers, network etc. It assumes you already handled that.

> [!NOTE]
> The install script will automatically back up all of the necessary files, but i recommend backing them up one more time manually, just in case. I'm not responsible for lost files or broken systems.

> [!CAUTION]
> Always check what a script does before running it.

You need `curl`

To install swaydots, paste this into your terminal:

```bash
sh <(curl -L https://raw.githubusercontent.com/aceydot/swaydots/refs/heads/main/install.sh)
```

### Other
Install script is only available for Arch-based systems at the moment. Sorry :-(