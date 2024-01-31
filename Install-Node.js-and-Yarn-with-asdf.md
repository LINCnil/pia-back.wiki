# Install Node.js:

We are going to use asdf for this part.
Install Node.js with this command:

```bash
asdf plugin add nodejs
```

Then install the adequate Node.js version 20.10.0: 

```bash
asdf install nodejs 20.10.0
```
Now, we have to use it as our main Node.js version:

```
asdf global nodejs 20.10.0
```

# Next, install Yarn:

```bash
asdf plugin add yarn
```

We are using the Yarn 1.22.19 and use it as our global Yarn version.

```
asdf install yarn 1.22.19
```

```
asdf global yarn 1.22.19
```

## Checking your Node version

To show the current version, type:
```
node --version
```