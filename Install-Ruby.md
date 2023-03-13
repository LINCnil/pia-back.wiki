## System install
The quick way is to make a system install without version management.

This can be achieved simply with the following command:
```
sudo apt-get install ruby ruby-dev
```

Then skip to the part "Checking your Ruby version" of this chapter.

## Or with a version manager
If your needs include version management, here is a short guide to install rbenv (see: https://github.com/rbenv/rbenv). 
Start by cloning the following repository:

```
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
```

Add ~/.rbenv/bin to your $PATH for access to the rbenv command-line utility:
```
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
```

Then setup rbenv in your shell with:
```
~/.rbenv/bin/rbenv init
```
, or just type:
```
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
```

Then restart your shell:
```
source ~/.bashrc
```

Once rbenv is installed, it needs the ruby-build plugin to be able to install versions of Ruby.

Type:
```
mkdir -p "$(rbenv root)"/plugins
```

Then:
```
git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
```

You should at this point be able to run the command:
```
rbenv install -l
```
Which gives a list of versions to choose from.

We recommend installing 3.1.3 or higher with the command:
```
rbenv install 3.1.3
```

After the compilation, you must set the ruby version as global:
```
rbenv global 3.1.3
```

## Checking your Ruby version

To show the current version, type:
```
ruby --version
```