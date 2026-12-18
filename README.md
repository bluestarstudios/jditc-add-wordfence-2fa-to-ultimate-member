# JDITC Add Wordfence 2FA to Ultimate Member

This WordPress plugin adds support for Wordfence Security login methods such as 2FA (second factor authentication) and Passkeys to Ultimate Member login forms. It keeps Ultimate Member in control of the form UX while deferring credential validation to Wordfence’s own login security flow when a second factor is required or a Passkey is used.

You must have both Ultimate Member and Wordfence (or Wordfence Security) installed to use this.

Optional CAPTCHA integration requires Simple CAPTCHA with Cloudflare Turnstile 1.45.1 or later. Password and inline 2FA logins can use a single challenge across both requests and follow the configured outage policy.

A Security panel is added to the Accounts page in Ultimate Member to allow end users to set up their 2FA or Passkeys, if you have enabled them to.

Bug reports and feature requests can be filed at the [GitHub repository](https://github.com/justdave/jditc-add-wordfence-2fa-to-ultimate-member/issues).