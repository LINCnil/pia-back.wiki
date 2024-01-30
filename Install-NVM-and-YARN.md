# Install Node with NVM Manager

We are going to use asdf for this part. Install Node.js and NVM with this command:

```bash
asdf plugin add nodejs
```

Install Node.js version 20.10.0. This instruction will install the adapted version of NVM too: 

```bash
asdf install nodejs 20.10.0
```
Now, we have to use it as our main nodejs version

```
asdf global nodejs 20.10.0
```

# Next, install the Yarn plugin:

```bash
asdf plugin add yarn
```

We are using the yarn 1.22.19 and use it as our global yarn version.

```
asdf install yarn 1.22.19
```

```
asdf global yarn 1.22.19
```