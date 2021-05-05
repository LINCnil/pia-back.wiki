# Clone project and install dependencies

First, clone the PIA project from the LINCnil repository:

`
cd ~/ && git clone https://github.com/LINCnil/pia.git
`

Move the folder inside /var/www

`sudo mv pia /var/www`

Next, go inside the folder and type `yarn install` to download dependencies.

Then, build a production version with `yarn prod`, this command creates a **dist/pia** directory. 