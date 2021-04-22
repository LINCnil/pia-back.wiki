# Install ruby

_You can do this either way according to your needs_
#### 1. __*system install*__
The quick way is to make a system install without version management. This can be achieved simply with the command `sudo apt-get install ruby ruby-dev` and skip to the next part of this chapter, checking your ruby version. 

#### 2. __*with a version manager*__
If your needs include version management, here is a short guide to install rbenv (a more detailed guide can be found at the link below). 
Start by cloning the following repository:
This step is based on the rbenv doc _(see documentation at https://github.com/rbenv/rbenv)_

`git clone https://github.com/rbenv/rbenv.git ~/.rbenv`

Add ~/.rbenv/bin to your $PATH for access to the rbenv command-line utility:

`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile`

Then setup rbenv in your shell with `~/.rbenv/bin/rbenv init`, or just type `echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`, then restart your shell.

Once rbenv is installed, it needs the ruby-build plugin to be able to install versions of Ruby.

Just type `mkdir -p "$(rbenv root)"/plugins`
then 
```git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build```


You should at this point be able to run the command `rbenv install -l`, which gives a list of versions to choose from. We recommend installing 2.7.3 or higher with the command `rbenv install 2.7.3`
After the compilation, you must set the ruby version as global: `rbenv global 2.7.3`

### Checking your Ruby version

Type `ruby --version` to show the current version. It should display 2.7.3.