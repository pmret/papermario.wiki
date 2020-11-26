### Windows 10

1. Install or upgrade to WSL 2 Ubuntu following [these instructions](https://aka.ms/wsl2-install)
2. Open up a Linux terminal [in Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701#activetab=pivot:overviewtab) or by typing `wsl` in Command Prompt
3. Run the following command: `sudo apt update && sudo apt upgrade`
4. Run: `cd ~`
5. Follow [the instructions for Linux](#linux) below

If you have Visual Studio Code, you can type `code .` to open the repo. `Ctrl + J` opens up a terminal within VS Code.

### Linux

#### Clone the repository
```sh
$ git clone https://github.com/ethteck/papermario.git
$ cd papermario
```

#### Install build dependencies

```sh
$ ./install.sh
```

Our install script does not support all distros. Please consider contributing to the script if you use another distro!

#### Base ROM

You'll need a Paper Mario (USA) ROM to work on this project. Copy it into the root directory of the repository with the name `baserom.z64` (if you're on Windows, you can enter the WSL filesystem by opening `\\wsl$` in File Explorer; go to `Ubuntu/home/<your username>/papermario`).

#### Install tools and extract ROM

```sh
$ make setup
```

### Compile the game

```sh
$ make -j
```

(Press `Ctrl + C` to cancel.)

If you get `papermario.z64: OK`, you're all set! Otherwise, please feel free to reach out to us in [our Discord channel](https://discord.gg/urUm3VG).

The output ROM is  `papermario.z64` - you can open this in an emulator such as Project64.