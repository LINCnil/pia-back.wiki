Install Ruby:
We are going to use asdf for this part.

Install Ruby with this command:

```
asdf plugin add ruby
```

Then install the adequate Ruby version 3.4.x (See the corresponding version https://github.com/LINCnil/pia-back/blob/master/.ruby-version):

```
asdf install ruby 3.4.x
```

Now, we have to use it as our main Ruby version:

```
asdf global ruby 3.4.x
```

## Checking your Ruby version

To show the current version, type:
```
ruby --version
```