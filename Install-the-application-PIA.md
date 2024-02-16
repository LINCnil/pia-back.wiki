# Clone project and install dependencies

- Clone the PIA project from the LINCnil repository: `cd ~/ && git clone https://github.com/LINCnil/pia.git`

- Move the folder inside /var/www: `sudo mv pia /var/www`

- Go inside the folder: `cd /var/www/pia`

- Type `yarn install` to download dependencies.

- Then, build a production version with: `yarn prod`.

This command will create a **dist/pia-angular** directory. 