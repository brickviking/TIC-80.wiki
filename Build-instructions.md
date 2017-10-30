## Windows
### with Visual Studio 2015
- install Visual Studio 2015
- install GIT
- run following commands in `cmd`
```
mkdir tic
cd tic
git clone https://github.com/nesbox/3rd-party
git clone https://github.com/nesbox/TIC-80
```
- open `TIC-80\build\windows\tic\tic.sln` and build
- enjoy :)

### with MinGW32
follow the instructions in the tutorial https://matheuslessarodrigues.github.io/tic80-build-tutorial/
made by [@matheuslessarodrigues](https://github.com/matheuslessarodrigues)

## Linux

### Debian

For Debian based systems (e.g. Ubuntu), run the following commands in your Terminal:
```
sudo apt-get install git build-essential libgtk-3-dev
git clone https://github.com/nesbox/TIC-80
cd TIC-80
make linux32 (or linux64/arm depending on your system)
```

### Arch

Please see the AUR package, [`tic-80`](https://aur.archlinux.org/packages/tic-80/).

## iOS / tvOS
You can find iOS/tvOS version here https://github.com/CliffsDover/TIC-80