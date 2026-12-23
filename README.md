# Neo Vim config

### dependency packages
- neovim
- vim plug
- clang (in clang users)
- yarn
- nodejs (>= 16.18.0)
- npm


### How to config

1. install depandency packages

```
// example in archlinux

// install packages
sudo pacman -S neovim clang yarn nodejs npm

// install vim-plug
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'

```

2. install neovim plugins

```
// open init.vim (~/.config/nvim/init.vim)
nvim init.vim

// install plugin
:w
:so %
:PlugInstall
```

3. coc.nvim config

```
// clang install
:CocInstall coc-clangd
:CocCommand clangd.install

// pyright install
:CocInstall coc-pyright

```

4. additional config(Clip Board in WSL)

```
//install packages
sudo pacman -S --needed curl unzip

//install win32yank
curl -fLo /tmp/win32yank.zip https://github.com/equalsraf/win32yank/releases/latest/download/win32yank-x64.zip

unzip -o /tmp/win32yank.zip win32yank.exe -d /tmp

sudo install -m 755 /tmp/win32yank.exe /usr/local/bin/win32yank.exe

//check install
which win32yank.exe

echo "클립보드 테스트" | win32yank.exe -i

win32yank.exe -o
```

