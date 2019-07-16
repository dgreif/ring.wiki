Ring allows users to turn on Two-Factor Auth (2fa) for additional security.  With 2fa enabled, you are no longer able to authenticate with _just_ your email and password.  For automation purposes (like `homebridge-ring` and `ring-client-api`) we need a special `refreshToken` that can be used long-term with 2fa turned on.  A `refreshToken` does not expire and allows us to bypass email/password/2fa altogether.  To get a `refreshToken`, run one of the following commands on any computer with `node` installed:

#### If you have `homebridge-ring` installed globally

* Simply run `ring-auth-cli` from a terminal.  It should be available globally via your npm bin directory.

#### If you _do not_ have `homebridge-ring` installed globally

* `npm i -g npx` - this install `npx` which is useful for running node packages without permanently installing them
* `npx -p ring-client-api ring-auth-cli`

After entering your information, you will see a `refreshToken` in the output.  Copy the token and open up your config file for homebridge or whatever platform is using `ring-client-api`.  Remove your `email` and `password` values as these will no longer be used, and add `"refreshToken": "TOKEN FROM COMMAND ABOVE"`.  Restart your home automation app (homebridge, etc.) and Ring should authenticate successfully.

**Note:** Your `refreshToken` is just as valuable as an email/password so treat it with the same care you would a password. It can also be used for accounts that _do not_ have 2fa enabled if you don't want your email/password in plain text in a config file.