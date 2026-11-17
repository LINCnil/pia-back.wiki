# Summary

* [Clone the `pia-back` repository and go in it](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#clone-the-pia-back-repository-and-go-in-it)
* [Create and fill the database.yml file](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#create-and-fill-the-databaseyml-file)
* [Install all dependencies](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#install-all-dependencies)
* [Generate and fill the secret_key_base in your application credentials](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#generate-and-fill-the-secret_key_base-in-your-application-credentials)
* [Get a copy of the .env example file and fill it with the adequate information](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#get-a-copy-of-the-env-example-file-and-fill-it-with-the-adequate-information)
* [Create the database then the tables by running the migrations](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#create-the-database-then-the-tables-by-running-the-migrations)
* [Configure the application and generate your CLIENT ID and CLIENT SECRET](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#configure-the-application-and-generate-your-client-id-and-client-secret)
* [SMTP configuration](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#smtp-configuration)
* [Configure the default locale for the authentication emails](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#configure-the-default-locale-for-the-authentication-emails)
* [[OPTIONAL] Enable the authentication mode](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#optional-enable-the-authentication-mode)
  * [Create the first admin account](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#create-the-first-admin-account)
  *   [\[OPTIONAL\] Enable LDAP mode](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#optional-enable-ldap-mode)
  * [[OPTIONAL] Single Sign-On (SSO)](https://github.com/LINCnil/pia-back/wiki/Install-the-pia-back-application#optional-single-sign-on-sso)

# Clone the `pia-back` repository and go in it

Clone the repository and `cd` into its folder:

```
cd ~/ && git clone https://github.com/LINCnil/pia-back.git && sudo mv ~/pia-back /var/www && cd /var/www/pia-back
```

# Create and fill the database.yml file

Make a copy of the example database config yaml file:
```
cp config/database.example.yml config/database.yml
```

Edit the file:

`nano config/database.yml`

There, fill the fields `username` and `password` for each environment with the PostgreSQL username and password created in the step [Install PostgreSQL](https://github.com/LINCnil/pia-back/wiki/Install-PostgreSQL).

# Install all dependencies

If needed you can overwrite the ruby version with: `rbenv local x.y.z`

Launch bundler to install all dependencies: `bundle install`

# Generate and fill the secret_key_base in your application credentials

- Generate the `secret_key_base` with `bin/rake secret`.

- Add it in your credentials using `EDITOR='nano' bin/rails credentials:edit`:

```
secret_key_base: [Fill it with the secret key base you have generated]
```

# Get a copy of the .env example file and fill it with the adequate information

Go in the root path of the `pia-back` project then copy the `.env.example` file in your own `.env` file, using this command line: `cp .env.example .env`

- Generate the `DEVISE_SECRET_KEY` with `bin/rake secret` and paste the secret key in the .env file.

- Generate the `DEVISE_PEPPER` with `bin/rake secret` and paste the secret key in the .env file.

- Also add in the .env file this key: `RAILS_ENV=production`

# Create the database then the tables by running the migrations

- `RAILS_ENV=production bin/rails db:create`

- `RAILS_ENV=production bin/rails db:migrate`

# Configure the application and generate your CLIENT ID and CLIENT SECRET

Enter the rails console with `RAILS_ENV=production bin/rails c`

Launch the command `Doorkeeper::Application.create(name: "PIA", redirect_uri: "urn:ietf:wg:oauth:2.0:oob", scopes: ["read", "write"])`

Find your Client ID and Client SECRET by using `Doorkeeper::Application.select(:uid, :secret).last.uid` and `Doorkeeper::Application.select(:uid, :secret).last.secret`

See:

![image](https://github.com/LINCnil/pia-back/assets/24872475/b82f817d-6faa-4e9a-b5bb-df056049abc5)

You will need to fill the URL of your backend, the CLIENT ID and the CLIENT SECRET data to link your PIA Frontend application to your PIA Backend application. To do that, fill the information in the "Settings" page of your PIA Frontend application.

# SMTP configuration
Set up the SMTP credentials using `EDITOR=nano RAILS_ENV=production bin/rails credentials:edit`:

```
email_from: pia@xxxx.com
smtp_address: xxxx
smtp_port: xxxx
smtp_domain: xxxx
smtp_user_name: xxxx
smtp_password: xxxx
smtp_authentication: :cram_md5
smtp_enable_starttls_auto: true
```

# Configure the default locale for the authentication emails

The PIA tool can send different emails when the authentication module is enabled (new user, new evaluation ready, ...).

The default locale for the content of the authentication emails is English (en).

Define `DEFAULT_LOCALE="[locale key]"` inside your `.env` file to change the locale.

For example, if you want to have French translations for the authentication emails, configure `DEFAULT_LOCALE="fr"` in your `.env` file.

Supported locales: bg, cs, da, de, el, en, es, et, fi, fr, hr, hu, it, lt, lv, nl, no, pl, pt, ro, sl, sv.

# Enable the authentication mode

Set `ENABLE_AUTHENTICATION=true` inside your `.env` file.
This will enable the authentication block on the `pia` Frontend homepage:
![image](https://github.com/LINCnil/pia-back/assets/24872475/8983f01e-008e-4777-b084-4b3ff64fca06)
 
## Create the first admin account

Enter the rails console with `RAILS_ENV=production bin/rails c`

Launch the command `User.create(email: 'YOUR_EMAIL', password: 'Azeazeaze123-', password_confirmation: 'Azeazeaze123-')` (your password should be at least 12 characters long, with numbers and special characters).

Get your user, add him all roles and unlock him with the **unlock_access!** method:

```
    user = User.last
    user.update(is_technical_admin: true, is_functional_admin: true, is_user: true)
    user.unlock_access!
```


## [OPTIONAL] Enable LDAP mode

The LDAP mode lets your users sign in with their directory (LDAP) credentials. It requires the authentication mode (`ENABLE_AUTHENTICATION=true`, see above).

Set `LDAP_ENABLED=true` inside your `.env` file (`true` or `false`; `1`/`0`, `yes`/`no` and `on`/`off` also work).

Replace the example values of the `production` section of `config/ldap.yml` with those of your directory:

```
production:
  host: [Fill it with the LDAP host]
  port: [Fill it with the LDAP port, usually 636 for simple_tls and 389 for start_tls]
  attribute: [Fill it with the LDAP attribute holding the login, for example uid or cn]
  base: [Fill it with the LDAP base where the users are searched]
  ssl: [simple_tls, start_tls or false]
```

*   `simple_tls` (also `true`) encrypts the connection from the start (LDAPS). `start_tls` upgrades it with StartTLS. Always use one of them: with `false` or no value, the passwords are sent in clear text and a warning is logged.
*   In `development`, the same section reads its values from the Rails credentials instead (`ldap_host`, `ldap_port`, `ldap_attribute`, `ldap_base`, `ldap_ssl`, `ldap_admin_user` and `ldap_admin_user_password`), set using `EDITOR='nano' rails credentials:edit`.

If your directory does not allow anonymous searches, set `LDAP_ADMIN_BIND=true` inside your `.env` file and add the LDAP admin user credentials to the same section of `config/ldap.yml`:

```
  admin_user: [Fill it with the LDAP admin user]
  admin_password: [Fill it with admin user password]
```

Without the admin binding, the users are searched anonymously. If the directory refuses it, the login falls back to the DN `attribute=login,base`, which only works for users located directly under the base.

Restart your `pia-back` rails app.

### TLS certificates

The certificate and the host name of the LDAP server are verified using the system trust store. With a self-signed certificate or a private certificate authority (CA), the login fails with `LDAP TLS certificate verification failed` in the logs. Trust your CA with the `encryption` setting, which replaces `ssl`:

```
production:
  ...
  encryption:
    method: start_tls
    tls_options:
      ca_file: /path/to/ldap-ca.pem
```

`method` is `simple_tls` or `start_tls`. As a last resort, you can disable the verification with `verify_certificates: false` inside `encryption`. Only do it on a network you fully trust: anyone able to intercept the connection could impersonate the directory and capture the passwords. A warning is logged on every connection.

### How the login works

*   The user is searched in the directory using `attribute` under `base`, then authenticated with their own password.
*   The first time a user signs in with LDAP, a local user is created with the LDAP `mail` attribute as email (or the login when there is none). It has the user role only, no administrator role.
*   If the LDAP server refuses the credentials, or if the check fails (connection or TLS error, invalid configuration...), the login falls back to the local email/password authentication, so the local administrator accounts keep working during an LDAP outage. The users created by LDAP only have a random local password: they cannot sign in until the directory is available again.
*   An LDAP user is never linked to an existing local account by email. If the LDAP email already belongs to a local account with another login, the sign-in fails with HTTP 422. To let that user sign in with LDAP, set the login of the existing account to the LDAP login in the rails console:

```
User.find_by!(email: 'alice@example.test').update!(login: 'alice')
```

*   LDAP group checks and LDAP password changes are not supported.

### Upgrading from the previous LDAP mode

| Previous setting (deprecated) | New setting |
| --- | --- |
| `DEVISE_LDAP_LOGGER=true` | `LDAP_ENABLED=true` |
| `DEVISE_LDAP_LOGGER_ADMIN_BIND=true` | `LDAP_ADMIN_BIND=true` |

*   The old variables still work while the new ones are unset or empty, but a deprecation warning is logged at boot.
*   Be careful when you rename them: with the old variables, any non-empty `DEVISE_LDAP_LOGGER` (even `false`) enabled LDAP and any defined `DEVISE_LDAP_LOGGER_ADMIN_BIND` (even empty or `false`) enabled the admin binding. The new variables are real booleans: remove the old lines and set the new ones explicitly.
*   `DEVISE_LDAP_LOGGER` does not control the debug logs anymore.
*   The server certificate is now verified. A self-signed or private-CA certificate that used to work must be trusted explicitly (see "TLS certificates").

### Troubleshooting

The LDAP messages are written in the application logs, which Passenger sends to the web server error log (`/var/log/apache2/error_pia_back.log` with the Apache2 virtual host of this wiki, `/var/log/nginx/error.log` with Nginx).

| Message | Meaning |
| --- | --- |
| `LDAP authentication error, falling back to local authentication: ...` | The LDAP check failed, the reason follows. The local authentication is used instead. |
| `... LDAP TLS certificate verification failed ...` | The server certificate is not trusted. See "TLS certificates". |
| `... LDAP connection failed (...)` | The directory cannot be reached (connection refused, unknown host, timeout...). Check `host`, `port`, `ssl` and the firewall. A hanging directory delays each login by up to 10 seconds. |
| `... LDAP search bind failed ...` | The bind used for the search (admin binding) is refused. Check `admin_user` and `admin_password`. |
| `... LDAP search returned multiple matching users` | `attribute` is not unique under `base`. |
| `LDAP user bind refused (result code ...)` | The directory refused the user (wrong password, locked or disabled account...). |
| `LDAP search did not return the user; using the legacy DN format` | The search found nobody, or anonymous searches are refused. If the login then fails, check `base` and `attribute`, or enable the admin binding. |
| HTTP 422 and `Validation failed: Email has already been taken` | The LDAP email already belongs to a local account. See "How the login works". |




## [OPTIONAL] Single Sign-On (SSO)

*DISCLAIMER: SSO is not yet part of the `master` branch but it's available on the `sso` branch.*

The following information are required to enable SSO mode, make sure you have them all:
- "entity_id (issuer)"
- "sso_service_url (idp_sso_target_url)"
- "idp_cert (idp_cert_fingerprint)"

Set this inside your `.env` file:

```
ENABLE_SSO=true
IDP_ENTITY_ID=[ENTITY ID VALUE]
IDP_SSO_TARGET_URL=[SSO TARGET URL]
IDP_SLO_TARGET_URL=[SSO TARGET URL] (same URL than IDP_SSO_TARGET_URL)
IDP_CERT=[SSO CERTIFICATE VALUE]
SSO_FRONTEND_REDIRECTION=[FRONT END URL]
```

Restart your `pia-back` rails app.
