Welcome to the .dotfiles wiki!

# Reference
https://github.com/puremourning/vimspector

# Installation
## Install latest vim (>=8.2)
sudo add-apt-repository ppa:jonathonf/vim
sudo apt update
sudo apt install vim

## download tar ball

https://github.com/puremourning/vimspector/releases
wget https://github.com/puremourning/vimspector/releases/download/1472261046/vimspector-linux-1472261046.tar.gz

mkdir -p ~/.vim/pack
tar zxf vimspector-linux-1472261046.tar.gz -C ~/.vim/pack

" vimspector                                                                                                                                                                                                                                                                                                          packadd! vimspector                                                                                                                                                                                                                                                                                                   let g:vimspector_enable_mappings = 'HUMAN'    
# Plugin 'puremourning/vimspector' probably not needed

# start vim to enable language server
:LspInstallServer
./install_gadget.py --all

# Operation
* Key mapping: https://github.com/puremourning/vimspector#mappings

# Configuration
https://puremourning.github.io/vimspector/configuration.html#exception-breakpoints
https://puremourning.github.io/vimspector-web/demo-setup.html
https://github.com/puremourning/vimspector#python-remote-debugging

