## Step 1. Install Pathogen for Vim

### Get Pathogen
https://github.com/tpope/vim-pathogen

```bash
$ mkdir -p ~/.vim/autoload ~/.vim/bundle && \
$ curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```

### Add one line to your `~/.vimrc`

```
execute pathogen#infect()
syntax on
```

## Step 2. Install Vim for LFE

https://github.com/lfe-support/vim-lfe

```bash
$ cd ~/.vim/bundle
$ git clone https://github.com/lfe/vim-lfe.git
```

## Step 3. Done!
