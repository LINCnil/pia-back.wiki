# Install node with nvm manager

This part is based on the [nvm documentation]
(https://github.com/nvm-sh/nvm)

Use the sh script for easy install
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
```

Next, you have to copy and paste the lines below into the `./bash_profile` file, 
```
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

Install node 12 version using nvm manager
```
nvm install 12
```