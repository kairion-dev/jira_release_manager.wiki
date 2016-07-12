# Get Started #

```bash
git clone https://github.com/kairion-dev/jira_release_manager.git
npm install
npm test
```

Please consider also that your commit messages and tickets must have a proper format in order to work with JRM. Read more about this [here](https://github.com/kairion-dev/jira_release_manager/wiki/Jira-Git-Prerequisites).

## Set up OAuth

1. Generate a key
   * `openssl genrsa -out ~/.ssh/jira_rsa 2048`
   * `openssl rsa -in ~/.ssh/jira_rsa -pubout > ~/.ssh/jira_rsa.pub`
2. Setup Application in Jira (Preferences > Add-ons > Select Application Links /plugins/servlet/applinks/listApplicationLinks)
   * Enable input link
   * Consumer Name: Jira Release Manager
   * Consumer key: Create one
   * Public: Use public key from created key
3. Add consumer key to config
4. Call `node oauth.js`. Get oauth verifier from the callback url
5. Add access key to config
