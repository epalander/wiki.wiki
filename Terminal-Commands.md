# DB
### Change Password
* `docker-compose run web rails c`
* `u = User.find()`
* `u.password = ''`
* `u.password_confirmation = '' `
* `u.save`
