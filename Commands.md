Dictionary
##########
When changes are made to the dictionary it's required to rebuild the dictionary table for Radium to use in the attribute editor.

Rebuild command:
`php artisan db:seed --class=DictionarySeeder`

Initial Operator
################
On a fresh install of Radium there is no default administrator account automatically seeded for you to login with. It is advised to seed the initial operator account, login, and update the operator profile.

Seed command:
`php artisan db:seed --class=OperatorSeeder`

Default username: admin@radium.radium

Default password: radium