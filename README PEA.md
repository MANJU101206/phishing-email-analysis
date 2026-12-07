# Project 03: Phishing Email Analysis

Analysis of five sample emails (three phishing, two genuine) with annotated warning signs, a checklist, a safe reporting process and a one-page staff awareness guide.

> **Note:** All emails, names and domains below are fictional and created for training. Domains use the reserved `.example` ending so none of them can be real sites.

## Contents

- [1. Summary of the five emails](#1-summary-of-the-five-emails)
- [2. Email analysis (annotated)](#2-email-analysis-annotated)
- [3. Checklist of warning signs](#3-checklist-of-warning-signs)
- [4. Safe reporting process](#4-safe-reporting-process)
- [5. One-page staff awareness guide](#5-one-page-staff-awareness-guide)
- [6. Reflection](#6-reflection)
- [7. References](#7-references)

---

## 1. Summary of the five emails

| # | Subject | Type | Main trick |
|---|---|---|---|
| 1 | Your password expires in 24 hours | **Phishing** | Fake login page, urgency, lookalike domain |
| 2 | Invoice 40817 overdue | **Phishing** | Unexpected attachment, pressure, generic greeting |
| 3 | Planned maintenance this Saturday | **Genuine** | Looks like an IT notice, and is real |
| 4 | Quick favour, are you at your desk? | **Phishing** | CEO impersonation, gift card request |
| 5 | Your laptop delivery is scheduled | **Genuine** | Expected, links to a known site, no pressure |

Two of the five are genuine on purpose. Spotting what a genuine email *looks like* matters as much as spotting phishing, otherwise staff learn to distrust everything.

---

## 2. Email analysis (annotated)

Numbered markers ①②③ in each email match the annotation table below it. In a screenshot version, these would be the red callouts.

### Email 1: Password expiry notice

```
From:     ① IT Support <it-support@northwind-helpdesk.example>
To:       all-staff@northwind.example
Date:     Mon 08:02
Subject:  ② URGENT: Your password expires in 24 hours

③ Dear User,

Your Northwind password will expire in 24 hours. ④ Failure to
update it will lock your account permanently.

⑤ Click here to keep your password: https://northwind-login.example/update

IT Support Team
```

| Marker | Warning sign | Why it matters |
|---|---|---|
| ① | Sender domain is `northwind-helpdesk.example`, not the real `northwind.example` | A lookalike domain made to appear official |
| ② | Urgent subject with a 24-hour deadline | Pressure stops people thinking |
| ③ | Generic greeting ("Dear User") | Real IT knows your name |
| ④ | Threat of permanent lockout | Fear is a common manipulation tactic |
| ⑤ | Link text is vague and the URL goes to a different domain (`northwind-login.example`) | Hovering reveals the real destination; this would be a credential-harvesting page |

**Verdict: Phishing.** Do not click. Report it. If unsure whether your password really needs changing, go to the company portal by typing the address yourself.

---

### Email 2: Overdue invoice

```
From:     ① Accounts <billing@supplier-payments.example>
To:       finance@northwind.example
Date:     Tue 16:47
Subject:  Invoice 40817 overdue - final notice

② Hello,

③ Please see the attached invoice. Payment is overdue and legal
action will begin if not settled today.

Attachment: ④ Invoice_40817.html.zip

⑤ Regards, Accounts
```

| Marker | Warning sign | Why it matters |
|---|---|---|
| ① | Unknown sender and generic "Accounts" name | You have no record of this supplier |
| ② | Vague greeting with no company details | Mass-mailed template |
| ③ | Threat of legal action and "today" deadline | Pressure to act before checking |
| ④ | `.html.zip` attachment | Archives and HTML files are common malware or fake login page delivery methods |
| ⑤ | No signature, phone number or invoice details in the body | A real supplier would include contact details |

**Verdict: Phishing.** Do not open the attachment. Check with the finance team whether this supplier exists, using contact details you already have.

---

### Email 3: Maintenance notice (genuine)

```
From:     IT Service Desk <servicedesk@northwind.example>
To:       all-staff@northwind.example
Date:     Wed 10:15
Subject:  ① Planned maintenance this Saturday 22:00-02:00

Hi all,

The file server will be offline this Saturday from 22:00 to 02:00
for planned updates. ② Please save your work before leaving on Friday.

③ Details are on the intranet under IT > Notices. No action is
needed on your part.

Thanks,
IT Service Desk
ext. 4400  ④
```

| Marker | Sign that it is genuine | Why it matters |
|---|---|---|
| ① | Specific, calm subject with exact times | No pressure or threats |
| ② | The only ask is a normal precaution | Nothing you must click or enter |
| ③ | Points to the intranet instead of linking to a login page | You can verify it independently |
| ④ | Internal extension that matches the staff directory | Contact details you can check |

**Verdict: Genuine.** The sender domain matches, there is no link or attachment, and no credentials are requested. If still unsure, confirm via the intranet or the help desk extension.

---

### Email 4: CEO impersonation

```
From:     ① "Sarah Collins (CEO)" <sarah.collins.ceo@mail-box.example>
Reply-To: ② s.collins.private@mail-box.example
To:       accounts-assistant@northwind.example
Date:     Thu 09:31
Subject:  Quick favour, are you at your desk?

I'm in a meeting and can't talk. ③ I need you to buy 5 gift cards
(£100 each) for a client. ④ Keep this between us for now.
Send me the codes here as soon as you have them. ⑤ Sent from my iPhone
```

| Marker | Warning sign | Why it matters |
|---|---|---|
| ① | Real name in the display name, but a free webmail address | Display names are easy to fake; always check the actual address |
| ② | Reply-To is a different address from the sender | Replies go straight to the attacker |
| ③ | Request for gift cards or unusual payments | Classic business email compromise (BEC) |
| ④ | Secrecy ("keep this between us") | Stops you from verifying with colleagues |
| ⑤ | "Sent from my iPhone" with no signature | Used to excuse short, odd wording |

**Verdict: Phishing (CEO fraud).** Do not reply. Verify by phone or chat using a known number, then report.

---

### Email 5: Laptop delivery (genuine)

```
From:     Northwind Procurement <procurement@northwind.example>
To:       j.smith@northwind.example
Date:     Fri 11:20
Subject:  ① Your laptop delivery: scheduled for Monday

Hi Jamie,  ②

Your replacement laptop (ref PR-2291), which you requested last
week, will be delivered to your desk on Monday. ③ You can track
it on the intranet or by replying to this email.

No action is needed. ④ If this isn't what you ordered, contact
Procurement on ext. 4120.
```

| Marker | Sign that it is genuine | Why it matters |
|---|---|---|
| ① | Matches something you requested | Expected messages are lower risk |
| ② | Addresses you by name and gives a reference you recognise | Specific, accurate details |
| ③ | Tracking is via the intranet, or you reply to the same address | No unfamiliar login page |
| ④ | Gives a way to check using an internal extension | Easy independent verification |

**Verdict: Genuine.** It is expected, specific, calm and verifiable. Even so, if you did not order a laptop, confirm with Procurement before acting.

---

## 3. Checklist of warning signs

Use this on any message that asks you to do something. **One red flag is enough to pause.**

### Sender
- [ ] The sender's actual address (not just the display name) matches the organisation
- [ ] The domain has no small spelling changes (e.g. `northwlnd`, `-helpdesk`, `-login`)
- [ ] The Reply-To address matches the sender
- [ ] You expected this message or know this sender

### Content
- [ ] No urgent deadline or threat (lockout, legal action, penalties)
- [ ] It greets you by name rather than "Dear User" or "Customer"
- [ ] No requests for passwords, codes, payments or gift cards
- [ ] No request to keep it secret or avoid checking with others
- [ ] Spelling, tone and formatting match normal messages from this sender

### Links and attachments
- [ ] Hovering over the link shows a domain you recognise
- [ ] The link goes where the text says it does
- [ ] Attachments are expected and a safe type (be wary of `.zip`, `.html`, `.exe`, `.js`, and macro-enabled Office files)
- [ ] You can reach the same information by typing the website address or using a bookmark

### If any box is unticked
**Stop, do not click, and verify through a separate channel** (a known phone number, the intranet or in person).

---

## 4. Safe reporting process

Reporting must be quick, simple and free of blame. People who click are far more likely to report if they know they will not be punished.

### Flow

```
Suspicious email received
        |
        v
Don't click, don't open attachments, don't reply
        |
        v
Use the "Report Phishing" button (or forward as an attachment to
phishing@northwind.example)
        |
        v
Delete the email (after reporting)
        |
        v
Security team reviews within 1 working day and
tells you the result
```

### Steps for staff

1. **Stop.** Do not click links, open attachments or reply.
2. **Report.** Use the "Report Phishing" button in your mail client. If none, forward the email **as an attachment** to `phishing@northwind.example` (as an attachment keeps the headers needed for investigation).
3. **Delete.** Remove it from your inbox once reported.
4. **Tell IT straight away if you already clicked or entered details.** Call the help desk on ext. 4400. Do not wait.

### If you clicked or entered a password

| Do immediately | Why |
|---|---|
| Call the help desk | Fast action limits damage |
| Disconnect from the network if you opened an attachment | Stops malware spreading |
| Change your password from a different, trusted device | The old one may be stolen |
| Note what you clicked and when | Helps the investigation |

### For the security team

1. Acknowledge the report within 1 working day.
2. Check the sender, links and attachments in a safe environment.
3. Block the sender and domain, and remove the email from other inboxes.
4. Reset credentials and check logs if anyone interacted with it.
5. Feed back to the reporter, and share a short alert with staff if the campaign is active.

---

## 5. One-page staff awareness guide

### Spot It. Stop It. Report It.

**Phishing emails try to rush you into clicking, opening or paying. Slow down and check.**

#### 5 quick checks
1. **Who is it really from?** Look at the actual email address, not just the name.
2. **Is it pushing me?** Urgent, threatening or secret requests are red flags.
3. **Where does the link go?** Hover before you click. Does the address look right?
4. **Was I expecting this?** Unexpected attachments and invoices need checking.
5. **What is it asking for?** Passwords, codes, payments and gift cards are never requested by email by real IT or management.

#### Common tricks

| Trick | Example |
|---|---|
| Fake IT notice | "Your password expires in 24 hours, click here" |
| Fake invoice | Overdue payment with a zip or HTML attachment |
| Boss impersonation | "Are you at your desk? Buy gift cards." |
| Fake delivery or prize | "Your parcel is held, pay a small fee" |

#### Genuine emails look like this
Calm, specific, expected, and they give you another way to check (intranet, extension, known contact).

#### If something looks wrong
- **Don't** click, open, reply or forward to colleagues.
- **Do** press **Report Phishing**, or forward as an attachment to `phishing@northwind.example`.
- **Do** call the help desk (ext. 4400) if you already clicked. You won't be blamed.

#### Remember
- If in doubt, **check a different way** (phone, chat, intranet).
- **No one at Northwind will ever ask for your password.**
- Reporting early protects everyone.

---

## 6. Reflection

The three phishing emails use the same small set of tricks: **pretending to be someone trusted, creating urgency and asking for an action that is hard to undo**. The genuine emails are the opposite, being calm, specific, expected and easy to verify independently.

Technical filters catch many attacks, but some always get through, so the last line of defence is a person who stops and checks. Making reporting simple and blame-free is what turns staff from a weak point into an early warning system.

---

## 7. References

- NCSC (UK), *Phishing: spot and report scam emails, texts, websites and calls*
- CISA, *Avoiding Social Engineering and Phishing Attacks*
- Anti-Phishing Working Group (APWG), phishing trends reports
