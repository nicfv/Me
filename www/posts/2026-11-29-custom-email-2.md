# Gmail Rug-Pull

I used to be able to send emails from my custom domains directly within Gmail as email aliases. I cleverly designed [a procedure](./2024-12-23-custom-email.md) to set up email forwarding to my Gmail which will then allow me to authenticate as that email address. Unfortunately, Gmail has decided that the fun is over for anyone using their features in that way. Now, I get to come up with a new procedure for sending custom emails.

## Zoho Mail

One of my old ideas was using [Zoho Mail](./2024-12-23-custom-email.md#zoho-mail). I created a free account and it was relatively easy to connect a domain and set up a mailbox for it. From what I found, this is an all-in-one mailbox, which includes email sending and receiving. This is nice, but that cuts off my email forwarding service (which Gmail still allows...for now) to my personal Gmail inbox.

However, the real drawback to Zoho Mail is that their free tier allows up to 5 distinct emails but only under one domain. Meaning that I can create <me@nicfv.com> and <other@nicfv.com> but not <me@other.com>. Because I currently pay for 3 domains, I would only be able to choose one of them to send mail from. For the other two, I would leave them set up with email forwarding service.

For Zoho Mail, I had to set up a `TXT` record to verify my domain with Zoho, an `SPF` record, a `DKIM` record, and three custom `MX` records (which is why I lost the email forwarding service.)

## SMTP2Go

Another idea was to only set up the outbound SMTP requirement, by using a free service such as SMTP2Go, which allows up to 1,000 sent emails per month. I created a free account here too and set up one of my custom domains. SMTP2Go's free tier allows unlimited email addresses from up to 5 custom domains, which is five times more than Zoho, and more than I need.

This one only required three `CNAME` records (sender-policy framework, DKIM signing, and HTTPS link tracking) and did not require me to add custom `MX` records, so I was able to leave the email forwarding records on my domain.

| Type | Host | Value |
| ---- | ---- | ----- |
| `CNAME` | `from` | `return.smtp2go.net` |
| `CNAME` | `s######._domainkey` | `dkim.smtp2go.net` |
| `TXT` | `_dmarc` | `v=DMARC1; p=none;` |

In order to actually start sending emails, I had to create an SMTP user account within SMTP2Go which includes a username and password. Then, I installed a desktop email client. Since I'm using Kubuntu, I installed the native Kmail email client. From there, I went into Settings > Configure > Accounts > Sending > Add. It was pretty easy to add SMTP2Go's mail server (`mail.smtp2go.com`) and my SMTP account username and password I just created. Then I selected port `2525` with TLS. Now, I was able to send emails from my custom domain.

However, all emails are still received in my Gmail inbox, which could be a good or bad thing. For one, I don't receive any emails to Kmail client, so a conversation flow would be a little awkward. (Send from one inbox, receive in another.) But on the other hand, I don't like the feeling of being "watched", so at least SMTP2Go would only hear half the conversations that I have using my custom emails only.

## Paid Options

As with most problems, this one can be solved with money. What a disgusting society we live in.

### NameCheap

The most obvious solution would just be to pay NameCheap to host my inboxes directly there. This would make the most sense since this is also where I park and renew my domains. Annoyingly, though, a single mailbox is currently about **$15/yr** and 3 mailboxes (what I would need) is at **$42/yr** ($3.50/mo.)

### Google Workspace

Another obvious solution would be to pay Google for a workspace. This does include custom emails although I'm not sure if I can "bring one over" that I already own, or if I will need to register a new domain with Google Domains. The price is **$7/mo**. Either way, am I seriously considering giving Google money after they rug-pulled a really nice and useful feature away from me?

### ProtonMail

Another option that boasts privacy and security is ProtonMail. This one charges **$5/mo** for a single custom domain or **$13/mo** for 3 custom domains. If I were to pay for this expensive service, I would probably just switch over all my online-office needs (e.g. docs, sheets, etc.) over there since that would come with a whopping 500GB storage. I'm not sure how compatible it is with Google Drive, though, so the initial switchover would be massively painful.

## Raspberry Pi

I also looked into setting up an SMTP server on my Raspberry Pi. Unfortunately, from a bit of research, I learned that major email providers reject mail sent from residential IP ranges, and some internet service providers block outbound port 25, where mail is typically sent. Even if I could get around all this (e.g. with a VPN, probably paid...) I would also be on the hook for TLS, SPF, DKIM, and DMARC updates. It would definitely expose more weaknesses to my home network, and I don't want to invite a hacker in.

## Lazy Option

Another option is... nothing. As in, just *do nothing*. It will suck to not be able to send email as my custom email (as easily) anymore, but I wasn't depending on it for anything. I'll be able to access all of my online accounts without this feature. But, I won't be able to "hide" my Gmail address anymore.

For example, I created the <npm@nicfv.com> alias to reply to support tickets I created on [NPM](https://www.npmjs.com/). Now, I will need to reply with my actual Gmail account. I also had created different aliases for other purposes, such as contacting job recruiters. I didn't want them to have knowledge of my personal Gmail account, but I loved the convenience of using the same inbox for everything.

For those rare, one-off cases where I do absolutely need to send mail as one of my custom domains, I can follow the steps for using SMTP2Go with a desktop email client. It will be very inconvenient, but luckily I will have no email forwarding downtime, since I don't touch those records.

And, as a small silver lining, when I *do* send those emails from SMTP2Go, I don't have that `via gmail.com` banner for my emails anymore!