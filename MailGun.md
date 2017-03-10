# MailGun
PiggyAuth uses MailGun's API to send emails. <br>
To setup MailGun, you will have to register and add a domain to your account. You can find information to setup your domain [here](https://documentation.mailgun.com/user_manual.html). After this has been done, head over to your control panel and get your api and public api keys. Once you have got that, everything should be straightforward.

```
 mailgun:
    api: YOUR_KEY
    public-api: YOUR_PUBLIC_KEY
    domain: YOUR_DOMAIN
    from: PiggyAuth <postmaster@YOUR_DOMAIN>
```

# FAQ

*Q:* Is MailGun's service free? <br>
*A:* You can send up to 10,000 emails per month for free. If you wish to send more, you will need to buy a plan.