### What is MailGun?
MailGun is an email api used by PiggyAuth to send and validate emails.

### Setup
To setup MailGun, you will need to download two files [here](https://github.com/MCPEPIG/PiggyAuth-MailGunFiles). Place these files in your bins folder. Then you have to register and add a domain to your account. You can find information to setup your domain [here.](https://documentation.mailgun.com/user_manual.html) After this has been done, head over to your [dashboard](https://app.mailgun.com/app/dashboard) and get your api and public api keys. Input your domain that you have added and everything should be working fine. Keep in mind, your domain must be in the `Active` state to be working.

```
 mailgun:
    api: YOUR_KEY
    public-api: YOUR_PUBLIC_KEY
    domain: YOUR_DOMAIN
    from: PiggyAuth <postmaster@YOUR_DOMAIN>
```

### FAQ

*Q:* Is MailGun's service free? <br>
*A:* You can send up to 10,000 emails per month for free. If you wish to send more, you will need to buy a plan.