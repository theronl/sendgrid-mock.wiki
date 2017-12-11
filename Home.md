### Things to do for `add-smtp-target` branch

* Add code using the [smtp client node module](https://www.npmjs.com/package/node-smtp-client) to forward received post to the localhost smtp server
  * add sendgrid url alias to point to `sendgrid-mock`
  * Link smtp port from `smtp-sync` to `sendgrid-mock` in [docker smtp](https://github.com/camptocamp/docker_smtp.git)
  * Verify all mail sent through mock shows up in webmail, even when networking is turned off
