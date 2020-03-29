## How to Integrate with Google Authentication

### Create new project in [Google Developer Console](https://console.developers.google.com) or configure existing project
1. Goto:
[Google Developer Console](https://console.developers.google.com)

1. Create/select your project
1. Goto [OAuth consent screen](https://console.developers.google.com/apis/credentials/consent)
    1. Select internal or external
    1. Set `Application name`
    1. Set `Application logo`
    1. Required scope fields in `Scopes for Google APIs` are `email`, `profile`
    1. Set `Authorized domains` redirect from
    1. Save

1. Goto [Credentials](https://console.developers.google.com/apis/credentials)
    1. Click on `+ CREATE CREDENTIALS`
    1. Select `OAuth client ID`
        1. Select `Web application` as `Application type`
        1. Use `Name` you can identify
        1. <a name="redirect_url"></a> Set `Authorized redirect URIs` as _`https://{your-domain}/openidauth/openIdCredentials`_ or _`https://{your-domain}/symfony/web/index.php/openidauth/openIdCredentials`_
        1. Click on create
        1. <a name="client_id_secret"></a> Copy `Client ID` and `Client Secret`
    1. Again click on `+ CREATE CREDENTIALS` within the [`Credentials`](https://console.developers.google.com/apis/credentials) area
    1. Select `API key` option
        1. <a name="api_key"></a> Copy the `API key`
        
### Configure OrangeHRM for Google authentication
Open your OrangeHRM and go through below steps
- Open `Provider List` screen.
<kbd><img src="./google-auth-integration/01.png" /></kbd>

- Add new provider.
<kbd><img src="./google-auth-integration/02.png" /></kbd>

- Select `Google` from the `Type` dropdown.
<kbd><img src="./google-auth-integration/03.png" /></kbd>
- Fill the `Add Provider` form
    1. <div>Name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : It's your preference. This will show at the <code>Alternative Login</code> section in the login screen.<details><summary>e.g.</summary>Here the name is <code>Google</code>.<kbd><img src="./google-auth-integration/04.png" /></kbd></details></div>

    1. Redirect Url &nbsp;&nbsp;&nbsp;&nbsp;  : Enter ridirect URL which is defined in [Google Developer Console](https://console.developers.google.com) in [4.ii.c step](#redirect_url).
    1. Client Id &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Enter `Client ID` value which is copied in [4.ii.e step](#client_id_secret).
    1. Client Secret &nbsp;&nbsp; : Enter `Client Secret` value which is copied in [4.ii.e step](#client_id_secret).
    1. Developer Key :  Enter `API key` which is copied in [4.iv.a step](#api_key).
- Finally, logging into OrangeHRM using Google authentication. Make sure login user already in OrangeHRM and user's username set as email address which will use to logging into OrangeHRM.<kbd><img src="./google-auth-integration/06.png" /></kbd>

   Otherwise the user will get below error. <kbd><img src="./google-auth-integration/05.png" /></kbd>
   