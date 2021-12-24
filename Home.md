Welcome to the .dotfiles wiki!

# Vimspector

## Reference

* https://github.com/puremourning/vimspector
* https://app.tettra.co/teams/home-ytg4346/pages/vimspector

## Install latest vim (>=8.2)
```bash
sudo add-apt-repository ppa:jonathonf/vim
sudo apt update
sudo apt install vim
```

## download tar ball
```bash
// https://github.com/puremourning/vimspector/releases
// wget https://github.com/puremourning/vimspector/releases/download/1472261046/vimspector-linux-1472261046.tar.gz

// mkdir -p ~/.vim/pack
// tar zxf vimspector-linux-1472261046.tar.gz -C ~/.vim/pack
```

## Add following to vimrc
Plugin 'puremourning/vimspector'
" vimspector                                                                                                                                                                                                                                                                                                          # packadd! vimspector                                                                                                                                                                                                                                                                                                   let g:vimspector_enable_mappings = 'HUMAN'    

## start vim to enable language server
```bash
:LspInstallServer
./install_gadget.py --all
```

## Install widgets
vscode-cpptool
pydebug

## Operation
* Key mapping: https://github.com/puremourning/vimspector#mappings

## Configuration
https://puremourning.github.io/vimspector/configuration.html#exception-breakpoints
https://puremourning.github.io/vimspector-web/demo-setup.html
https://github.com/puremourning/vimspector#python-remote-debugging

# nvim

1. download application
```bash
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim.appimage
chmod u+x nvim.appimage
```
2. if see error "requires python3 support":
```bash
pip3 install neovim
```

2.1 Make sure vim and python dll are both 32 or 64 bit
2.2 Tell vim where to find the python dll by either
2.2.1 Make python path searchable, e.g., SET PATH=C:\Users\magictree\AppData\Local\Programs\Python\Python310;%PATH%
2.2.2 Or, add following to .vimrc
```bash
set pythonthreedll=C:\Users\magictree\AppData\Local\Programs\Python\Python310\python310.dll
set pythonthreehome=C:\Users\magictree\AppData\Local\Programs\Python\Python310
```