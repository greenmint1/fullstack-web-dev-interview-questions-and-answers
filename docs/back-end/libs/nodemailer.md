# Nodemailer Interview Questions and Answers

_Last updated: December 9, 2026_

150 Nodemailer interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Nodemailer 9.x, the latest release at the time of writing, and show the SMTP, OAuth2, DKIM and Amazon SES transports. Code examples use ES modules and the `@aws-sdk/client-sesv2` package for SES.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Nodemailer?](#1-what-is-nodemailer)
- [2: How do you install Nodemailer?](#2-how-do-you-install-nodemailer)
- [3: What does a transport mean in Nodemailer?](#3-what-does-a-transport-mean-in-nodemailer)
- [4: How do you create a transporter for an SMTP server?](#4-how-do-you-create-a-transporter-for-an-smtp-server)
- [5: What is the minimum you need to send an email with sendMail?](#5-what-is-the-minimum-you-need-to-send-an-email-with-sendmail)
- [6: What does sendMail return?](#6-what-does-sendmail-return)
- [7: What is the envelope in the sendMail result?](#7-what-is-the-envelope-in-the-sendmail-result)
- [8: What is info.messageId?](#8-what-is-infomessageid)
- [9: What is the difference between the text and html fields?](#9-what-is-the-difference-between-the-text-and-html-fields)
- [10: How do you send an HTML email?](#10-how-do-you-send-an-html-email)
- [11: How do you send one email to several recipients?](#11-how-do-you-send-one-email-to-several-recipients)
- [12: What are cc and bcc?](#12-what-are-cc-and-bcc)
- [13: What is replyTo used for?](#13-what-is-replyto-used-for)
- [14: How do you set a display name for the sender?](#14-how-do-you-set-a-display-name-for-the-sender)
- [15: How do you attach a file to an email?](#15-how-do-you-attach-a-file-to-an-email)
- [16: What is the difference between path and content in an attachment?](#16-what-is-the-difference-between-path-and-content-in-an-attachment)
- [17: How do you embed an image in the HTML body?](#17-how-do-you-embed-an-image-in-the-html-body)
- [18: What does SMTP stand for, and what is it used for?](#18-what-does-smtp-stand-for-and-what-is-it-used-for)
- [19: What do the host and port options do?](#19-what-do-the-host-and-port-options-do)
- [20: What does the secure option mean?](#20-what-does-the-secure-option-mean)
- [21: What does STARTTLS mean?](#21-what-does-starttls-mean)
- [22: What is the auth option used for?](#22-what-is-the-auth-option-used-for)
- [23: What does transporter.verify() do?](#23-what-does-transporterverify-do)
- [24: How do you close a transporter?](#24-how-do-you-close-a-transporter)
- [25: Why would you put secrets in environment variables instead of code?](#25-why-would-you-put-secrets-in-environment-variables-instead-of-code)
- [26: What is Ethereal?](#26-what-is-ethereal)
- [27: How do you create a test account with Ethereal?](#27-how-do-you-create-a-test-account-with-ethereal)
- [28: How do you get a preview URL for a test email?](#28-how-do-you-get-a-preview-url-for-a-test-email)
- [29: What is the JSON transport?](#29-what-is-the-json-transport)
- [30: What is the stream transport?](#30-what-is-the-stream-transport)
- [31: What is the sendmail transport?](#31-what-is-the-sendmail-transport)
- [32: Why should you never hardcode SMTP passwords in source code?](#32-why-should-you-never-hardcode-smtp-passwords-in-source-code)
- [33: How do you set a custom header?](#33-how-do-you-set-a-custom-header)
- [34: What does the priority option do?](#34-what-does-the-priority-option-do)
- [35: Does Nodemailer set the Date header for you?](#35-does-nodemailer-set-the-date-header-for-you)
- [36: What is multipart/mixed?](#36-what-is-multipartmixed)
- [37: What does Nodemailer guess from the filename of an attachment?](#37-what-does-nodemailer-guess-from-the-filename-of-an-attachment)
- [38: What is the callback style of sendMail?](#38-what-is-the-callback-style-of-sendmail)
- [39: How do you handle a sendMail error?](#39-how-do-you-handle-a-sendmail-error)
- [40: What is the most common reason a sender address is rejected?](#40-what-is-the-most-common-reason-a-sender-address-is-rejected)
- [41: What is a Message-ID?](#41-what-is-a-message-id)
- [42: What does the accepted and rejected information in the result mean?](#42-what-does-the-accepted-and-rejected-information-in-the-result-mean)
- [43: What are some alternatives to SMTP in Nodemailer?](#43-what-are-some-alternatives-to-smtp-in-nodemailer)
- [44: What is the difference between to and bcc for privacy?](#44-what-is-the-difference-between-to-and-bcc-for-privacy)
- [45: Why is the plain text part of an email still useful?](#45-why-is-the-plain-text-part-of-an-email-still-useful)
- [46: How does Nodemailer pick the message encoding?](#46-how-does-nodemailer-pick-the-message-encoding)
- [47: How can you send an email without a real mail server during development?](#47-how-can-you-send-an-email-without-a-real-mail-server-during-development)
- [48: What does a successful sendMail call guarantee?](#48-what-does-a-successful-sendmail-call-guarantee)
- [49: What is the license of Nodemailer?](#49-what-is-the-license-of-nodemailer)
- [50: How do you test code that sends email without sending real mail?](#50-how-do-you-test-code-that-sends-email-without-sending-real-mail)

### Moderate Questions (51-100)

- [51: How do you send mail through Gmail with Nodemailer?](#51-how-do-you-send-mail-through-gmail-with-nodemailer)
- [52: What is pooling, and how do you turn it on?](#52-what-is-pooling-and-how-do-you-turn-it-on)
- [53: What do maxConnections and maxMessages control?](#53-what-do-maxconnections-and-maxmessages-control)
- [54: How do rateDelta and rateLimit work?](#54-how-do-ratedelta-and-ratelimit-work)
- [55: What is the difference between pooling and creating a new transporter for each send?](#55-what-is-the-difference-between-pooling-and-creating-a-new-transporter-for-each-send)
- [56: What timeouts does the SMTP transport have?](#56-what-timeouts-does-the-smtp-transport-have)
- [57: What does requireTLS do?](#57-what-does-requiretls-do)
- [58: How do you set custom TLS options?](#58-how-do-you-set-custom-tls-options)
- [59: What does the tls.servername option do?](#59-what-does-the-tlsservername-option-do)
- [60: How do you use OAuth2 with Nodemailer?](#60-how-do-you-use-oauth2-with-nodemailer)
- [61: Why would you pass an accessToken and expires value with OAuth2?](#61-why-would-you-pass-an-accesstoken-and-expires-value-with-oauth2)
- [62: How do you know when Nodemailer gets a new OAuth2 access token?](#62-how-do-you-know-when-nodemailer-gets-a-new-oauth2-access-token)
- [63: How do you sign an email with DKIM in Nodemailer?](#63-how-do-you-sign-an-email-with-dkim-in-nodemailer)
- [64: What is a DKIM selector?](#64-what-is-a-dkim-selector)
- [65: How does SPF relate to DKIM in Nodemailer?](#65-how-does-spf-relate-to-dkim-in-nodemailer)
- [66: What is DMARC, and how does it fit with Nodemailer?](#66-what-is-dmarc-and-how-does-it-fit-with-nodemailer)
- [67: How do you use the SES transport in Nodemailer 9?](#67-how-do-you-use-the-ses-transport-in-nodemailer-9)
- [68: Why does the SES transport need the AWS SDK as a separate install?](#68-why-does-the-ses-transport-need-the-aws-sdk-as-a-separate-install)
- [69: What changed in the SES configuration between Nodemailer 6 and Nodemailer 7?](#69-what-changed-in-the-ses-configuration-between-nodemailer-6-and-nodemailer-7)
- [70: How do you pass SES-specific options for one message?](#70-how-do-you-pass-ses-specific-options-for-one-message)
- [71: What do the envelope and messageId values look like for an SES send?](#71-what-do-the-envelope-and-messageid-values-look-like-for-an-ses-send)
- [72: How do you verify an SES transport?](#72-how-do-you-verify-an-ses-transport)
- [73: Which IAM permission does the SES transport need?](#73-which-iam-permission-does-the-ses-transport-need)
- [74: How do you read a file attachment from a URL?](#74-how-do-you-read-a-file-attachment-from-a-url)
- [75: How do you attach a stream?](#75-how-do-you-attach-a-stream)
- [76: What does the icalEvent option do?](#76-what-does-the-icalevent-option-do)
- [77: How do you set a custom Message-ID?](#77-how-do-you-set-a-custom-message-id)
- [78: How do you add List-Unsubscribe headers?](#78-how-do-you-add-list-unsubscribe-headers)
- [79: What does the envelope option do in sendMail?](#79-what-does-the-envelope-option-do-in-sendmail)
- [80: How do you use AbortSignal to stop a send that takes too long?](#80-how-do-you-use-abortsignal-to-stop-a-send-that-takes-too-long)
- [81: How do you turn on SMTP logs for debugging?](#81-how-do-you-turn-on-smtp-logs-for-debugging)
- [82: How do you use a custom logger?](#82-how-do-you-use-a-custom-logger)
- [83: What does the EAUTH error code mean?](#83-what-does-the-eauth-error-code-mean)
- [84: What does ECONNECTION or ETIMEDOUT usually mean?](#84-what-does-econnection-or-etimedout-usually-mean)
- [85: How do you tell a temporary SMTP error from a permanent one?](#85-how-do-you-tell-a-temporary-smtp-error-from-a-permanent-one)
- [86: How would you retry failed sends?](#86-how-would-you-retry-failed-sends)
- [87: Why should you call verify() at startup?](#87-why-should-you-call-verify-at-startup)
- [88: How do you send one message to a large list of recipients?](#88-how-do-you-send-one-message-to-a-large-list-of-recipients)
- [89: How do you use Nodemailer in an Express route?](#89-how-do-you-use-nodemailer-in-an-express-route)
- [90: How do you send emails through a job queue such as BullMQ?](#90-how-do-you-send-emails-through-a-job-queue-such-as-bullmq)
- [91: Why close a pooled transporter when the app shuts down?](#91-why-close-a-pooled-transporter-when-the-app-shuts-down)
- [92: How do you use a local mail catcher during development?](#92-how-do-you-use-a-local-mail-catcher-during-development)
- [93: How do you choose transport settings from environment variables?](#93-how-do-you-choose-transport-settings-from-environment-variables)
- [94: How do you test code that uses sendMail without a mail server?](#94-how-do-you-test-code-that-uses-sendmail-without-a-mail-server)
- [95: What does a rejected recipient look like in the info object?](#95-what-does-a-rejected-recipient-look-like-in-the-info-object)
- [96: How do you check the result of a send in the logs?](#96-how-do-you-check-the-result-of-a-send-in-the-logs)
- [97: How do you run a local SMTP server for tests in a CI job?](#97-how-do-you-run-a-local-smtp-server-for-tests-in-a-ci-job)
- [98: How do you set the TLS server name when you connect by IP address?](#98-how-do-you-set-the-tls-server-name-when-you-connect-by-ip-address)
- [99: How do you keep test and staging systems from emailing real users?](#99-how-do-you-keep-test-and-staging-systems-from-emailing-real-users)
- [100: How do you handle an HTML email with images from a remote host?](#100-how-do-you-handle-an-html-email-with-images-from-a-remote-host)

### Advanced Questions (101-150)

- [101: How does Nodemailer build a MIME message?](#101-how-does-nodemailer-build-a-mime-message)
- [102: How does the builder choose between multipart/alternative and multipart/mixed?](#102-how-does-the-builder-choose-between-multipartalternative-and-multipartmixed)
- [103: How do pooling and rate limiting interact?](#103-how-do-pooling-and-rate-limiting-interact)
- [104: Why can a large attachment cause problems in SMTP mode?](#104-why-can-a-large-attachment-cause-problems-in-smtp-mode)
- [105: How does the SES transport handle memory for large messages?](#105-how-does-the-ses-transport-handle-memory-for-large-messages)
- [106: Why does the SES transport not limit the send rate by itself?](#106-why-does-the-ses-transport-not-limit-the-send-rate-by-itself)
- [107: How do you handle SES throttling errors?](#107-how-do-you-handle-ses-throttling-errors)
- [108: How do you scope IAM permissions for SES sending?](#108-how-do-you-scope-iam-permissions-for-ses-sending)
- [109: What is a configuration set in SES, and why pass it with the ses option?](#109-what-is-a-configuration-set-in-ses-and-why-pass-it-with-the-ses-option)
- [110: How do you handle SES bounces and complaints?](#110-how-do-you-handle-ses-bounces-and-complaints)
- [111: What are the risks of putting user input into the html field?](#111-what-are-the-risks-of-putting-user-input-into-the-html-field)
- [112: How does email header injection work, and how do you prevent it?](#112-how-does-email-header-injection-work-and-how-do-you-prevent-it)
- [113: What do disableFileAccess and disableUrlAccess protect against?](#113-what-do-disablefileaccess-and-disableurlaccess-protect-against)
- [114: What changed about remote URL fetches in Nodemailer 9?](#114-what-changed-about-remote-url-fetches-in-nodemailer-9)
- [115: How do SPF, DKIM and DMARC work together?](#115-how-do-spf-dkim-and-dmarc-work-together)
- [116: How do you rotate a DKIM key without losing mail?](#116-how-do-you-rotate-a-dkim-key-without-losing-mail)
- [117: Why does Nodemailer leave the Date and Message-ID headers out of the DKIM signature when SES is used?](#117-why-does-nodemailer-leave-the-date-and-message-id-headers-out-of-the-dkim-signature-when-ses-is-used)
- [118: How does Nodemailer format the From address for SES?](#118-how-does-nodemailer-format-the-from-address-for-ses)
- [119: How do you choose between the SES transport and the SMTP transport?](#119-how-do-you-choose-between-the-ses-transport-and-the-smtp-transport)
- [120: What does verify() on the SES transport tell you, and what does it not tell you?](#120-what-does-verify-on-the-ses-transport-tell-you-and-what-does-it-not-tell-you)
- [121: How do you design a retry policy for temporary email failures?](#121-how-do-you-design-a-retry-policy-for-temporary-email-failures)
- [122: What is greylisting, and how does it affect retries?](#122-what-is-greylisting-and-how-does-it-affect-retries)
- [123: How do you prevent duplicate emails when a send is retried?](#123-how-do-you-prevent-duplicate-emails-when-a-send-is-retried)
- [124: Why can a timeout produce a duplicate email?](#124-why-can-a-timeout-produce-a-duplicate-email)
- [125: How do you handle partial failure in a multi-recipient send?](#125-how-do-you-handle-partial-failure-in-a-multi-recipient-send)
- [126: What are the risks of sending from a shared SMTP account?](#126-what-are-the-risks-of-sending-from-a-shared-smtp-account)
- [127: How do you keep an open relay from being used by others?](#127-how-do-you-keep-an-open-relay-from-being-used-by-others)
- [128: How do you share one transporter safely across requests?](#128-how-do-you-share-one-transporter-safely-across-requests)
- [129: How would you make transporter creation testable?](#129-how-would-you-make-transporter-creation-testable)
- [130: How do you monitor email delivery in production?](#130-how-do-you-monitor-email-delivery-in-production)
- [131: How does a higher TLS minimum version affect compatibility?](#131-how-does-a-higher-tls-minimum-version-affect-compatibility)
- [132: How do you connect to an internal SMTP server with a private certificate authority?](#132-how-do-you-connect-to-an-internal-smtp-server-with-a-private-certificate-authority)
- [133: What is socketCloseTimeout?](#133-what-is-socketclosetimeout)
- [134: How do you cancel a send that is already in progress?](#134-how-do-you-cancel-a-send-that-is-already-in-progress)
- [135: How would you design the email module of a large app?](#135-how-would-you-design-the-email-module-of-a-large-app)
- [136: How do you write a custom transport for Nodemailer?](#136-how-do-you-write-a-custom-transport-for-nodemailer)
- [137: How does Nodemailer compare to a provider SDK such as the SendGrid or Postmark client?](#137-how-does-nodemailer-compare-to-a-provider-sdk-such-as-the-sendgrid-or-postmark-client)
- [138: What do you check first when password reset emails arrive late?](#138-what-do-you-check-first-when-password-reset-emails-arrive-late)
- [139: What do you check when emails land in the spam folder?](#139-what-do-you-check-when-emails-land-in-the-spam-folder)
- [140: How would you handle memory spikes caused by big attachments?](#140-how-would-you-handle-memory-spikes-caused-by-big-attachments)
- [141: How would you handle duplicate emails after a retry?](#141-how-would-you-handle-duplicate-emails-after-a-retry)
- [142: How do you handle a transporter that keeps the process running?](#142-how-do-you-handle-a-transporter-that-keeps-the-process-running)
- [143: How does socketTimeout differ from connectionTimeout?](#143-how-does-sockettimeout-differ-from-connectiontimeout)
- [144: What is the role of the greeting timeout?](#144-what-is-the-role-of-the-greeting-timeout)
- [145: How would you test HTML email rendering?](#145-how-would-you-test-html-email-rendering)
- [146: How do you handle unsubscribe requests for bulk mail?](#146-how-do-you-handle-unsubscribe-requests-for-bulk-mail)
- [147: What privacy issues come with logging email content?](#147-what-privacy-issues-come-with-logging-email-content)
- [148: What should you check when upgrading Nodemailer from 6.x to 7.x or later?](#148-what-should-you-check-when-upgrading-nodemailer-from-6x-to-7x-or-later)
- [149: How do you handle remote attachments that now fail the TLS check?](#149-how-do-you-handle-remote-attachments-that-now-fail-the-tls-check)
- [150: How would you design a notification service on Nodemailer with queues, retries and observability?](#150-how-would-you-design-a-notification-service-on-nodemailer-with-queues-retries-and-observability)

---

# Easy Questions (1-50)

## 1: What is Nodemailer?

Nodemailer is a Node.js module for sending email. It builds the message, handles the MIME format, and hands the result to a transport such as SMTP, Amazon SES or the local sendmail binary. It is one of the most common ways to send email from a Node.js app.

## 2: How do you install Nodemailer?

Install it from npm into your project.

```bash
npm install nodemailer
```

## 3: What does a transport mean in Nodemailer?

A transport is the part that delivers the message. Nodemailer ships with several built-in transports, including SMTP (the default), sendmail, the JSON transport and the stream transport. You create a transport object with `nodemailer.createTransport()`, and then call `sendMail()` on it.

## 4: How do you create a transporter for an SMTP server?

Pass the connection settings to `createTransport()`. The result is an object with a `sendMail()` method.

```javascript
import nodemailer from "nodemailer";

const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false,
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

## 5: What is the minimum you need to send an email with sendMail?

You need a `from` address, at least one recipient in `to`, and a body. The body can be `text`, `html`, or both. The subject is optional, but most mail servers and recipients expect one.

```javascript
const info = await transporter.sendMail({
  from: "Shop <orders@example.com>",
  to: "customer@example.org",
  subject: "Your order",
  text: "Thanks for your order.",
});
```

## 6: What does sendMail return?

When you use `await` or a promise, `sendMail()` resolves with an info object. Useful fields are `messageId`, `envelope`, `accepted`, `rejected` and `response`. The `response` field holds the server reply text, such as the SMTP reply from the mail server.

## 7: What is the envelope in the sendMail result?

The envelope is the SMTP sender and recipient list used during delivery. It has a `from` string and a `to` array. It can differ from the headers the recipient sees, because the envelope is what the mail server uses for routing. The `info.envelope` value shows exactly what was sent to the server.

## 8: What is info.messageId?

It is the Message-ID value Nodemailer put in the message header, or the ID the server returned. Store it when you need to match a sent email with later logs or bounce events. You can also set your own with the `messageId` option.

## 9: What is the difference between the text and html fields?

The `text` field is the plain text version of the body. The `html` field is the HTML version. If you give both, Nodemailer builds a `multipart/alternative` message so that the mail client can choose the one it can show. Include `text` as a fallback for clients that do not render HTML.

## 10: How do you send an HTML email?

Put the markup in the `html` field. Keep a plain text version in `text` as well.

```javascript
await transporter.sendMail({
  from: "news@example.com",
  to: "reader@example.org",
  subject: "Weekly update",
  text: "This week: new posts are live on the site.",
  html: "<h1>Weekly update</h1><p>New posts are live on the site.</p>",
});
```

## 11: How do you send one email to several recipients?

Set `to` to a comma-separated string or to an array of addresses. Nodemailer writes all of them into the header, so every recipient can see the others.

```javascript
await transporter.sendMail({
  from: "team@example.com",
  to: ["alice@example.org", "bob@example.org"],
  subject: "Standup moved",
  text: "The standup is now at 10:00.",
});
```

## 12: What are cc and bcc?

The `cc` field adds people who get a copy. They are visible in the header. The `bcc` field adds people who get a copy but are hidden from the other recipients. Nodemailer does not write Bcc addresses into the message headers that other recipients see.

## 13: What is replyTo used for?

`replyTo` sets the Reply-To header. When the recipient clicks reply, the mail client uses this address instead of the From address. Use it when the sending address is a no-reply address but replies should reach a support mailbox.

## 14: How do you set a display name for the sender?

Write the name and address in the `from` field, or pass an object with `name` and `address`. Either form produces a From header such as `Shop <orders@example.com>`.

```javascript
// Both forms produce the same From header
const a = { from: "Shop <orders@example.com>" };
const b = { from: { name: "Shop", address: "orders@example.com" } };
```

## 15: How do you attach a file to an email?

Add an entry to the `attachments` array. Use `path` for a file on disk, and `filename` to choose the name the recipient sees.

```javascript
await transporter.sendMail({
  from: "billing@example.com",
  to: "client@example.org",
  subject: "February invoice",
  text: "The invoice is attached.",
  attachments: [{ filename: "invoice.pdf", path: "/srv/invoices/2026-02.pdf" }],
});
```

## 16: What is the difference between path and content in an attachment?

The `path` option tells Nodemailer to read the file from disk or from a URL. The `content` option takes the data itself, as a string, a Buffer or a stream. Use `content` when the file is already in memory, such as a generated PDF. This also avoids letting user input decide which file path gets read.

## 17: How do you embed an image in the HTML body?

Give the attachment a `cid` value, then refer to it in the HTML with `cid:` followed by that value. Mail clients show the image inline.

```javascript
await transporter.sendMail({
  from: "news@example.com",
  to: "reader@example.org",
  subject: "Logo test",
  html: '<img src="cid:logo@example.com" alt="Logo">',
  attachments: [
    {
      filename: "logo.png",
      path: "./assets/logo.png",
      cid: "logo@example.com",
    },
  ],
});
```

## 18: What does SMTP stand for, and what is it used for?

SMTP stands for Simple Mail Transfer Protocol. It is the standard protocol for sending mail between servers and from a client to a mail server. Nodemailer uses SMTP by default when you pass a host to `createTransport()`.

## 19: What do the host and port options do?

The `host` option is the name or IP address of the mail server. The `port` option is the TCP port it listens on. Port 587 is common for submission with STARTTLS, and port 465 is common for TLS from the start. Port 25 is usually used between mail servers and often blocked for client apps.

## 20: What does the secure option mean?

When `secure` is `true`, Nodemailer opens a TLS connection right away, before any SMTP command. This is usually used with port 465. When `secure` is `false`, the connection starts as plain text and Nodemailer upgrades it with STARTTLS if the server supports it. Port 587 usually uses `secure: false`.

## 21: What does STARTTLS mean?

STARTTLS is an SMTP command that upgrades a plain connection to TLS. The client connects on a normal port, asks for STARTTLS, and then continues over the encrypted channel. Nodemailer does this automatically when the server offers it.

## 22: What is the auth option used for?

The `auth` option holds the credentials for logging in to the SMTP server. For a username and password, pass `user` and `pass`. Store these values in environment variables or a secrets manager, not in source code.

## 23: What does transporter.verify() do?

`verify()` checks that Nodemailer can connect to the server and log in with the settings you gave. It returns a promise that resolves when the check passes, and rejects with an error otherwise. It is a good check at application startup.

```javascript
await transporter.verify();
console.log("Mail server is ready");
```

## 24: How do you close a transporter?

Call `transporter.close()`. This closes any open connections. It matters most with pooled transports, where idle connections can keep a Node.js process running after your work is done.

## 25: Why would you put secrets in environment variables instead of code?

Code is often committed to version control, shared with other developers and copied into logs. Environment variables keep passwords and API keys out of the source. They also make it easy to use different values in development, staging and production.

## 26: What is Ethereal?

Ethereal is a fake SMTP service run by the Nodemailer team. It accepts mail for testing and never delivers it to real inboxes. You can open each message in a web preview. It is useful for development and for automated tests.

## 27: How do you create a test account with Ethereal?

Call `nodemailer.createTestAccount()`. It returns an account with `user`, `pass`, `smtp.host` and `smtp.port` values. Pass those to `createTransport()`.

```javascript
const testAccount = await nodemailer.createTestAccount();

const transporter = nodemailer.createTransport({
  host: testAccount.smtp.host,
  port: testAccount.smtp.port,
  secure: testAccount.smtp.secure,
  auth: { user: testAccount.user, pass: testAccount.pass },
});
```

## 28: How do you get a preview URL for a test email?

Use `nodemailer.getTestMessageUrl(info)` with the info object returned by `sendMail()`. It returns a URL to the Ethereal preview page. It returns `false` when the transport is not Ethereal.

## 29: What is the JSON transport?

The JSON transport is a built-in transport that does not send mail. It returns the message as a JSON structure in `info.message`. You can use it in tests to check the content and headers of an email without a mail server.

```javascript
const transporter = nodemailer.createTransport({ jsonTransport: true });
const info = await transporter.sendMail({
  from: "a@example.com",
  to: "b@example.org",
  text: "Hello",
});
console.log(JSON.parse(info.message).subject);
```

## 30: What is the stream transport?

The stream transport builds the full message and writes it to a stream. With `streamTransport: true` and `buffer: true`, the result is in `info.message` as a Buffer. It is useful when you want to see the raw MIME message.

## 31: What is the sendmail transport?

The sendmail transport passes the message to a local sendmail-compatible program, such as the one on a Linux server. You turn it on with `sendmail: true`, and you can set the path to the binary with `path`. It depends on the mail setup of the host machine.

## 32: Why should you never hardcode SMTP passwords in source code?

Anyone with access to the repository can read a hardcoded password. It also stays in the git history even after you remove it. Read the password from `process.env` or a secrets manager, and rotate it if it was ever committed.

## 33: How do you set a custom header?

Add a `headers` object to the message options. Each key is a header name and each value is its string value.

```javascript
await transporter.sendMail({
  from: "news@example.com",
  to: "reader@example.org",
  subject: "Hello",
  text: "Hello there.",
  headers: { "X-Campaign-Id": "spring-2026" },
});
```

## 34: What does the priority option do?

The `priority` option sets the importance of the message. Setting it to `"high"` adds the headers that mail clients read as high priority. Many clients ignore these headers, so do not rely on them for anything important.

## 35: Does Nodemailer set the Date header for you?

Yes. If you do not set a `date` option, Nodemailer adds a Date header with the current time when it builds the message.

## 36: What is multipart/mixed?

It is the MIME type Nodemailer uses when a message has attachments. The body parts sit inside one container, and each attachment is another part. If the message has both text and HTML, the body parts are wrapped in `multipart/alternative` inside the `multipart/mixed` container.

## 37: What does Nodemailer guess from the filename of an attachment?

If you do not set a `contentType`, Nodemailer guesses the MIME type from the file extension. A file called `report.pdf` gets `application/pdf`. Set `contentType` yourself when the extension does not describe the content well.

## 38: What is the callback style of sendMail?

Older code passes a callback as the last argument, which receives an error or the info object. Nodemailer still supports it, but new code should use `await` or `.then()`. Mixing both styles in one call is not needed.

## 39: How do you handle a sendMail error?

Wrap the call in `try` and `catch`. The error object has a `code` property, such as `EAUTH` or `ECONNECTION`, and sometimes a `responseCode` with the SMTP reply code. Log these fields and decide whether to retry.

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  console.error(err.code, err.responseCode, err.message);
}
```

## 40: What is the most common reason a sender address is rejected?

The mail server or the provider only accepts mail from addresses on domains you control or have verified. If the From address is not allowed for the account you log in with, the server rejects the message. Check the sender rules of your provider before debugging the code.

## 41: What is a Message-ID?

A Message-ID is a unique identifier in the email header, written in the form `<id@domain>`. Mail systems use it to group replies and to avoid duplicate delivery. Nodemailer creates one by default, and you can set your own with the `messageId` option.

## 42: What does the accepted and rejected information in the result mean?

`info.accepted` lists the recipients the server accepted for delivery. `info.rejected` lists the recipients the server refused. A send can succeed overall while some recipients are rejected, so check both arrays when delivery matters.

## 43: What are some alternatives to SMTP in Nodemailer?

Nodemailer has transports for Amazon SES, the sendmail program and the stream and JSON outputs. Provider transports exist too, and you can write your own transport. SMTP stays the most general choice because almost every mail provider offers an SMTP relay.

## 44: What is the difference between to and bcc for privacy?

Everyone in `to` and `cc` sees the other recipients in the header. Recipients in `bcc` are hidden from the others. Use `bcc` for mass notices or when you should not reveal the list of recipients.

## 45: Why is the plain text part of an email still useful?

Some mail clients, screen readers and spam filters work better with plain text. Sending only HTML can also look more like spam to some filters. A short text version gives every reader a readable message.

## 46: How does Nodemailer pick the message encoding?

Nodemailer encodes headers and body text so that non-ASCII characters, such as accented letters or emoji, arrive intact. You can pass Unicode strings in the subject and body without doing your own encoding. The library handles the transfer encoding.

## 47: How can you send an email without a real mail server during development?

You can use Ethereal, the JSON transport or the stream transport. Another option is a local mail catcher such as Mailpit or MailHog, which listens on a local SMTP port and shows the messages in a web interface. Picking one of these keeps test emails away from real users.

## 48: What does a successful sendMail call guarantee?

It means the SMTP server accepted the message for delivery. It does not mean the recipient received it or opened it. Delivery can still fail later, which is why bounce handling and provider event logs matter for real systems.

## 49: What is the license of Nodemailer?

Nodemailer is released under the MIT license. That makes it free for commercial and private use, with the license text kept in the package.

## 50: How do you test code that sends email without sending real mail?

Inject the transporter into your code and replace it in tests with a fake, or use the JSON or stream transport. You can then check the `from`, `to`, `subject` and body of the generated message. Ethereal is useful for end-to-end checks where you want to see the real SMTP flow.

# Moderate Questions (51-100)

## 51: How do you send mail through Gmail with Nodemailer?

Connect to `smtp.gmail.com` on port 465 with `secure: true`, or on port 587 with `secure: false`. For login, use an app password or OAuth2. Google no longer accepts a normal account password for SMTP login.

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    user: process.env.GMAIL_USER,
    pass: process.env.GMAIL_APP_PASSWORD,
  },
});
```

## 52: What is pooling, and how do you turn it on?

Pooling keeps SMTP connections open and reuses them for several messages, instead of opening a new connection for each send. Set `pool: true` in the transport options. This cuts down on connection setup time when you send many messages in a row.

## 53: What do maxConnections and maxMessages control?

`maxConnections` sets how many SMTP connections the pool can open at the same time. The default is 5. `maxMessages` sets how many messages one connection sends before it is closed and replaced. The default is 100. Lower these values if the mail server limits connections per client.

## 54: How do rateDelta and rateLimit work?

They limit how fast a pooled transport sends messages. `rateDelta` is the time window in milliseconds, and `rateLimit` is the number of messages allowed in that window. For example, `rateDelta: 1000` with `rateLimit: 5` allows five messages per second. Use these to stay within the limits of your provider.

## 55: What is the difference between pooling and creating a new transporter for each send?

Creating a transporter each time means a new TCP connection, a TLS handshake and a login for every message. A single pooled transporter reuses those steps across messages. Create the transporter once when the app starts, then share it.

## 56: What timeouts does the SMTP transport have?

The main ones are `connectionTimeout` for opening the connection, `greetingTimeout` for waiting on the server greeting, and `socketTimeout` for inactivity on an open socket. Each takes milliseconds. Set them when your server is slow or sits behind a load balancer that drops idle sockets.

## 57: What does requireTLS do?

When `requireTLS` is `true`, Nodemailer refuses to send if the server does not offer STARTTLS. Without it, a plain-text connection is used when the upgrade fails. Use it on port 587 when you must never send credentials or mail unencrypted.

## 58: How do you set custom TLS options?

Pass a `tls` object to the transport options. Node.js TLS options such as `rejectUnauthorized`, `minVersion` and `ca` go in that object. Keep certificate checks on in production.

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  requireTLS: true,
  tls: { minVersion: "TLSv1.2" },
});
```

## 59: What does the tls.servername option do?

It sets the server name used for certificate checks during TLS. You need it when `host` is an IP address, because the certificate is issued for a host name. Without it, the certificate check fails.

## 60: How do you use OAuth2 with Nodemailer?

Set `auth.type` to `"OAuth2"` and give the `user`, `clientId`, `clientSecret` and `refreshToken` values. Nodemailer gets a new access token from the refresh token when it needs one. This is the usual way to send through Gmail or Google Workspace without a password.

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    type: "OAuth2",
    user: "sender@example.com",
    clientId: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    refreshToken: process.env.GOOGLE_REFRESH_TOKEN,
  },
});
```

## 61: Why would you pass an accessToken and expires value with OAuth2?

If you already have a valid access token, passing `accessToken` and its `expires` time avoids an extra token request at startup. Nodemailer then uses that token until it expires, and it asks for a new one from the refresh token after that.

## 62: How do you know when Nodemailer gets a new OAuth2 access token?

Listen to the `token` event on the transporter. It fires when Nodemailer has a new access token. You can store the token in a database or cache so other processes can reuse it.

```javascript
transporter.on("token", (token) => {
  console.log("New access token, expires", token.expires);
});
```

## 63: How do you sign an email with DKIM in Nodemailer?

Add a `dkim` object with `domainName`, `keySelector` and `privateKey`. Nodemailer computes a signature over selected headers and adds it to the message. The receiving server checks the signature against a public key in your DNS.

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  dkim: {
    domainName: "example.com",
    keySelector: "mail2026",
    privateKey: process.env.DKIM_PRIVATE_KEY,
  },
});
```

## 64: What is a DKIM selector?

The selector is a name that lets a receiver find the right public key. The receiver looks up a DNS record at `selector._domainkey.yourdomain`. Using a new selector is how you roll over keys without breaking mail that is still in transit.

## 65: How does SPF relate to DKIM in Nodemailer?

SPF and DKIM are separate DNS-based checks. SPF lists the servers allowed to send mail for your domain. DKIM adds a signature that proves the message was not changed. Nodemailer handles DKIM signing, but you publish the SPF and DKIM records in your DNS yourself.

## 66: What is DMARC, and how does it fit with Nodemailer?

DMARC is a DNS policy that tells receivers what to do when SPF or DKIM checks fail, and where to send reports. Nodemailer does not set DMARC. You publish the record, and the mail you send should pass SPF or DKIM with a domain that aligns with the From address.

## 67: How do you use the SES transport in Nodemailer 9?

Install the SDK with `npm install @aws-sdk/client-sesv2`. Create a `SESv2Client`, then pass it with the `SendEmailCommand` class in the `SES` option of `createTransport()`.

```javascript
import nodemailer from "nodemailer";
import { SESv2Client, SendEmailCommand } from "@aws-sdk/client-sesv2";

const sesClient = new SESv2Client({ region: "us-east-1" });

const transporter = nodemailer.createTransport({
  SES: { sesClient, SendEmailCommand },
});
```

## 68: Why does the SES transport need the AWS SDK as a separate install?

Nodemailer does not bundle the AWS SDK. You install `@aws-sdk/client-sesv2` in your project, so you control its version and keep the package small. The SES transport uses the client you pass in.

## 69: What changed in the SES configuration between Nodemailer 6 and Nodemailer 7?

Nodemailer 6 used the `SES: { ses, aws }` shape with the older AWS SDK. Nodemailer 7 dropped that shape and works with the SESv2 SDK through `SES: { sesClient, SendEmailCommand }`. If the old shape is passed, `createTransport()` throws an `ECONFIG` error. Update the setup when you upgrade.

## 70: How do you pass SES-specific options for one message?

Add an `ses` object to the `sendMail()` options. Nodemailer passes it to the `SendEmailCommand` request. Use it for settings such as `ConfigurationSetName` and `EmailTags`.

```javascript
await transporter.sendMail({
  from: "orders@example.com",
  to: "customer@example.org",
  subject: "Receipt",
  text: "Thanks for your payment.",
  ses: {
    ConfigurationSetName: "transactional",
    EmailTags: [{ Name: "type", Value: "receipt" }],
  },
});
```

## 71: What do the envelope and messageId values look like for an SES send?

`info.envelope` contains the sender and recipients, and `info.messageId` is formatted as a Message-ID header. The raw SES message ID is in `info.response`. Save `info.response` if you need to match SES events later.

## 72: How do you verify an SES transport?

Call `transporter.verify()`. For SES, Nodemailer sends an invalid test message. An `InvalidParameterValue` or `MessageRejected` reply counts as success, because it shows the credentials work. Any permission or credential error means the check failed.

## 73: Which IAM permission does the SES transport need?

The credentials need `ses:SendEmail`. If you also send through SES SMTP credentials, add `ses:SendRawEmail`. Limit the resource to the identities you use, so a leaked key cannot send from any address in the account.

## 74: How do you read a file attachment from a URL?

Use `href` instead of `path`. Nodemailer fetches the URL and attaches the response body. Since Nodemailer 9, remote fetches validate TLS certificates by default, so an internal host with a self-signed certificate will fail unless you configure it.

```javascript
attachments: [
  { filename: "logo.png", href: "https://cdn.example.com/logo.png" },
];
```

## 75: How do you attach a stream?

Pass a readable stream as `content`. Streams avoid loading the whole file into memory first, though the SES transport still buffers the whole message. Make sure the stream has not already been read before Nodemailer uses it.

```javascript
import fs from "node:fs";

attachments: [
  {
    filename: "export.csv",
    content: fs.createReadStream("/srv/exports/export.csv"),
  },
];
```

## 76: What does the icalEvent option do?

It adds a calendar invitation to the message as an `text/calendar` part. You pass the event text or a method and content object. Mail clients often show it as a meeting request with accept and decline buttons.

## 77: How do you set a custom Message-ID?

Pass a `messageId` string in the message options. Nodemailer uses it as the Message-ID header. Pick a value that is unique and that you can match later in logs.

## 78: How do you add List-Unsubscribe headers?

Use the `list` option. It takes an object with `unsubscribe`, which holds a URL or an address to send the unsubscribe request to. Mail clients use these headers to show an unsubscribe button, which improves deliverability for bulk mail.

## 79: What does the envelope option do in sendMail?

It overrides the SMTP envelope sender and recipients. Use it when the envelope must differ from the header fields, for example when a bounce address should be different from the From address. Check the list of accepted and rejected recipients after the send.

## 80: How do you use AbortSignal to stop a send that takes too long?

Pass a `signal` option to `sendMail()`. For example, `AbortSignal.timeout(30_000)` aborts the send after 30 seconds. The promise then rejects, and you can log the error or move the job back into a queue.

## 81: How do you turn on SMTP logs for debugging?

Set `logger: true` and `debug: true` in the transport options. Nodemailer then prints each SMTP command and reply. Turn these off in production, because the logs can include sensitive data.

## 82: How do you use a custom logger?

Pass a `logger` object with methods such as `info`, `debug`, `warn` and `error`. Nodemailer writes its messages through that object. This lets you send SMTP logs to your normal logging system.

## 83: What does the EAUTH error code mean?

`EAUTH` means the server rejected the login. The usual causes are a wrong password, an app password that was revoked, an OAuth2 token that expired, or a login method the server does not allow. Check the credentials and the auth type first.

## 84: What does ECONNECTION or ETIMEDOUT usually mean?

These errors mean Nodemailer could not reach the mail server or the connection timed out. Check the host, port, firewall rules, and whether your hosting provider blocks outbound SMTP ports. These errors are often transient, so retrying can help.

## 85: How do you tell a temporary SMTP error from a permanent one?

SMTP reply codes starting with 4 are temporary, so retry later. Codes starting with 5 are permanent, so do not retry the same message. Check `err.responseCode` to decide.

## 86: How would you retry failed sends?

Retry only temporary errors, with exponential backoff and a maximum number of attempts. Keep the message in a queue, so a restart does not lose it. Log the final failure and move it to a dead-letter queue for review.

## 87: Why should you call verify() at startup?

It checks the connection and credentials before the app takes traffic. A bad password or wrong host shows up at boot time, not when the first customer tries to reset a password. Log the result and fail fast in staging.

## 88: How do you send one message to a large list of recipients?

Sending one message with every address in `bcc` is one option, but many providers limit recipients per message. A better approach is to send one message per recipient, or in small batches, through a queue with rate limits. Keep per-recipient results so you can retry only the failed sends.

## 89: How do you use Nodemailer in an Express route?

Create the transporter once at module level. In the route handler, call `sendMail()` with `await` inside `try` and `catch`. Respond quickly to the user, and send the email in the background if the send is slow.

```javascript
app.post("/contact", async (req, res) => {
  try {
    await transporter.sendMail({
      from: "site@example.com",
      to: "support@example.com",
      subject: "Contact form",
      text: req.body.message,
    });
    res.status(202).end();
  } catch (err) {
    res.status(502).json({ error: "Mail failed" });
  }
});
```

## 90: How do you send emails through a job queue such as BullMQ?

Put the message data in a job, and have a worker call `sendMail()` with a shared transporter. This keeps request handlers fast and lets you retry failed jobs. Set the worker concurrency to match the `maxConnections` value of the pool.

```javascript
import { Worker } from "bullmq";

new Worker(
  "emails",
  async (job) => {
    await transporter.sendMail(job.data);
  },
  { connection: { host: "127.0.0.1", port: 6379 }, concurrency: 5 },
);
```

## 91: Why close a pooled transporter when the app shuts down?

A pooled transporter keeps connections open, and those can hold the process alive or cut off a send in progress. Call `transporter.close()` in your shutdown handler, after the queue has stopped taking new work.

## 92: How do you use a local mail catcher during development?

Run a tool such as Mailpit on localhost, and set `host` to `localhost` with the port it listens on. Set `ignoreTLS: true` if the local server does not support TLS. Messages then show up in the local web interface and never reach a real inbox.

## 93: How do you choose transport settings from environment variables?

Read `SMTP_HOST`, `SMTP_PORT` and the credentials from `process.env`, and pick the transport in one function. For example, use Ethereal or the JSON transport when `NODE_ENV` is not `production`. Keep that logic in one module, so the rest of the app only calls `sendMail()`.

## 94: How do you test code that uses sendMail without a mail server?

Pass the transporter into your function, and use a fake object in the test that records the message. You can also stub `sendMail()` with a test library. Then check the recipients, subject and body the code produced.

## 95: What does a rejected recipient look like in the info object?

`info.rejected` contains the addresses the server refused. Each of those addresses did not get the message. You can log them, remove them from your list, or send a retry for them only.

## 96: How do you check the result of a send in the logs?

Log `info.messageId`, `info.accepted`, `info.rejected` and `info.response`. Together they show what was sent and what the server said. Keep the Message-ID with the record of the user action, so support can trace the email later.

## 97: How do you run a local SMTP server for tests in a CI job?

Start a container with a test SMTP server, or use the JSON transport when you do not need real SMTP behavior. Point the test transporter at the container host and port. Keep the credentials for that server in the CI secrets, not in the repository.

## 98: How do you set the TLS server name when you connect by IP address?

Set `tls.servername` to the host name that appears in the certificate. Without it, Node.js compares the certificate against the IP, and the check fails. This is common with internal relays that use fixed IP addresses.

## 99: How do you keep test and staging systems from emailing real users?

Set the transport by environment, and use a safe transport for those environments. Ethereal, the JSON transport and a mail catcher all keep messages inside your system. Also use a separate test domain and a fixed list of allowed recipients.

## 100: How do you handle an HTML email with images from a remote host?

Host the images on a public HTTPS URL and reference them with `img` tags, or attach them with `cid` so they travel inside the message. Remote images can be blocked by the mail client, and they can reveal when a user opened the mail. Use `cid` when the image must always show.

# Advanced Questions (101-150)

## 101: How does Nodemailer build a MIME message?

Nodemailer turns the options object into a tree of MIME parts. Headers are encoded and folded, text is encoded for the transfer format, and each attachment becomes its own part. The tree is then written to the transport as one raw message. This is why the same options always produce the same structure.

## 102: How does the builder choose between multipart/alternative and multipart/mixed?

If there are attachments, the body goes inside a `multipart/mixed` container with the attachments after it. If there are both text and HTML, the two body versions go in a `multipart/alternative` part. A message with both attachments and alternative bodies has both containers, one inside the other.

## 103: How do pooling and rate limiting interact?

With `pool: true`, messages go through a set of connections, and `maxConnections` limits how many run at once. `rateDelta` and `rateLimit` add a second limit on how many messages leave in a time window. Both apply together, so the slower limit decides the real throughput.

## 104: Why can a large attachment cause problems in SMTP mode?

The message is sent over one socket, so a large attachment ties up the connection for a long time. If `socketTimeout` is too short, the send fails in the middle. Many servers also reject messages above a size limit, so check the limit with your provider and keep attachments small or link to them instead.

## 105: How does the SES transport handle memory for large messages?

The SES transport builds the whole message, including attachments, in memory before it sends it. A large attachment therefore uses memory in proportion to its size, times the number of sends running at once. For large files, host them in S3 and link to them, or cap the number of concurrent sends.

## 106: Why does the SES transport not limit the send rate by itself?

Nodemailer 7 removed the built-in SES rate limiting and idling features. The SES transport now sends as fast as your code calls it. Add your own limit with a queue or a concurrency helper, and set it to the send rate of your SES account.

## 107: How do you handle SES throttling errors?

The AWS SDK retries some transient errors on its own. If you still get throttling responses, slow the sender down and retry the failed jobs later with backoff. Watch the error names from the SDK, such as throttling errors, and treat them as temporary.

## 108: How do you scope IAM permissions for SES sending?

Give the sending role `ses:SendEmail`, and add `ses:SendRawEmail` only if SES SMTP credentials are used. Restrict the resource to the identity ARN, and use a condition on the `ses:FromAddress` key when you need to limit which From addresses can be used. Do not use a wildcard policy for all resources.

## 109: What is a configuration set in SES, and why pass it with the ses option?

A configuration set groups sending settings, such as event destinations for bounces, complaints and deliveries. Passing `ConfigurationSetName` in the `ses` option tags each message with that set. The events then go to the destination you configured, such as an SNS topic.

## 110: How do you handle SES bounces and complaints?

Set up an event destination on a configuration set, usually an SNS topic that feeds a webhook or queue. Your handler reads the bounce and complaint events and marks those addresses as suppressed. Keep sending to bounced addresses out of the flow, or your sender reputation falls.

## 111: What are the risks of putting user input into the html field?

If the HTML includes user text without escaping, an attacker can inject scripts or links into a mail that looks like it came from you. Mail clients block most scripts, but phishing content still works. Escape user values, or use a template engine that escapes by default.

## 112: How does email header injection work, and how do you prevent it?

If a user puts a line break in a field such as the subject or a custom header, they may add extra headers, such as Bcc. Validate those fields to reject line breaks, and keep the values as plain strings. Do not build the headers yourself by joining user text.

## 113: What do disableFileAccess and disableUrlAccess protect against?

They stop a message from reading local files or fetching remote URLs. This matters when the paths or links come from users, because a crafted path could read a server file, and a crafted URL could reach internal services. Turn them on when the message content is not trusted.

## 114: What changed about remote URL fetches in Nodemailer 9?

Remote fetches now validate TLS certificates by default. Requests to hosts with self-signed, expired or mismatched certificates fail. You can opt out with `tls.rejectUnauthorized: false`, either in the transport options or in the attachment's `tls` option, but only do that for hosts you control.

## 115: How do SPF, DKIM and DMARC work together?

SPF checks that the sending server is allowed for the domain. DKIM checks that the signed headers and body were not changed. DMARC uses the results of SPF and DKIM, and it requires that the domain in those checks matches the From domain. Set all three to reduce spoofing and improve inbox placement.

## 116: How do you rotate a DKIM key without losing mail?

Publish a new key under a new selector in DNS, then switch Nodemailer to that selector and key. Keep the old DNS record until mail signed with the old key has finished being delivered. Remove the old record after that.

## 117: Why does Nodemailer leave the Date and Message-ID headers out of the DKIM signature when SES is used?

SES can change those headers during delivery, so a signature over them would fail. Nodemailer leaves them out of the signed set in that case. The signature still covers the other headers and the body, which keeps the message verifiable.

## 118: How does Nodemailer format the From address for SES?

Nodemailer 7.0.4 fixed how the From address is formatted for SES calls, so the display name and address are sent in the form SES expects. Keep the From address valid and on an identity you verified in SES, and check the release notes if you see From errors after an upgrade.

## 119: How do you choose between the SES transport and the SMTP transport?

SES gives you per-message SES options, IAM-based access without a password, and direct integration with SES events. SMTP is portable, so you can move between providers by changing only the host and credentials. Choose SES when you already run on AWS and need its event features, and SMTP when you want one code path for many providers.

## 120: What does verify() on the SES transport tell you, and what does it not tell you?

It shows that the AWS credentials can call SES and that the sender setup is accepted by the API. It does not prove the sending domain is out of the sandbox, that your sending quota is high enough, or that a message will be delivered. Check those in the SES console too.

## 121: How do you design a retry policy for temporary email failures?

Use exponential backoff with jitter, a small maximum number of attempts, and a dead-letter queue for the messages that keep failing. Retry only errors that are temporary, such as connection errors and 4xx SMTP replies. Keep the message ID so retries do not send duplicates to the same user.

## 122: What is greylisting, and how does it affect retries?

Greylisting is a technique where a receiving server rejects the first delivery attempt from an unknown sender with a temporary 4xx reply. A legitimate sender retries later and gets through. Your retry logic must handle this, or the first mail from a new server looks like a failure.

## 123: How do you prevent duplicate emails when a send is retried?

Store an idempotency key for each logical email, such as an order ID plus a template name. Before sending, check whether that key was already marked as sent. Record the Message-ID and the final result in the same transaction that marks the job as done, if your database allows it.

## 124: Why can a timeout produce a duplicate email?

The server may accept the message and then the connection drops before Nodemailer reads the reply. Nodemailer reports an error, but the mail was sent. A retry then sends it again. Use idempotency keys and accept that a small number of duplicates can happen during network failures.

## 125: How do you handle partial failure in a multi-recipient send?

Read `info.accepted` and `info.rejected` after the send. Record which recipients were accepted and which were refused, and retry only the refused ones with the appropriate policy. Do not resend to recipients who already got the message.

## 126: What are the risks of sending from a shared SMTP account?

One abusive or spammy sender can hurt the reputation of the account, which affects every other sender on it. Limits set by the provider can also block legitimate mail. Give each product or tenant its own sending identity where you can, and watch bounce and complaint rates.

## 127: How do you keep an open relay from being used by others?

Require authentication on your SMTP server and restrict which IP ranges can connect without it. Validate recipients and limit the rate per user. Nodemailer is only the client, so the server side needs these checks.

## 128: How do you share one transporter safely across requests?

A transporter is safe to share across async calls in one process. Create it once at startup, pass it to modules that need it, and close it on shutdown. Do not create a new pooled transporter per request, because each one opens its own connections.

## 129: How would you make transporter creation testable?

Put the creation in a factory function that takes the config as an argument, and return the transporter from it. Tests can then pass the JSON transport or a fake. The rest of the code receives a transporter object and does not know which kind it is.

## 130: How do you monitor email delivery in production?

Track counts of sent, accepted, rejected and failed sends per template. Subscribe to bounce, complaint and delivery events from your provider, and alert when the bounce rate rises. Nodemailer's return values only show that the server accepted the message, so provider events are needed for real delivery data.

## 131: How does a higher TLS minimum version affect compatibility?

Setting `minVersion` to `TLSv1.2` or higher blocks older servers that only speak TLS 1.0 or 1.1. Those servers are rare now, but some internal relays still use them. Check the server support before you raise the minimum, and fix the server rather than lowering the check.

## 132: How do you connect to an internal SMTP server with a private certificate authority?

Pass the CA certificate in the `tls.ca` option, read from a file or a secret. This keeps certificate checks on while trusting your internal CA. Turning off `rejectUnauthorized` removes the check and exposes credentials to a man-in-the-middle attack.

```javascript
import fs from "node:fs";

const transporter = nodemailer.createTransport({
  host: "smtp.internal.example",
  port: 587,
  requireTLS: true,
  tls: { ca: fs.readFileSync("/etc/ssl/internal-ca.pem") },
});
```

## 133: What is socketCloseTimeout?

It sets how long Nodemailer waits for the server to close its side of the socket after the session ends. The default is 5000 milliseconds. If the server does not close in time, Nodemailer destroys the socket. Setting it to `0` destroys the socket right away.

## 134: How do you cancel a send that is already in progress?

Create an `AbortController` and pass its signal in the `sendMail()` options. Call `controller.abort()` when the user leaves or the job is cancelled. Handle the rejection, and decide whether the message was sent or not by checking your own records.

## 135: How would you design the email module of a large app?

Keep one module that owns the transporter, the templates and the queue. Other code calls a small function such as `sendTemplate(name, data)`. The module handles retries, logging and the choice of transport from configuration. This keeps the rest of the app free of SMTP details.

## 136: How do you write a custom transport for Nodemailer?

Pass an object with a `send` function to `createTransport()`. Nodemailer calls `send(mail, callback)`, where `mail` holds the message. Your function reads the message, delivers it through your own API, and then calls the callback with the result. Check the custom transport section of the Nodemailer docs for the exact fields on `mail`.

```javascript
const transporter = nodemailer.createTransport({
  send(mail, callback) {
    // read the message from mail and deliver it through your own API
    callback(null, { messageId: "custom-1" });
  },
});
```

## 137: How does Nodemailer compare to a provider SDK such as the SendGrid or Postmark client?

A provider SDK uses the provider's own API, which often gives richer features such as templates and analytics. Nodemailer uses SMTP or a transport, so the same code works with many providers and can switch later. The trade-off is that provider-specific features may need extra code.

## 138: What do you check first when password reset emails arrive late?

Check queue lag, because the job may be waiting behind others. Then check the pool limits, the provider's throttling responses and the retry logs. Also check whether the mail server took the message quickly, using the accepted response and the logs.

## 139: What do you check when emails land in the spam folder?

Check that SPF, DKIM and DMARC pass for the From domain, and that the From domain matches the sending domain. Look at the bounce and complaint rates, the content for spammy patterns, and whether the sending IP or account has a bad reputation. Plain text and a clear unsubscribe link help too.

## 140: How would you handle memory spikes caused by big attachments?

Stop attaching large files to email. Link to them from object storage, or use streams with a size limit on uploads. Limit the concurrency of sends, so several large messages do not sit in memory at once. Check the size limit with your provider too.

## 141: How would you handle duplicate emails after a retry?

Find out whether the first send was accepted before retrying. Use an idempotency key for the logical email, and store the result before the job is marked done. Keep the Message-ID so you can trace both attempts, and reduce the retry window for sends that are not time-critical.

## 142: How do you handle a transporter that keeps the process running?

A pooled transporter holds sockets open while it is idle. Close it with `transporter.close()` during shutdown. In a short-lived script, close it at the end so the process exits when the work is done.

## 143: How does socketTimeout differ from connectionTimeout?

`connectionTimeout` limits how long Nodemailer waits to open the connection. `socketTimeout` limits how long an open socket can sit idle, or how long a single operation can take, before Nodemailer gives up. A slow network may need a larger `connectionTimeout`, while large uploads may need a larger `socketTimeout`.

## 144: What is the role of the greeting timeout?

The `greetingTimeout` limits how long Nodemailer waits for the server's greeting after the socket opens. A server that accepts the connection but never greets, such as an overloaded relay, fails after this time instead of hanging. Set it lower than your overall request timeout.

## 145: How would you test HTML email rendering?

Render the HTML in a test with snapshots for the important sections, and send test messages to Ethereal so you can see them in the preview. For real clients, use a rendering service that shows the message in many mail clients. Keep the templates simple, because mail clients support a limited subset of CSS.

## 146: How do you handle unsubscribe requests for bulk mail?

Add an unsubscribe link in the body, and set the `list` option so the List-Unsubscribe headers are present. When a request arrives, update your suppression list at once, and stop sending to that address. Keep the record so the address is not added back by mistake.

## 147: What privacy issues come with logging email content?

Email bodies often contain personal data, so logging them can break data protection rules. Log the Message-ID, recipient hashes, template names and results instead. Keep any log that includes addresses or content for as short a time as you need.

## 148: What should you check when upgrading Nodemailer from 6.x to 7.x or later?

Check the Node.js version the new release requires, and read the changelog for breaking changes. If you use SES, change the transport setup to the SESv2 client shape and install `@aws-sdk/client-sesv2`. Run your tests and send a test message to Ethereal or a staging inbox before you deploy.

## 149: How do you handle remote attachments that now fail the TLS check?

Find out why the certificate is invalid. If the host is internal, add its CA with the `tls.ca` option. If the certificate is simply broken, fix it on the host. Turning off the check for the whole transport weakens security, so limit any opt-out to the one attachment that needs it.

## 150: How would you design a notification service on Nodemailer with queues, retries and observability?

Accept send requests through an API and place them in a durable queue, with an idempotency key per message. A worker pool uses one pooled transporter per process, with limits that match the provider. Retry temporary failures with backoff and send the rest to a dead-letter queue. Record the Message-ID, accepted and rejected lists, and provider events, and alert on bounce rates and queue lag.
