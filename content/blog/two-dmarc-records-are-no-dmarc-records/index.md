---
title: "Two DMARC Records Are No DMARC Records"
date: 2026-10-27
description: "How a phishing email got past my mail server using a well-known company's domain, why one extra DNS record let it through, and what happened when I told the company."
---

I received a phishing email from the domain of a well-known financial software company. It had the usual hallmarks: a fake "a customer has left negative feedback on your services!" alert, a big "Respond Now" button, and a sign-off from the company's "Security team." Spotting the phishing wasn't the hard part. What I wanted to know was how the scammer had managed to send an email from the company's real domain.

## Gray, gray and gray

I run my own email on Amazon SES, with a small web app I built for reading it. The app shows the three authentication results SES records for every message: SPF, DKIM and DMARC. All three were gray for this message. Gray means "no result," which isn't a pass, but it isn't a failure either.

I asked Claude how the message got through. It pulled the raw message out of the S3 bucket where SES stores incoming mail and read the headers. The company never sent this email. The scammer simply typed the company's address into the `From:` header, the same way you can write any return address on an envelope. Beyond that:

- It was sent from a virtual machine on a public cloud provider, not from the company's mail servers.
- The envelope sender was blank (`Return-Path: <>`), the format normally used for bounce messages. With no sender domain, SPF had nothing to check, so SPF came back gray.
- The message had no DKIM signature at all, so DKIM came back gray too.

That alone shouldn't have been enough. Catching exactly this case is DMARC's job. The `From:` domain was the company's, and neither SPF nor DKIM passed for that domain. If the company had a working DMARC policy of `p=reject`, the message should have failed.

## One record too many

Then Claude looked up the company's DMARC record. There wasn't one record. There were two:

```
$ dig +short TXT _dmarc.example.com
"v=DMARC1; p=none;"
"v=DMARC1; p=reject; rua=mailto:...; ruf=mailto:...; fo=1"
```

(I've swapped in `example.com` for the real domain.)

One record says "do nothing" and the other says "reject anything that fails." You might expect receivers to pick the stricter one, but the standard says otherwise. When a domain publishes more than one DMARC record, receivers have to act as if it has no DMARC policy at all. That was in RFC 7489, section 6.6.3. RFC 9989, which replaced RFC 7489 in May of this year, says it even more bluntly in section 4.10: "If multiple DMARC Policy Records are returned for a single target, they are all discarded."

So the company's `p=reject` policy, the one that should have blocked this email, never applies. My mail server did exactly what the spec told it to, and reported `dmarc=none`. That was the third gray badge.

The company's main corporate domain has a single, correct record, so the same forgery from that domain would have failed DMARC. It's only the product domain, the one customers actually expect to get mail from, that has the gap. I assume a leftover `p=none` record was never cleaned up when someone added the real policy. Scammers look for gaps like this one.

## Fixing my own mailbox first

I couldn't fix the company's DNS, but I could fix my own app, so I did that next.

Claude pointed out that the right rule isn't "DMARC failed." It checked the 69 messages I'd received in the previous two days. Three had failed DMARC, and all three were legitimate: a church sending through Google Workspace, and two WordPress alerts sent through a hosting company. Each of them passed SPF or DKIM, just not for the domain in the `From:` header. A forgery passes neither. Since 2024, Gmail and Yahoo have required SPF or DKIM from every sender, so real mail with neither is rare.

So now any new message that passes neither SPF nor DKIM goes straight to a new Spam folder, unread, with no push notification on my phone. That check runs before my own filing rules, because those rules match on the `From:` address, which is exactly what a forgery fakes. Without that, a rule that files the company's mail into a "Bills" folder would have rescued the phishing email from Spam.

While we were in there, we fixed two smaller things. The phishing email had no `Date` header, so my app had been showing it as sent on December 31 of the year 1. Messages without a date now show the time they arrived. I also added "mark sender as spam," "mark sender's domain as spam" and "mark anything to this recipient as spam" to the message menu. That last change made the menu wide enough to get clipped by its pane, which took one more round to fix.

## Telling the company

Then I decided to let the company know. I wrote to their security team and kept it short. I included the `dig` output showing both records, pointed them to the RFC section that explains why two records cancel each other out, and gave the details of the phishing email as proof that the gap was being exploited. The fix is to delete one TXT record.

They did get back to me, with a canned response. It opened a fraud case and offered to help me if I'd been taken in by a tech-support scammer, and asked for anything I knew about the "unauthorized third party company" I'd dealt with.

I replied to clarify that I hadn't fallen for the phishing attempt, hadn't interacted with anyone, and was just trying to help them out. Since they'd asked, I also included everything I had on the sender: the headers, the sending IP address, and the (defanged) phishing links.

The reply to that was even more canned and had nothing to do with what I'd said. It advised me to run a virus scan and explained how their support staff share screens. It even quoted a different case number from the one I'd referenced. Its main tip for spotting phishing was to hover over the `From:` address and make sure it ends with the company's domain. That is precisely the check this email passes, and precisely the thing DMARC exists to protect.

None of this is really the support staff's fault. A team that helps customers who have been scammed can't change DNS records, and probably doesn't know what a DMARC record is. A report like mine needs to reach whoever runs the company's email security, and nothing in that process got it there.

The company's DMARC records are still misconfigured. Well, I tried!

## Check your own domain

If you own a domain, this takes ten seconds:

```
dig +short TXT _dmarc.yourdomain.com
```

It should return exactly one record. If it returns two, you don't have the policy you think you have.

*An expanded version of a post I [originally shared on LinkedIn](https://www.linkedin.com/posts/benosborne_i-received-a-phishing-email-from-the-domain-activity-7520955411974438912-j7wD).*
