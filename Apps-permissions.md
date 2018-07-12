You need special permissions to push to our apps server.

## Where is the server?
If you're accessing it through your desktop utility, the address is `smb://legacydocroot.globe.com/web/bgapps/html/`.

If you're accessing it through ssh, `cd /web/bgapps/html`

## I'm a new user
If you're a new employee or just have never pushed to apps before, you'll need access to the server. To do this, [open up a ticket in Jira](http://jira.boston.com/secure/Dashboard.jspa) as an OPS project and request to be added to the html group.

If you're a new employee, you'll need an ssh login. This will also be a [JIRA ticket](http://jira.boston.com/secure/Dashboard.jspa) for OPS. Your ssh address is usually `username@shell.boston.com`.

## I'm having an issue when running `gulp prod`
If you're running into an issue when running `gulp prod`, it could be one of the following:
* Check to confirm you're on Globe WiFi or the VPN.
* The folder you're trying to push to doesn’t exist yet on the server. This can be fixed by going into the shell and `mkdir`.
* The folder you're trying to push to is already owned by someone else. This can be fixed by opening a [JIRA ticket](http://jira.boston.com/secure/Dashboard.jspa).

## Other issues
Either [open another ticket on JIRA](http://jira.boston.com/secure/Dashboard.jspa) for OPS or ping someone from OPS on Slack.