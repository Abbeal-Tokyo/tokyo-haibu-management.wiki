Authentication is managed through **google provider**.

### Google console
https://console.cloud.google.com/welcome?project=haibu-426705
> You can access to google console with bench-time@abbeal.com. <br/>
> Ask [Laure](mailto:laure.mbaki@abbeal.com) for the password.

### Haibu project, consent screen
An Haibu google project has been set on the google console here:
https://console.cloud.google.com/apis/credentials/consent?project=haibu-426705
* Application is accessible to any user with **email address of domain @abbeal.com**
* User support email: pauline.achard@abbeal.com
> 📝 Support email is the contact displayed on connection screen. It can't be updated. We may need to create a new project on Google Console to update this value

### Haibu client
For development purpose, one client configuration (Haibu test) has been set.
https://console.cloud.google.com/apis/credentials?project=haibu-426705
* Redirect URIs has been defined for localhost and tokyo-haibu-management.vercel.app
>❗ Redirection won't work on app deployed from an other branch than main ! <br/>
>    To make it work, a new redirect URI should be set on google console: **tokyo-haibu-management-git-{_branch name in lower case, "\_" excluded_}-abbeal-tokyo.vercel.app**

> ❗ For local, do not forget to set **google client id and secre**t in your .env.local. <br/>
>  Id and secret can be found on google console