# Clone project and install dependencies

First, clone the pia project from LINCnil repository
```
https://github.com/LINCnil/pia.git
```

move back and change rights
```sudo chown -R $USER ./pia```

Would you like to checkout on the latest tag you could do ?
```
latesttag=$(git describe --tags)
echo checking out ${latesttag}
git checkout ${latesttag}
```

Next, go to pia folder and type ```npm install``` to download dependencies. Build a production version ```npm run build --prod```, this command creates a **dist/pia** directory. 