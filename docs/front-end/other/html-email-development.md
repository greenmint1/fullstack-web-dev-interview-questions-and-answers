# HTML Email Development Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on HTML email development: 50 easy, 50 moderate and 50 advanced. Email clients do not follow web standards the way browsers do, so the answers focus on what works in real clients today, including classic Outlook for Windows (Word engine), the new Outlook, Gmail, Apple Mail and Outlook.com. Code examples use HTML, CSS and JavaScript with Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is HTML email?](#1-what-is-html-email)
- [2: Why can't you build an email the same way you build a web page?](#2-why-cant-you-build-an-email-the-same-way-you-build-a-web-page)
- [3: Why do email developers still use tables for layout?](#3-why-do-email-developers-still-use-tables-for-layout)
- [4: What is a basic table structure for an email layout?](#4-what-is-a-basic-table-structure-for-an-email-layout)
- [5: What do cellpadding, cellspacing and border do on an email table?](#5-what-do-cellpadding-cellspacing-and-border-do-on-an-email-table)
- [6: Why is 600 pixels the usual width for an email?](#6-why-is-600-pixels-the-usual-width-for-an-email)
- [7: What is inline CSS and why do email developers use it?](#7-what-is-inline-css-and-why-do-email-developers-use-it)
- [8: Why might a style block in the head of an email not work?](#8-why-might-a-style-block-in-the-head-of-an-email-not-work)
- [9: How do you center an email container?](#9-how-do-you-center-an-email-container)
- [10: Why should an email have a doctype and a lang attribute?](#10-why-should-an-email-have-a-doctype-and-a-lang-attribute)
- [11: What is the viewport meta tag used for in an email?](#11-what-is-the-viewport-meta-tag-used-for-in-an-email)
- [12: What is preheader text?](#12-what-is-preheader-text)
- [13: Why do email images often need display block?](#13-why-do-email-images-often-need-display-block)
- [14: What does the alt attribute do in an email image?](#14-what-does-the-alt-attribute-do-in-an-email-image)
- [15: Why should you set width and height attributes on email images?](#15-why-should-you-set-width-and-height-attributes-on-email-images)
- [16: What is a bulletproof button?](#16-what-is-a-bulletproof-button)
- [17: What is the difference between the width attribute and the width CSS property?](#17-what-is-the-difference-between-the-width-attribute-and-the-width-css-property)
- [18: Why does the email body usually get margin 0 and padding 0?](#18-why-does-the-email-body-usually-get-margin-0-and-padding-0)
- [19: How do you set a font for an email?](#19-how-do-you-set-a-font-for-an-email)
- [20: What is a multipart email?](#20-what-is-a-multipart-email)
- [21: Why send a plain text version with an HTML email?](#21-why-send-a-plain-text-version-with-an-html-email)
- [22: Which CSS properties are generally safe to use in email?](#22-which-css-properties-are-generally-safe-to-use-in-email)
- [23: Do web fonts work in email?](#23-do-web-fonts-work-in-email)
- [24: What is a hybrid email?](#24-what-is-a-hybrid-email)
- [25: What is a responsive email?](#25-what-is-a-responsive-email)
- [26: What is a basic media query for a responsive email?](#26-what-is-a-basic-media-query-for-a-responsive-email)
- [27: How do line-height values behave in email?](#27-how-do-line-height-values-behave-in-email)
- [28: Why avoid using div elements for the whole layout?](#28-why-avoid-using-div-elements-for-the-whole-layout)
- [29: What is the bgcolor attribute and why use it?](#29-what-is-the-bgcolor-attribute-and-why-use-it)
- [30: Why should you avoid the center element?](#30-why-should-you-avoid-the-center-element)
- [31: How do you add space between elements in an email?](#31-how-do-you-add-space-between-elements-in-an-email)
- [32: What is an email client?](#32-what-is-an-email-client)
- [33: What is the difference between classic Outlook for Windows and the new Outlook?](#33-what-is-the-difference-between-classic-outlook-for-windows-and-the-new-outlook)
- [34: What does the charset meta tag do?](#34-what-does-the-charset-meta-tag-do)
- [35: How do you make sure links are easy to see in an email?](#35-how-do-you-make-sure-links-are-easy-to-see-in-an-email)
- [36: What is the role of the title element in an email?](#36-what-is-the-role-of-the-title-element-in-an-email)
- [37: Why do email designers prefer px for font sizes?](#37-why-do-email-designers-prefer-px-for-font-sizes)
- [38: Why should you set display none on hidden elements carefully?](#38-why-should-you-set-display-none-on-hidden-elements-carefully)
- [39: What is mso-hide and what does it do?](#39-what-is-mso-hide-and-what-does-it-do)
- [40: What is the valign attribute used for in a table cell?](#40-what-is-the-valign-attribute-used-for-in-a-table-cell)
- [41: What is the difference between the align attribute and text-align?](#41-what-is-the-difference-between-the-align-attribute-and-text-align)
- [42: Why put padding on a td rather than a margin?](#42-why-put-padding-on-a-td-rather-than-a-margin)
- [43: Why is the 102 KB size limit important for email?](#43-why-is-the-102-kb-size-limit-important-for-email)
- [44: Should you embed images in an email?](#44-should-you-embed-images-in-an-email)
- [45: Which image formats are safe to use in email?](#45-which-image-formats-are-safe-to-use-in-email)
- [46: What is an open tracking pixel?](#46-what-is-an-open-tracking-pixel)
- [47: What is a text direction attribute used for in email?](#47-what-is-a-text-direction-attribute-used-for-in-email)
- [48: How do you send an HTML email with Node.js?](#48-how-do-you-send-an-html-email-with-nodejs)
- [49: Why do email designers use a preview of their template in a browser?](#49-why-do-email-designers-use-a-preview-of-their-template-in-a-browser)
- [50: What is a responsive email in one sentence?](#50-what-is-a-responsive-email-in-one-sentence)

### Moderate Questions (51-100)

- [51: What are MSO conditional comments?](#51-what-are-mso-conditional-comments)
- [52: How do you write markup that only Outlook sees?](#52-how-do-you-write-markup-that-only-outlook-sees)
- [53: How do you show markup to every client except Outlook?](#53-how-do-you-show-markup-to-every-client-except-outlook)
- [54: What is a ghost table in a hybrid email?](#54-what-is-a-ghost-table-in-a-hybrid-email)
- [55: What is VML and why is it used in email?](#55-what-is-vml-and-why-is-it-used-in-email)
- [56: How do you write a bulletproof rounded button for Outlook?](#56-how-do-you-write-a-bulletproof-rounded-button-for-outlook)
- [57: What is the OfficeDocumentSettings block and why do templates include it?](#57-what-is-the-officedocumentsettings-block-and-why-do-templates-include-it)
- [58: How do you add a background image that Outlook shows?](#58-how-do-you-add-a-background-image-that-outlook-shows)
- [59: Why do images look blurry in some Outlook versions?](#59-why-do-images-look-blurry-in-some-outlook-versions)
- [60: How do you remove the extra space Outlook adds around tables?](#60-how-do-you-remove-the-extra-space-outlook-adds-around-tables)
- [61: What does mso-line-height-rule do?](#61-what-does-mso-line-height-rule-do)
- [62: Why must media query overrides use important?](#62-why-must-media-query-overrides-use-important)
- [63: How do you write a dark mode style that uses prefers-color-scheme?](#63-how-do-you-write-a-dark-mode-style-that-uses-prefers-color-scheme)
- [64: How does Gmail handle dark mode?](#64-how-does-gmail-handle-dark-mode)
- [65: How does Outlook.com change colors in dark mode?](#65-how-does-outlookcom-change-colors-in-dark-mode)
- [66: What is the color-scheme meta tag used for?](#66-what-is-the-color-scheme-meta-tag-used-for)
- [67: How do you handle a logo that has a dark background in dark mode?](#67-how-do-you-handle-a-logo-that-has-a-dark-background-in-dark-mode)
- [68: What is the color-scheme CSS property and does it help in email?](#68-what-is-the-color-scheme-css-property-and-does-it-help-in-email)
- [69: How should you choose colors for dark mode?](#69-how-should-you-choose-colors-for-dark-mode)
- [70: How do accessible contrast rules apply to email?](#70-how-do-accessible-contrast-rules-apply-to-email)
- [71: Why do email headings need semantic markup?](#71-why-do-email-headings-need-semantic-markup)
- [72: How should you use alt text for decorative images?](#72-how-should-you-use-alt-text-for-decorative-images)
- [73: Why should you avoid putting all the text inside an image?](#73-why-should-you-avoid-putting-all-the-text-inside-an-image)
- [74: How do you write a fluid image that scales on mobile?](#74-how-do-you-write-a-fluid-image-that-scales-on-mobile)
- [75: How do you make a column stack on mobile in a fluid hybrid email?](#75-how-do-you-make-a-column-stack-on-mobile-in-a-fluid-hybrid-email)
- [76: What is MJML?](#76-what-is-mjml)
- [77: How do you compile MJML in Node.js?](#77-how-do-you-compile-mjml-in-nodejs)
- [78: What is React Email?](#78-what-is-react-email)
- [79: How do you render a React Email template in Node.js?](#79-how-do-you-render-a-react-email-template-in-nodejs)
- [80: How do MJML and React Email compare?](#80-how-do-mjml-and-react-email-compare)
- [81: What does the Tailwind component in React Email do?](#81-what-does-the-tailwind-component-in-react-email-do)
- [82: What is juice and when would you use it?](#82-what-is-juice-and-when-would-you-use-it)
- [83: How do you keep personalized content safe in an email template?](#83-how-do-you-keep-personalized-content-safe-in-an-email-template)
- [84: How do merge tags work in email?](#84-how-do-merge-tags-work-in-email)
- [85: How should you host images for email?](#85-how-should-you-host-images-for-email)
- [86: How do you make a message readable when images are blocked?](#86-how-do-you-make-a-message-readable-when-images-are-blocked)
- [87: What should a UTM-tagged link look like?](#87-what-should-a-utm-tagged-link-look-like)
- [88: What should the footer of a marketing email include?](#88-what-should-the-footer-of-a-marketing-email-include)
- [89: How do you publish an SPF record?](#89-how-do-you-publish-an-spf-record)
- [90: What does DKIM do and how is it set up?](#90-what-does-dkim-do-and-how-is-it-set-up)
- [91: What is a DMARC record?](#91-what-is-a-dmarc-record)
- [92: How do you add a one-click unsubscribe header in Node.js?](#92-how-do-you-add-a-one-click-unsubscribe-header-in-nodejs)
- [93: What is the difference between a hard bounce and a soft bounce?](#93-what-is-the-difference-between-a-hard-bounce-and-a-soft-bounce)
- [94: Why do you need a suppression list?](#94-why-do-you-need-a-suppression-list)
- [95: What spam complaint rate do Gmail and Yahoo expect?](#95-what-spam-complaint-rate-do-gmail-and-yahoo-expect)
- [96: How does a sender warm up a new domain or IP?](#96-how-does-a-sender-warm-up-a-new-domain-or-ip)
- [97: How do you test an email before sending it to customers?](#97-how-do-you-test-an-email-before-sending-it-to-customers)
- [98: How can you test sending locally in Node.js?](#98-how-can-you-test-sending-locally-in-nodejs)
- [99: How do you check that every image and link in a template works?](#99-how-do-you-check-that-every-image-and-link-in-a-template-works)
- [100: What makes a spam filter flag an email?](#100-what-makes-a-spam-filter-flag-an-email)

### Advanced Questions (101-150)

- [101: Why does classic Outlook for Windows behave so differently from browsers?](#101-why-does-classic-outlook-for-windows-behave-so-differently-from-browsers)
- [102: What are the main limits of the Word engine that affect template design?](#102-what-are-the-main-limits-of-the-word-engine-that-affect-template-design)
- [103: What does a typical email build pipeline look like?](#103-what-does-a-typical-email-build-pipeline-look-like)
- [104: Why is the check for conditional comments in a build pipeline useful?](#104-why-is-the-check-for-conditional-comments-in-a-build-pipeline-useful)
- [105: How would you design a reusable component library for email?](#105-how-would-you-design-a-reusable-component-library-for-email)
- [106: How does the Gmail image proxy affect email images?](#106-how-does-the-gmail-image-proxy-affect-email-images)
- [107: What does Apple Mail Privacy Protection change for email analytics?](#107-what-does-apple-mail-privacy-protection-change-for-email-analytics)
- [108: How do you handle a link that goes through a security scanner?](#108-how-do-you-handle-a-link-that-goes-through-a-security-scanner)
- [109: What is AMP for Email and what are its limits?](#109-what-is-amp-for-email-and-what-are-its-limits)
- [110: What are the security rules for email content?](#110-what-are-the-security-rules-for-email-content)
- [111: What is BIMI and what does it need?](#111-what-is-bimi-and-what-does-it-need)
- [112: How do you design a queue for sending large campaigns?](#112-how-do-you-design-a-queue-for-sending-large-campaigns)
- [113: Why is an idempotency key important for email sending?](#113-why-is-an-idempotency-key-important-for-email-sending)
- [114: How do bounce and complaint events reach your system?](#114-how-do-bounce-and-complaint-events-reach-your-system)
- [115: How do you send an email through Amazon SES from Node.js?](#115-how-do-you-send-an-email-through-amazon-ses-from-nodejs)
- [116: How do you separate marketing and transactional email?](#116-how-do-you-separate-marketing-and-transactional-email)
- [117: What is DMARC alignment and why does it matter?](#117-what-is-dmarc-alignment-and-why-does-it-matter)
- [118: Why does forwarding break SPF?](#118-why-does-forwarding-break-spf)
- [119: What is ARC?](#119-what-is-arc)
- [120: What are MTA-STS and TLS-RPT?](#120-what-are-mta-sts-and-tls-rpt)
- [121: How do you design a template so that it degrades well in the worst client?](#121-how-do-you-design-a-template-so-that-it-degrades-well-in-the-worst-client)
- [122: How do you decide which email clients to test first?](#122-how-do-you-decide-which-email-clients-to-test-first)
- [123: How do you implement visual regression tests for email?](#123-how-do-you-implement-visual-regression-tests-for-email)
- [124: Why does email text in Outlook for Windows sometimes get extra space below paragraphs?](#124-why-does-email-text-in-outlook-for-windows-sometimes-get-extra-space-below-paragraphs)
- [125: How do you handle right-to-left layouts?](#125-how-do-you-handle-right-to-left-layouts)
- [126: How do you handle text expansion in translated emails?](#126-how-do-you-handle-text-expansion-in-translated-emails)
- [127: How do you debug a layout problem that only appears in one Outlook version?](#127-how-do-you-debug-a-layout-problem-that-only-appears-in-one-outlook-version)
- [128: How do you debug a footer that is cut off in Gmail?](#128-how-do-you-debug-a-footer-that-is-cut-off-in-gmail)
- [129: How do you investigate a sudden drop in inbox placement?](#129-how-do-you-investigate-a-sudden-drop-in-inbox-placement)
- [130: How do you handle a campaign with missing images in many clients?](#130-how-do-you-handle-a-campaign-with-missing-images-in-many-clients)
- [131: How do you choose between a shared IP and a dedicated IP for sending?](#131-how-do-you-choose-between-a-shared-ip-and-a-dedicated-ip-for-sending)
- [132: How do ISPs throttle senders?](#132-how-do-isps-throttle-senders)
- [133: What is a feedback loop?](#133-what-is-a-feedback-loop)
- [134: How do you measure email performance without relying on opens?](#134-how-do-you-measure-email-performance-without-relying-on-opens)
- [135: How do you store consent for marketing email?](#135-how-do-you-store-consent-for-marketing-email)
- [136: How do you design the unsubscribe flow?](#136-how-do-you-design-the-unsubscribe-flow)
- [137: How do you design a template system that non-developers can edit?](#137-how-do-you-design-a-template-system-that-non-developers-can-edit)
- [138: What is a server-side email renderer, and why would you cache one?](#138-what-is-a-server-side-email-renderer-and-why-would-you-cache-one)
- [139: How do you handle CSS custom properties in email?](#139-how-do-you-handle-css-custom-properties-in-email)
- [140: How do you test that your template renders the same after a change?](#140-how-do-you-test-that-your-template-renders-the-same-after-a-change)
- [141: How do you write an end-to-end test for a send in Node.js?](#141-how-do-you-write-an-end-to-end-test-for-a-send-in-nodejs)
- [142: How do you measure the size of an email template?](#142-how-do-you-measure-the-size-of-an-email-template)
- [143: How do you deliver images efficiently for email?](#143-how-do-you-deliver-images-efficiently-for-email)
- [144: How do you add a calendar invite to an email in Node.js?](#144-how-do-you-add-a-calendar-invite-to-an-email-in-nodejs)
- [145: How do you keep screen reader users in mind when you use tables?](#145-how-do-you-keep-screen-reader-users-in-mind-when-you-use-tables)
- [146: What does a good email accessibility review check?](#146-what-does-a-good-email-accessibility-review-check)
- [147: What are the trade-offs of hand-written table emails versus MJML or React Email?](#147-what-are-the-trade-offs-of-hand-written-table-emails-versus-mjml-or-react-email)
- [148: How would you structure a team that ships many emails each week?](#148-how-would-you-structure-a-team-that-ships-many-emails-each-week)
- [149: How do you handle email links that expire, such as one-time login links?](#149-how-do-you-handle-email-links-that-expire-such-as-one-time-login-links)
- [150: How would you design the send path for a password reset email that must arrive within a minute?](#150-how-would-you-design-the-send-path-for-a-password-reset-email-that-must-arrive-within-a-minute)

---

# Easy Questions (1-50)

## 1: What is HTML email?

HTML email is an email message that is written in HTML and CSS, so it can have layout, colors, images and links. The receiving email client renders it, and each client has its own rendering engine and its own limits. Most HTML emails also include a plain text version so that the message still works when HTML is blocked or not rendered.

## 2: Why can't you build an email the same way you build a web page?

Email clients are not browsers. Many of them use old or partial rendering engines, and some clients strip or rewrite parts of the markup. Features like flexbox, grid, CSS variables and JavaScript are either missing or unreliable. Because of this, email layouts usually rely on tables, inline styles and a small set of CSS properties that work almost everywhere.

## 3: Why do email developers still use tables for layout?

Tables are the most reliable way to control layout across email clients. Classic Outlook for Windows uses the Word rendering engine, and Word handles tables far better than div-based layouts with margins, floats or flexbox. A table layout looks the same in most clients, so developers keep using them even though they are old-fashioned on the web.

## 4: What is a basic table structure for an email layout?

A common pattern is an outer table that covers the full width of the email, with an inner table of a fixed width, usually 600 pixels. Each table gets the attributes that reset spacing and borders, and the `role="presentation"` attribute so screen readers skip the table structure.

```html
<table
  role="presentation"
  width="100%"
  cellpadding="0"
  cellspacing="0"
  border="0"
>
  <tr>
    <td align="center" style="padding: 20px 0;">
      <table
        role="presentation"
        width="600"
        cellpadding="0"
        cellspacing="0"
        border="0"
        style="width: 600px; max-width: 600px;"
      >
        <tr>
          <td
            style="padding: 24px; font-family: Arial, sans-serif; font-size: 16px; color: #222222;"
          >
            Hello from a table-based email.
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>
```

## 5: What do cellpadding, cellspacing and border do on an email table?

These attributes are old HTML attributes that many email clients still read. `cellpadding="0"` removes the default space inside cells, `cellspacing="0"` removes the default space between cells, and `border="0"` removes the default border. Setting them explicitly avoids different default spacing in each client. Developers usually set them in addition to CSS padding and margin rules.

## 6: Why is 600 pixels the usual width for an email?

Most email previews and desktop clients show a message in a column that is about 600 to 650 pixels wide. A 600 pixel container fits well in those previews and also scales down on phones. It became a common standard because it renders well across desktop and mobile clients without horizontal scrolling.

## 7: What is inline CSS and why do email developers use it?

Inline CSS means putting styles directly in each element's `style` attribute. Many clients ignore or strip `<style>` blocks, especially in older versions or in webmail. Inline styles are the most reliable way to make sure a style is applied. The downside is that the markup gets longer, so many teams write styles in a stylesheet and inline them during the build.

```html
<p
  style="margin: 0 0 16px 0; font-size: 16px; line-height: 24px; color: #333333;"
>
  This paragraph carries its own styles.
</p>
```

## 8: Why might a style block in the head of an email not work?

Some clients remove or limit `<style>` elements. Gmail keeps head styles in most cases, but it can still drop some rules, and older Outlook versions ignore many selectors. A style block is useful for things like media queries, but base styles should be inline so the email looks right even when the block is ignored.

## 9: How do you center an email container?

The safest way is to use a table with `align="center"` on the wrapping cell, and a fixed width on the inner table. Using `margin: 0 auto` on a div works in many clients but not in classic Outlook for Windows. A table-based center is the approach that works across the whole range of clients.

## 10: Why should an email have a doctype and a lang attribute?

A doctype tells the client how to parse the document. Many email developers use the XHTML 1.0 Transitional doctype because it is what Outlook for Windows expects, and HTML5 works in most other clients. The `lang` attribute tells screen readers and spell checkers which language the message uses, which matters for accessibility.

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html lang="en" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <title>Welcome</title>
  </head>
  <body>
    <!-- content -->
  </body>
</html>
```

## 11: What is the viewport meta tag used for in an email?

The viewport tag tells mobile clients to render the email at device width instead of zooming out to fit a desktop-sized page. Without it, a 600 pixel email can look tiny on a phone. Most responsive email templates include `<meta name="viewport" content="width=device-width, initial-scale=1">` in the head.

## 12: What is preheader text?

Preheader text is the short snippet that some clients show next to the subject line in the inbox. Developers add it as a hidden block at the top of the body. The text is hidden from the message itself, but the inbox still shows it as a preview.

```html
<div style="display: none; max-height: 0px; overflow: hidden; mso-hide: all;">
  Your order has shipped and arrives on Friday.
</div>
```

## 13: Why do email images often need display block?

Images are inline elements by default, which adds a small gap under them because of the text baseline. Setting `display: block` removes that gap, so a table cell holding the image has no extra space. Developers usually pair it with `border: 0` and `line-height: 0` on the cell when they need exact spacing.

## 14: What does the alt attribute do in an email image?

The `alt` text is shown when the client blocks images, which Outlook and Gmail do by default for many senders. It also helps screen reader users understand what an image shows. Good alt text describes the purpose of the image, such as "Order shipped", not just the file name.

```html
<img
  src="https://cdn.example.com/banner.png"
  width="600"
  height="200"
  alt="Your order has shipped"
  style="display: block; width: 100%; max-width: 600px; height: auto; border: 0;"
/>
```

## 15: Why should you set width and height attributes on email images?

Some clients do not read CSS sizes before the image loads, so the layout jumps around. Setting the `width` and `height` attributes reserves the space and keeps the layout stable. Outlook for Windows also reads the `width` attribute more reliably than CSS width when it decides how large a cell should be.

## 16: What is a bulletproof button?

A bulletproof button is a call to action that looks like a button in every client, including those that do not support `border-radius` or `padding` on links. The simple version uses a table cell with a background color and a link inside it. Outlook for Windows needs a VML version for rounded corners, which is covered in a later question.

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0">
  <tr>
    <td align="center" bgcolor="#1a73e8" style="border-radius: 6px;">
      <a
        href="https://example.com/offer"
        style="display: inline-block; padding: 12px 24px; font-family: Arial, sans-serif; font-size: 16px; color: #ffffff; text-decoration: none;"
      >
        View offer
      </a>
    </td>
  </tr>
</table>
```

## 17: What is the difference between the width attribute and the width CSS property?

The `width` attribute is an HTML attribute with a number, and it is read by almost every client, including Outlook for Windows. The CSS `width` property is more flexible, but some clients ignore it on tables and images. Many email templates set both: the attribute for the layout and the CSS for media query overrides.

## 18: Why does the email body usually get margin 0 and padding 0?

Browsers and clients add default margins to the body, which create white space at the edges of the message. Setting `margin: 0` and `padding: 0` on the body and the outer table gives the template control over spacing. Many templates also set `width: 100%` on the body so the background color fills the whole window.

## 19: How do you set a font for an email?

Set `font-family` with a stack of fonts that are installed on most devices, ending with a generic family. Common choices are Arial, Helvetica and Georgia. Web fonts can be loaded in some clients, but the stack should still work if they are not.

```html
<td
  style="font-family: Arial, Helvetica, sans-serif; font-size: 16px; line-height: 24px; color: #222222;"
>
  Text with a safe font stack.
</td>
```

## 20: What is a multipart email?

A multipart email contains more than one version of the same message, usually a plain text version and an HTML version. The client picks the best version it can display. The content type for this is `multipart/alternative`, and most sending libraries build it for you when you pass both `text` and `html`.

## 21: Why send a plain text version with an HTML email?

Some users read email in plain text, some clients block HTML, and spam filters look at the balance between HTML and text. A plain text part keeps the message readable and can help deliverability. Developers usually generate the text version from the same content so the two stay in sync.

## 22: Which CSS properties are generally safe to use in email?

Properties like `color`, `background-color`, `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `padding`, `margin` on td and p elements, `border` on tables and cells, and `text-decoration` are widely supported. Properties like `display: flex`, `grid`, `position`, CSS variables and `transform` should be avoided or used only with fallbacks. Checking a support table before you use a property is a good habit.

## 23: Do web fonts work in email?

Web fonts loaded with `@font-face` and a link to a font file work in Apple Mail and most iOS clients. Gmail does not load them, and Outlook for Windows ignores them. A font stack with Arial or Georgia as a fallback keeps the message readable in every client.

## 24: What is a hybrid email?

A hybrid email is built to look right in both table-based and modern layouts. Outlook for Windows gets a table version, and clients that support modern CSS get a more flexible layout with media queries. The goal is one template that works everywhere, without a separate email for each client.

## 25: What is a responsive email?

A responsive email changes its layout when the screen is narrow, usually below 600 pixels. Columns stack on top of each other, images become full width and text gets a larger tap target. Media queries in a style block do this for clients that support them, and the fallback is that the desktop layout still reads well.

## 26: What is a basic media query for a responsive email?

A media query inside a style block lets you override the layout on small screens. The selector needs class names, because inline styles cannot be overridden by media queries unless you use `!important`.

```html
<style>
  @media only screen and (max-width: 600px) {
    .container {
      width: 100% !important;
    }
    .stack {
      display: block !important;
      width: 100% !important;
    }
    .full-img {
      width: 100% !important;
      height: auto !important;
    }
  }
</style>
```

## 27: How do line-height values behave in email?

Unitless line height and pixel values are both common. Outlook for Windows can render unitless values differently, so many developers set `line-height` in pixels, for example `24px`. Setting `mso-line-height-rule: exactly` is a common addition for Outlook when you need exact line heights.

## 28: Why avoid using div elements for the whole layout?

Divs work in modern clients, but classic Outlook for Windows does not handle block-level spacing, margins and floats the way browsers do. Table layouts are more predictable there. Divs are still fine for small pieces of content inside a table cell, such as a block for the preheader or a hybrid column.

## 29: What is the bgcolor attribute and why use it?

The `bgcolor` attribute sets the background color on a table or cell. Some clients read it when they ignore CSS background colors on table cells, so many developers set both the attribute and `background-color` in the style. Setting both is a simple fallback that costs almost nothing.

## 30: Why should you avoid the center element?

The `<center>` element is deprecated in HTML. It still works in most email clients, but it adds no value over `align="center"` on a table cell or `text-align: center` in a style. Modern templates use `align` or `text-align`, which is more predictable across clients.

## 31: How do you add space between elements in an email?

Use padding on table cells or paragraphs. Some developers use empty spacer rows or spacer images, but these add extra markup and images that can be blocked. Padding on the cell is simpler, and it does not depend on image loading.

## 32: What is an email client?

An email client is the software or web app that shows the message to the reader. Examples include Gmail, Outlook.com, Apple Mail on iPhone and Mac, Outlook for Windows, Yahoo Mail and Samsung Mail. Each client has its own rendering engine, which is why the same HTML can look different across them.

## 33: What is the difference between classic Outlook for Windows and the new Outlook?

Classic Outlook for Windows, including Outlook 2016, 2019, 2021 and classic Outlook for Microsoft 365, renders HTML with the Microsoft Word engine. The new Outlook for Windows uses a browser-based rendering engine instead, so it supports more modern CSS. Developers still need to test both, because older versions remain in use in many companies.

## 34: What does the charset meta tag do?

It tells the client which character encoding the HTML uses. UTF-8 is the usual choice because it supports emoji, accented letters and other scripts. Without it, characters can show as question marks or strange symbols.

## 35: How do you make sure links are easy to see in an email?

Gmail and some other clients add their own link styles, so it is safer to set the color and underline on each link with inline styles. Keep link text clear, such as "View your order" rather than "Click here". Good link text also helps accessibility and makes the call to action easier to understand.

## 36: What is the role of the title element in an email?

The title is the document title that some clients show in their window or tab when the message is opened in a browser. It is not shown in the message body. Many developers set it to the subject line or a short description so the message has a name in its metadata.

## 37: Why do email designers prefer px for font sizes?

Pixels give the same size in most clients, while em and rem values depend on inherited sizes, which can differ between clients. Pixel values are simpler to predict and test. Many teams still use rem or percent for accessibility, but keep the body text at least 14 to 16 pixels.

## 38: Why should you set display none on hidden elements carefully?

Some clients ignore `display: none`, and others remove hidden content that you want to keep. The preheader technique relies on this, so developers test it in each client. Adding `mso-hide: all` in Outlook for Windows hides the element there.

## 39: What is mso-hide and what does it do?

`mso-hide: all` is an Outlook specific style that hides an element in Outlook for Windows. It is often used on preheader text, so the preview text is not shown twice in the message body. It is ignored by other clients, which is fine because they use the `display: none` rule.

## 40: What is the valign attribute used for in a table cell?

The `valign` attribute sets vertical alignment inside a cell, for example `valign="middle"`. The CSS version is `vertical-align`. Outlook for Windows reads the attribute reliably, so many developers set both.

## 41: What is the difference between the align attribute and text-align?

`align` is an HTML attribute on elements like `td` and `table`. `text-align` is the CSS property for aligning text inside an element. Both are commonly used in email, and using them together gives the best support in old and new clients.

## 42: Why put padding on a td rather than a margin?

Margins on table cells are unreliable in several clients, especially Outlook for Windows. Padding on the cell is supported almost everywhere and keeps the spacing inside the cell's background, which matters when the cell has a background color. Padding is the standard way to set spacing in table-based layouts.

## 43: Why is the 102 KB size limit important for email?

Gmail clips messages larger than about 102 KB and shows a "View entire message" link at the bottom. Clipping can hide the footer, unsubscribe link or legal text. Keeping the HTML small, with images hosted on a server and not embedded, avoids clipping.

## 44: Should you embed images in an email?

Embedding images as base64 data is not reliable. Many clients block or strip data URIs, and the file size grows quickly. Hosting images on an HTTPS server and linking to them with absolute URLs is the standard approach.

## 45: Which image formats are safe to use in email?

PNG, JPEG and GIF are the safest formats. SVG is not supported in Outlook for Windows or Gmail, and WebP and AVIF are not reliable in Outlook. Animated GIF works in most clients, but Outlook for Windows shows only the first frame.

## 46: What is an open tracking pixel?

A tracking pixel is a tiny image that the email loads from your server, so the server learns when the message was opened. Apple Mail Privacy Protection loads images in the background, so opens can be overcounted. Many teams now treat open rates as less reliable and look at clicks and other signals instead.

## 47: What is a text direction attribute used for in email?

The `dir` attribute sets the reading direction, such as `dir="rtl"` for Arabic or Hebrew. It applies to the whole document or a single element. Setting it correctly makes the message readable for right-to-left languages.

## 48: How do you send an HTML email with Node.js?

Nodemailer is a common choice. You create a transporter with your SMTP settings and call `sendMail` with an HTML string and a plain text string. The example uses a local SMTP server, but the same code works with any SMTP provider.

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

await transporter.sendMail({
  from: '"Shop" <orders@example.com>',
  to: "customer@example.org",
  subject: "Your order has shipped",
  text: "Your order has shipped and arrives on Friday.",
  html: "<p>Your order has shipped and arrives on Friday.</p>",
});
```

## 49: Why do email designers use a preview of their template in a browser?

A browser preview is fast and useful for checking the structure, spacing and text, but it does not show how email clients render the code. Developers use it during development, then check the final email in real clients. Browser previews hide problems like Outlook spacing and Gmail style stripping.

## 50: What is a responsive email in one sentence?

A responsive email is a message whose layout changes to fit small screens, usually with media queries that stack columns and resize images. It is built on a table structure so that clients without media query support still show a readable layout.

# Moderate Questions (51-100)

## 51: What are MSO conditional comments?

MSO conditional comments are HTML comments that only Microsoft Outlook reads. The `mso` name comes from Microsoft Office. They let you add markup or styles for Outlook for Windows without affecting other clients. Most of them are written as `<!--[if mso]>` followed by `<![endif]-->`.

## 52: How do you write markup that only Outlook sees?

Wrap the markup in an `if mso` conditional comment. Other clients treat it as a comment and skip it. This is the usual way to add table code, VML, or fixes that are needed only in classic Outlook for Windows.

```html
<!--[if mso]>
<table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0">
  <tr>
    <td>
<![endif]-->
<div style="max-width: 600px; margin: 0 auto;">
  Content that works everywhere.
</div>
<!--[if mso]>
    </td>
  </tr>
</table>
<![endif]-->
```

## 53: How do you show markup to every client except Outlook?

Use the `if !mso` form. The trick is to open the comment, then close it on the other side of the markup, so other clients see the content as normal code. Classic Outlook sees the markup inside the conditional comment as a comment and skips it.

```html
<!--[if !mso]><!-->
<div class="modern-only">Shown in clients that are not classic Outlook.</div>
<!--<![endif]-->
```

## 54: What is a ghost table in a hybrid email?

A ghost table is a table that only Outlook sees, used to create columns that stack on mobile in other clients. The layout uses `div` elements with `display: inline-block` for modern clients, and the ghost table holds the same content side by side in Outlook. The width of the column is set in the table cells, so Outlook shows the columns at the right width.

```html
<!--[if mso]>
<table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0">
  <tr>
    <td width="300" valign="top">
<![endif]-->
<div
  style="display: inline-block; width: 100%; max-width: 300px; vertical-align: top;"
>
  Left column
</div>
<!--[if mso]>
    </td>
    <td width="300" valign="top">
<![endif]-->
<div
  style="display: inline-block; width: 100%; max-width: 300px; vertical-align: top;"
>
  Right column
</div>
<!--[if mso]>
    </td>
  </tr>
</table>
<![endif]-->
```

## 55: What is VML and why is it used in email?

VML is Vector Markup Language, an older Microsoft format for drawing shapes. Classic Outlook for Windows cannot render `border-radius` on a button, so developers use VML shapes such as `v:roundrect` to draw a rounded button. Other clients ignore VML and show the HTML fallback.

## 56: How do you write a bulletproof rounded button for Outlook?

You combine a VML `roundrect` for Outlook with a standard link for other clients. The VML needs the `v` and `w` namespaces declared on the html element. The `v:textbox` holds the label and sets the text style.

```html
<!--[if mso]>
  <v:roundrect
    xmlns:v="urn:schemas-microsoft-com:vml"
    xmlns:w="urn:schemas-microsoft-com:office:word"
    href="https://example.com/offer"
    style="height:44px;v-text-anchor:middle;width:200px;"
    arcsize="14%"
    stroke="f"
    fillcolor="#1a73e8"
  >
    <w:anchorlock />
    <center
      style="color:#ffffff;font-family:Arial,sans-serif;font-size:16px;font-weight:bold;"
    >
      View offer
    </center>
  </v:roundrect>
<![endif]-->
<!--[if !mso]><!-->
<a
  href="https://example.com/offer"
  style="background-color:#1a73e8;border-radius:6px;color:#ffffff;display:inline-block;font-family:Arial,sans-serif;font-size:16px;font-weight:bold;line-height:44px;text-align:center;text-decoration:none;width:200px;"
  >View offer</a
>
<!--<![endif]-->
```

## 57: What is the OfficeDocumentSettings block and why do templates include it?

The `o:OfficeDocumentSettings` block sets the pixels per inch to 96 and allows PNG images. Without it, some Windows setups with higher display scaling render images at the wrong size in Outlook. Templates often place it in an `mso` conditional comment in the head.

```html
<!--[if mso]>
  <xml>
    <o:OfficeDocumentSettings>
      <o:AllowPNG />
      <o:PixelsPerInch>96</o:PixelsPerInch>
    </o:OfficeDocumentSettings>
  </xml>
<![endif]-->
```

## 58: How do you add a background image that Outlook shows?

Classic Outlook ignores the CSS `background-image` on most elements. The fix is a VML rectangle with a fill that uses the image, placed behind the content, with the HTML background as a fallback for other clients. The `v:rect` element with `v:fill type="tile"` is the common pattern.

```html
<!--[if gte mso 9]>
<v:rect xmlns:v="urn:schemas-microsoft-com:vml" fill="true" stroke="false" style="width:600px;height:300px;">
  <v:fill type="tile" src="https://cdn.example.com/hero.jpg" color="#1a73e8" />
  <v:textbox inset="0,0,0,0">
<![endif]-->
<div
  style="background-image: url('https://cdn.example.com/hero.jpg'); background-color: #1a73e8; background-size: cover; height: 300px;"
>
  Hero content
</div>
<!--[if gte mso 9]>
  </v:textbox>
</v:rect>
<![endif]-->
```

## 59: Why do images look blurry in some Outlook versions?

Outlook can scale images with low quality resampling, especially when you set a width that differs from the file's real pixel size. The fix is to export the image at the size it appears, or at 2x for retina screens, and set the width and height attributes to the display size. Some teams also add the `-ms-interpolation-mode: bicubic` style for resized images in older clients.

## 60: How do you remove the extra space Outlook adds around tables?

Outlook adds default spacing around tables through the `mso-table-lspace` and `mso-table-rspace` properties. Setting them to zero on tables removes the extra space. This is a common fix in templates for Outlook, and it is ignored by other clients.

```html
<table
  role="presentation"
  width="600"
  cellpadding="0"
  cellspacing="0"
  border="0"
  style="mso-table-lspace: 0pt; mso-table-rspace: 0pt; border-collapse: collapse;"
>
  <tr>
    <td>Table content</td>
  </tr>
</table>
```

## 61: What does mso-line-height-rule do?

`mso-line-height-rule: exactly` tells Outlook for Windows to use the line height exactly as you set it. Without it, Outlook may add extra space between lines, especially with large fonts. Developers set it on text blocks where spacing matters.

## 62: Why must media query overrides use important?

An inline style has a higher priority than a style block rule, so a media query that sets `width: 100%` will be overridden by an inline `width: 600px`. Adding `!important` in the media query gives it the power to win. Use it only in the media query, because it can make the base styles harder to change later.

## 63: How do you write a dark mode style that uses prefers-color-scheme?

Apple Mail and several other clients support the `prefers-color-scheme` media query. The light styles are the default, and the dark styles are placed inside the media query. Gmail does not support this query, so the light styles must still work there.

```html
<style>
  @media (prefers-color-scheme: dark) {
    .email-body {
      background-color: #1c1c1e !important;
    }
    .email-text {
      color: #f2f2f7 !important;
    }
  }
</style>
```

## 64: How does Gmail handle dark mode?

Gmail does not support `prefers-color-scheme` in email, so it cannot read your dark styles. When the user has Gmail set to dark mode, Gmail applies its own color inversion and can change text and background colors. Designers handle this by using neutral colors, avoiding pure white and pure black, and using transparent PNG logos with an outline or a light background shape so the logo still shows.

## 65: How does Outlook.com change colors in dark mode?

Outlook.com and the Outlook app can invert colors automatically. Developers use attribute selectors such as `[data-ogsc]` and `[data-ogsb]` to target styles for these apps. These selectors are not part of an official standard, so keep the fallback design good enough to work without them.

```html
<style>
  [data-ogsc] .email-text {
    color: #f2f2f7 !important;
  }
  [data-ogsb] .email-bg {
    background-color: #1c1c1e !important;
  }
</style>
```

## 66: What is the color-scheme meta tag used for?

The `color-scheme` meta tag and the `supported-color-schemes` meta tag tell some clients that the message has both light and dark designs. Apple Mail uses the tag to decide how to show the message. Gmail and Outlook do not use it in the same way, so it is a helper, not a complete dark mode solution.

```html
<meta name="color-scheme" content="light dark" />
<meta name="supported-color-schemes" content="light dark" />
```

## 67: How do you handle a logo that has a dark background in dark mode?

Logos with dark text or a dark background can disappear on a dark background in some clients. A common fix is to add a light background behind the logo, or to show a second version of the logo with light colors in dark mode. The second version is shown with a media query in Apple Mail, and the solution works best when the light version is also acceptable in light mode.

## 68: What is the color-scheme CSS property and does it help in email?

The `color-scheme` CSS property tells the browser that an element can be shown in light or dark colors. It is supported in some clients, but it is not reliable across email. Most email developers use the media query and the attribute selectors instead, and they test the result in each target client.

## 69: How should you choose colors for dark mode?

Avoid pure black and pure white, because they create strong contrast that can be hard to read. Use softer backgrounds like dark gray and off-white text, and check the contrast of every text and background pair. Inverted colors in Gmail or Outlook can change your brand colors, so test brand logos and buttons before sending.

## 70: How do accessible contrast rules apply to email?

WCAG 2.2 AA requires a contrast ratio of at least 4.5 to 1 for normal text and 3 to 1 for large text. Email colors should follow the same rule, especially for body text, links and buttons. Check the contrast of text against the background, and remember that dark mode can change those colors.

## 71: Why do email headings need semantic markup?

Screen readers can jump between headings to help users skim the message. Many email templates use table cells with large font sizes and no heading tags, which hides the structure from assistive tech. Use `h1` or `h2` tags with inline styles where it makes sense, and keep the heading order logical.

```html
<h1
  style="margin: 0 0 16px 0; font-family: Arial, sans-serif; font-size: 24px; line-height: 32px; color: #222222;"
>
  Your order has shipped
</h1>
```

## 72: How should you use alt text for decorative images?

Decorative images, such as a thin divider or a background pattern, should use an empty alt attribute, `alt=""`. That tells screen readers to skip the image. Informational images need descriptive alt text, and images that contain text should repeat that text in alt.

## 73: Why should you avoid putting all the text inside an image?

Text inside images is not selectable, does not scale, and is blocked when images are off. Screen readers cannot read it unless the alt text repeats it. Keep important text as real HTML text and use images for logos, product photos and decoration.

## 74: How do you write a fluid image that scales on mobile?

Set `width: 100%` and `max-width` on the image, and set `height: auto` so the image keeps its shape. Keep the `width` attribute for Outlook, which ignores max-width. This gives a full width image on phones and a fixed width on desktop.

```html
<img
  src="https://cdn.example.com/hero.png"
  width="600"
  alt="Summer sale"
  style="display: block; width: 100%; max-width: 600px; height: auto; border: 0;"
/>
```

## 75: How do you make a column stack on mobile in a fluid hybrid email?

Give the columns a class in the media query and set `display: block` with `width: 100%` on small screens. Outlook uses the ghost table, which does not stack, so the columns stay side by side there. The modern clients use the inline-block divs, which stack below 600 pixels.

```html
<style>
  @media only screen and (max-width: 600px) {
    .column {
      display: block !important;
      width: 100% !important;
      max-width: 100% !important;
    }
  }
</style>
```

## 76: What is MJML?

MJML is a markup language that compiles to responsive HTML email. You write components such as `mj-section`, `mj-column` and `mj-text`, and the compiler builds the table layout, the media queries and the Outlook fixes for you. It is open source and has a large set of ready components.

## 77: How do you compile MJML in Node.js?

The `mjml` npm package has a function that turns MJML into HTML. The result includes an `errors` array when the markup is not valid, and the `validationLevel` option controls how strict the check is. Compile during the build, not at send time, if you want stable output.

```javascript
import mjml2html from "mjml";

const source = `
<mjml>
  <mj-body>
    <mj-section>
      <mj-column>
        <mj-text font-size="18px">Thanks for your order.</mj-text>
        <mj-button href="https://example.com/orders">View order</mj-button>
      </mj-column>
    </mj-section>
  </mj-body>
</mjml>`;

const { html, errors } = mjml2html(source, { validationLevel: "soft" });

if (errors.length > 0) {
  console.warn("MJML warnings:", errors);
}

console.log(html.length, "bytes of HTML");
```

## 78: What is React Email?

React Email is a set of React components for building email templates. You write JSX components such as `Html`, `Section`, `Text` and `Button`, and the library renders them to email-safe HTML with tables and inline styles. It fits teams that already write React and want to reuse code from web projects.

## 79: How do you render a React Email template in Node.js?

Use the `render` function from `@react-email/render`, which is also re-exported by `@react-email/components`. Recent versions return a promise, so call it with `await`. The output is a string you can send with any mail library.

```javascript
import {
  Html,
  Head,
  Body,
  Container,
  Text,
  Button,
} from "@react-email/components";
import { render } from "@react-email/render";

function WelcomeEmail({ name }) {
  return (
    <Html lang="en">
      <Head />
      <Body
        style={{ backgroundColor: "#f6f6f6", fontFamily: "Arial, sans-serif" }}
      >
        <Container style={{ backgroundColor: "#ffffff", padding: "24px" }}>
          <Text style={{ fontSize: "16px", color: "#222222" }}>
            Hi {name}, welcome aboard.
          </Text>
          <Button
            href="https://example.com/start"
            style={{
              backgroundColor: "#1a73e8",
              color: "#ffffff",
              padding: "12px 24px",
            }}
          >
            Get started
          </Button>
        </Container>
      </Body>
    </Html>
  );
}

const html = await render(<WelcomeEmail name="Sam" />);
```

## 80: How do MJML and React Email compare?

MJML has its own markup language, and it is simple for designers who do not write code. React Email uses JSX, so it fits teams that already use React and can share components and data types with the app. Both produce tables and Outlook fixes, but the React approach adds a build step and a dependency on the React ecosystem.

## 81: What does the Tailwind component in React Email do?

It lets you write Tailwind utility classes in templates, then converts them to inline styles when the email is rendered. This keeps the authoring experience familiar, while the output still uses inline styles that email clients can read. Check the generated HTML for classes that the converter does not support, because they may be dropped.

## 82: What is juice and when would you use it?

Juice is a Node.js library that moves CSS rules from a style block into inline style attributes. Teams use it when they write normal HTML with a stylesheet and want inline output for email. It can keep media queries in the head, which is what responsive email needs.

```javascript
import juice from "juice";

const html = `
<html>
  <head>
    <style>
      p { color: #222222; font-size: 16px; }
      @media only screen and (max-width: 600px) { p { font-size: 14px; } }
    </style>
  </head>
  <body><p>Hello</p></body>
</html>`;

const inlined = juice(html, { preserveMediaQueries: true });
```

## 83: How do you keep personalized content safe in an email template?

Escape values that come from users before you put them into the HTML. Without escaping, a name like `<script>` or an attribute break can change the layout or inject unwanted markup. Email clients block scripts, but broken markup and HTML injection still cause real bugs.

```javascript
function escapeHtml(value) {
  return String(value)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

const name = escapeHtml('<img src=x onerror="alert(1)">');
```

## 84: How do merge tags work in email?

A merge tag is a placeholder, such as `{{first_name}}`, that the sending system replaces with data for each recipient. Good systems support fallback values, so a missing name shows "there" instead of an empty string. Always test the template with missing data, not only with a complete record.

## 85: How should you host images for email?

Host images on HTTPS with a CDN, and use absolute URLs. Avoid redirects, login pages and cookies, because clients fetch images without sessions. Use file names that change when the file changes, so updated images are not hidden by old cache entries.

## 86: How do you make a message readable when images are blocked?

Use live text for the main message, alt text for images, and background colors on table cells so the layout still has structure. The call to action should work as a text link too. Test the message with images turned off, which is the default in Outlook for many senders.

## 87: What should a UTM-tagged link look like?

UTM parameters are query strings such as `utm_source`, `utm_medium` and `utm_campaign` that analytics tools read. They should be added to every outgoing link in a consistent format, so reports stay clean. Keep them lowercase and avoid spaces, and document the values your team uses.

```html
<a
  href="https://example.com/sale?utm_source=newsletter&amp;utm_medium=email&amp;utm_campaign=summer_sale"
  >Shop the sale</a
>
```

## 88: What should the footer of a marketing email include?

Most regions require a clear way to unsubscribe, a physical postal address for commercial email, and a reason the reader is getting the message. Under the US CAN-SPAM Act and EU rules such as GDPR and the ePrivacy directive, requirements vary by region and consent type. Put the unsubscribe link in the footer and make it work within the timing the law and the mailbox providers expect.

## 89: How do you publish an SPF record?

SPF is a DNS TXT record that lists the servers allowed to send mail for your domain. The record should include your mail provider and nothing that is not used, because each lookup adds to the limit of 10 DNS lookups. Keep it to one SPF record per domain.

```text
example.com.  TXT  "v=spf1 include:_spf.example-esp.com -all"
```

## 90: What does DKIM do and how is it set up?

DKIM signs each message with a private key, and the receiver checks the signature with a public key that you publish in DNS. The signature proves the message was not changed in transit and that your domain signed it. Your sending service gives you a selector and a public key, and you add them as a TXT record.

```text
selector1._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkqh..."
```

## 91: What is a DMARC record?

DMARC tells receivers what to do when SPF or DKIM fails for your domain, and where to send reports. You start with `p=none` to collect data, then move to `quarantine` or `reject` once your senders are all aligned. A DMARC record needs SPF or DKIM to pass with a domain that matches the From address.

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com; adkim=r; aspf=r"
```

## 92: How do you add a one-click unsubscribe header in Node.js?

Mailbox providers such as Gmail and Yahoo expect bulk senders to support one-click unsubscribe. The `List-Unsubscribe` header points to an unsubscribe URL or mailto address, and `List-Unsubscribe-Post` tells the receiver that a POST request will unsubscribe the user. You send the headers with every marketing message.

```javascript
await transporter.sendMail({
  from: '"Shop" <news@example.com>',
  to: "reader@example.org",
  subject: "New arrivals",
  html: "<p>New arrivals this week.</p>",
  headers: {
    "List-Unsubscribe":
      "<https://example.com/unsubscribe?u=abc123>, <mailto:unsubscribe@example.com>",
    "List-Unsubscribe-Post": "List-Unsubscribe=One-Click",
  },
});
```

## 93: What is the difference between a hard bounce and a soft bounce?

A hard bounce means the address does not exist or the domain is invalid, so you should remove it from your list right away. A soft bounce is temporary, such as a full mailbox or a server that is down, so you retry for a limited time. Sending to hard bounced addresses hurts your sender reputation.

## 94: Why do you need a suppression list?

A suppression list holds addresses that must not receive email, such as unsubscribed users, hard bounces and spam complaints. Checking it before every send protects your reputation and meets legal rules for opt-outs. It must be shared across all campaigns and transactional streams that send to those addresses.

## 95: What spam complaint rate do Gmail and Yahoo expect?

Google's bulk sender guidance says the user-reported spam rate should stay below 0.3 percent and should be kept as low as possible, ideally under 0.1 percent. Sending to old or unengaged lists raises complaints. Keep the list clean, make unsubscribe easy, and remove people who have not opened in a long time.

## 96: How does a sender warm up a new domain or IP?

Warm-up means sending small volumes first, then increasing them over days or weeks, so mailbox providers learn that the sender is real. Start with the most engaged subscribers, watch bounce and complaint rates, and slow down if they rise. Sudden spikes from a new sender are a common reason for blocks.

## 97: How do you test an email before sending it to customers?

Send the message to test accounts across major clients, such as Gmail on web and mobile, Outlook for Windows, Outlook.com, Apple Mail on iPhone and Mac, and Yahoo Mail. Check images, links, dark mode and mobile layout. Preview tools like Litmus and Email on Acid can show screenshots of many clients in one place.

## 98: How can you test sending locally in Node.js?

Mailpit is a local mail server that catches messages and shows them in a web interface. You point nodemailer at its SMTP port, which is 1025 by default, and check the output in your browser. This lets you test templates without sending to real inboxes.

```javascript
import nodemailer from "nodemailer";

const local = nodemailer.createTransport({
  host: "localhost",
  port: 1025,
  secure: false,
});

await local.sendMail({
  from: "test@example.com",
  to: "dev@example.com",
  subject: "Local test",
  html: "<p>This message stays on your machine.</p>",
});
```

## 99: How do you check that every image and link in a template works?

A small Node.js script can read the HTML, collect the image and link URLs, and request each one. It reports any URL that returns an error or a redirect. Run it in the build or in CI so broken links are caught before the campaign goes out.

```javascript
import * as cheerio from "cheerio";

export async function checkUrls(html) {
  const $ = cheerio.load(html);
  const urls = [
    ...$("img[src]")
      .map((_, el) => $(el).attr("src"))
      .get(),
    ...$("a[href^='https://']")
      .map((_, el) => $(el).attr("href"))
      .get(),
  ];

  const results = await Promise.all(
    [...new Set(urls)].map(async (url) => {
      const res = await fetch(url, { method: "HEAD", redirect: "manual" });
      return { url, status: res.status, ok: res.status === 200 };
    }),
  );

  return results.filter((r) => !r.ok);
}
```

## 100: What makes a spam filter flag an email?

Spam filters look at many signals, including authentication results, sender reputation, the ratio of images to text, link domains, and the complaint rate. Words like "free" are a small factor, not the main one. Tools like Mail-Tester can give a score for a test message, but they do not show the full set of signals that Gmail or Outlook use.

# Advanced Questions (101-150)

## 101: Why does classic Outlook for Windows behave so differently from browsers?

Classic Outlook uses Microsoft Word's layout engine to draw HTML, not a browser engine. Word has its own model for tables, fonts, line boxes and images, so it ignores or misreads many CSS features like max-width, float, background images, and most box model rules on divs. Because of this, the fixes are built around tables, width attributes and VML, not around standards-based CSS.

## 102: What are the main limits of the Word engine that affect template design?

Word does not support max-width on most elements, flexbox, grid, CSS variables, background images on most elements, and many pseudo-classes. It also adds its own paragraph spacing and line height rules around table cells. Designers set explicit widths, use VML for images behind content, and keep spacing in padding on table cells.

## 103: What does a typical email build pipeline look like?

A pipeline usually takes source templates, renders them to HTML, inlines CSS, minifies the result while keeping conditional comments, checks links and images, then stores the final HTML as an artifact. Each step should be deterministic so the same input always gives the same output. Tests run against the output, not the source, because the output is what clients receive.

```javascript
import { readFile, writeFile } from "node:fs/promises";
import juice from "juice";

export async function buildEmail(srcPath, outPath) {
  const source = await readFile(srcPath, "utf8");
  const inlined = juice(source, { preserveMediaQueries: true });

  if (!inlined.includes("<!--[if mso]>")) {
    throw new Error("Outlook conditional comments were removed during build");
  }

  await writeFile(outPath, inlined, "utf8");
  return outPath;
}
```

## 104: Why is the check for conditional comments in a build pipeline useful?

Some minifiers and inliners strip HTML comments by default, and that removes the Outlook-only fixes without any error. A build check like the one above catches the problem before a campaign ships. Writing these checks is cheaper than finding a broken layout after a send.

## 105: How would you design a reusable component library for email?

Build small components, such as a header, a two-column block and a button, that take typed props and return table markup with inline styles. Each component has its own tests and its own Outlook fixes, so a fix applies everywhere it is used. The trade-off is that components add abstraction, and a designer may need to read the code to understand what the layout does.

## 106: How does the Gmail image proxy affect email images?

Gmail loads images through its own proxy and caches them on Google servers. A dynamic image that changes after the first load may show the old version for many users. The proxy also hides the real IP address of the reader and rewrites image URLs, so tracking that depends on image loads is less accurate.

## 107: What does Apple Mail Privacy Protection change for email analytics?

Apple Mail Privacy Protection loads remote content in the background for Apple Mail users, even if they do not open the message. Opens look higher than they are, and location and device data are hidden. Teams that depend on open rates need to adjust their metrics, use clicks and conversions, and avoid making decisions on opens alone.

## 108: How do you handle a link that goes through a security scanner?

Microsoft Defender Safe Links and similar tools in corporate mail can rewrite URLs and open them in the background to check them. This can count as a click for tracking and can use up a one-time token. Magic links and one-time reset links need a short expiry, a confirmation page, and protection against automatic visits.

## 109: What is AMP for Email and what are its limits?

AMP for Email lets a message include interactive content, such as forms, carousels and live data, which is rendered in the client. It needs a separate AMP part alongside the HTML part, and only some providers support it, such as Gmail and Yahoo Mail. Every AMP email also needs a normal HTML fallback, so the feature is a progressive enhancement and not a replacement.

## 110: What are the security rules for email content?

Email clients strip scripts and block most active content, but phishing and spoofing remain common. Use authentication, avoid forms that ask for passwords, and make sure links point to domains that match your brand. Templates should never ask the reader for credentials, because a real sender would never need them.

## 111: What is BIMI and what does it need?

BIMI shows a verified brand logo next to a message in supporting inboxes. It needs DMARC with an enforced policy, such as quarantine or reject, a logo in SVG Tiny PS format published in DNS, and for Gmail a Verified Mark Certificate. It is an extra trust signal and does not change how the message is delivered.

## 112: How do you design a queue for sending large campaigns?

A queue holds send jobs and workers send them at a controlled rate. Each job needs a retry policy with exponential backoff for temporary errors, a dead-letter queue for jobs that keep failing, and an idempotency key so the same recipient does not get two copies after a retry. Rate limits should follow the provider's limits and the ISP throttling you see in practice.

```javascript
export async function sendWithRetry(send, job, maxAttempts = 5) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await send(job);
    } catch (err) {
      const temporary =
        err.code === "TEMPORARY" ||
        (err.responseCode >= 400 && err.responseCode < 500);
      if (!temporary || attempt === maxAttempts) throw err;
      const delay = 2 ** attempt * 1000 + Math.random() * 500;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 113: Why is an idempotency key important for email sending?

A send job can run twice if a worker crashes after the mail goes out but before it marks the job complete. An idempotency key, such as a hash of the campaign ID and recipient ID, lets the system check whether the message was already sent. Without it, customers receive duplicate receipts or password resets.

## 114: How do bounce and complaint events reach your system?

Most providers send events through a webhook or a message queue. For Amazon SES, bounce and complaint notifications come through Amazon SNS topics, and your app receives them as HTTP posts or queue messages. Each event should update the suppression list and be stored for audit.

## 115: How do you send an email through Amazon SES from Node.js?

The AWS SDK for JavaScript v3 provides the `SESv2Client` and the `SendEmailCommand`. You set the sender, recipients and the body with both HTML and text. Credentials come from the usual AWS credential chain, so avoid putting keys in code.

```javascript
import { SESv2Client, SendEmailCommand } from "@aws-sdk/client-sesv2";

const ses = new SESv2Client({ region: "eu-west-1" });

export async function sendOrderEmail(to, html, text) {
  const command = new SendEmailCommand({
    FromEmailAddress: "Orders <orders@example.com>",
    Destination: { ToAddresses: [to] },
    Content: {
      Simple: {
        Subject: { Data: "Your order has shipped", Charset: "UTF-8" },
        Body: {
          Html: { Data: html, Charset: "UTF-8" },
          Text: { Data: text, Charset: "UTF-8" },
        },
      },
    },
  });

  const result = await ses.send(command);
  return result.MessageId;
}
```

## 116: How do you separate marketing and transactional email?

Use separate sending subdomains, such as `news.example.com` for marketing and `notify.example.com` for receipts and password resets. Each subdomain has its own reputation, so a marketing complaint spike does not block password resets. Keep separate suppression rules, because a marketing unsubscribe should not stop transactional messages.

## 117: What is DMARC alignment and why does it matter?

Alignment means the domain in the From header matches the domain that passed SPF, or the domain in the DKIM signature. Relaxed alignment allows subdomains to match the organizational domain, and strict alignment requires an exact match. A message can pass SPF and DKIM and still fail DMARC if neither domain aligns with From.

## 118: Why does forwarding break SPF?

When a message is forwarded, the forwarding server sends it from its own IP, and SPF checks that IP against the original sender's record. The check fails even though the message is legitimate. DKIM survives forwarding because the signature stays on the message, which is why DKIM and DMARC are needed together.

## 119: What is ARC?

Authenticated Received Chain, or ARC, is a header that lets forwarding servers record the authentication results they saw. A receiving server that trusts the forwarder can use the ARC chain to accept the message. ARC is an extra signal for mailing lists and forwarding services, not a replacement for DKIM and DMARC.

## 120: What are MTA-STS and TLS-RPT?

MTA-STS is a policy that tells sending servers to use TLS with valid certificates when they deliver to your domain. TLS-RPT sends reports about TLS failures, so you can see delivery problems. Both help protect messages in transit, and they are useful for domains that receive sensitive mail.

## 121: How do you design a template so that it degrades well in the worst client?

Start from the worst supported client, which is usually classic Outlook for Windows, and build a layout that works with tables and VML. Then add modern features through media queries and conditional blocks, so each step adds value without breaking the base. The test is that the message still reads and the call to action works when the enhancements do not run.

## 122: How do you decide which email clients to test first?

Look at your audience's analytics, such as the share of opens by client and device, and test the top clients first. Add clients where the cost of a broken layout is high, such as Outlook for Windows at large companies. Keep a written test matrix so the team agrees on what counts as a pass.

## 123: How do you implement visual regression tests for email?

Render the HTML in a headless browser and compare screenshots to a baseline. This catches changes in modern clients, but it does not show Outlook for Windows, so you need a preview service for the Word engine. Store the baseline screenshots with the template, and review each diff before you accept it.

```javascript
import { chromium } from "playwright";
import { readFile } from "node:fs/promises";

export async function screenshotEmail(htmlPath, outPath) {
  const html = await readFile(htmlPath, "utf8");
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 700, height: 900 } });
  await page.setContent(html, { waitUntil: "load" });
  await page.screenshot({ path: outPath, fullPage: true });
  await browser.close();
}
```

## 124: Why does email text in Outlook for Windows sometimes get extra space below paragraphs?

Word applies its own paragraph spacing to `p` elements and table cells. Margins on paragraphs are often ignored or added to the default, so the spacing differs by version. Setting `margin: 0` on paragraphs and controlling spacing with padding on the cells gives a more stable result.

## 125: How do you handle right-to-left layouts?

Set `dir="rtl"` on the html element or the table, and mirror padding and alignment. Some layouts also need the columns in reverse order in the markup for Outlook. Check text direction and punctuation placement in each language, because a simple mirror of the English layout often looks wrong.

## 126: How do you handle text expansion in translated emails?

Translated text can be 30 to 40 percent longer than English, and some languages need more space for each line. Build layouts that wrap, avoid fixed heights on text blocks, and test the longest translation first. A fixed-height button can clip a translated label, so use padding and a minimum width instead.

## 127: How do you debug a layout problem that only appears in one Outlook version?

Start by reproducing the problem with a minimal test email that has only the failing block, then remove parts until the bug goes away. Check the table structure, the width attributes and any CSS that Word may ignore. Compare the output with a known working template, and add a conditional comment fix only after you know the cause.

## 128: How do you debug a footer that is cut off in Gmail?

The footer is probably past the 102 KB clipping limit, so Gmail shows the "View entire message" link before it. Check the size of the HTML, then remove inline styles that repeat, move long CSS into a head style, and reduce the number of spacer cells. Keep the unsubscribe link near the top of the message if the legal footer cannot be shortened.

## 129: How do you investigate a sudden drop in inbox placement?

Check the authentication results for a sample of recent messages, then look at complaint and bounce rates, changes in the list, and changes in content, such as new links or a new sending domain. Compare results by mailbox provider, because Gmail, Yahoo and Microsoft each show different signals. Pause large sends until you find the cause.

## 130: How do you handle a campaign with missing images in many clients?

Check that the image URLs are absolute HTTPS links, that the CDN serves them without redirects, and that the file is in a supported format. Check the CDN for a regional or cache problem, and check the file size. The proxy in Gmail can also cache a broken response for a long time, so changing the file name is often the fastest fix.

## 131: How do you choose between a shared IP and a dedicated IP for sending?

A shared IP is cheaper and the provider manages reputation across many senders, which helps small senders. A dedicated IP gives full control of reputation, but you must warm it up and keep volume steady to build trust. Teams with low volume usually start on shared infrastructure and move to dedicated IPs once they have steady sending.

## 132: How do ISPs throttle senders?

Mailbox providers limit the number of messages they accept from a sender at a time, and they return temporary errors when a sender goes over their limits. The limits depend on reputation, so a new sender gets lower limits. Good senders watch deferral codes, slow down, and spread sends over time.

## 133: What is a feedback loop?

A feedback loop is a program from a mailbox provider that sends you a report when a user marks your message as spam. Microsoft's SNDS and Yahoo's feedback loop are examples. You use these reports to remove complainers from the list, and they help you find the source of complaints.

## 134: How do you measure email performance without relying on opens?

Use click rates, conversions, replies, unsubscribe rates and complaint rates, which are less affected by image loading and privacy features. Track results by segment, client and send time. Compare each campaign against your own baseline, not a fixed industry number.

## 135: How do you store consent for marketing email?

Store the consent record with the date, the source, the wording shown to the user, and the version of the privacy policy. Under GDPR, consent must be specific, informed and easy to withdraw, and you must be able to prove it. A simple table with these fields and an audit log is usually enough for most products.

## 136: How do you design the unsubscribe flow?

The unsubscribe page should confirm the change, record it in the suppression list and stop sends within a reasonable time. One-click unsubscribe with the List-Unsubscribe-Post header should work without a login. Offer a preference center for users who want fewer messages, but do not make it the only way to stop.

## 137: How do you design a template system that non-developers can edit?

Expose a small set of blocks with typed fields, such as text, image and button, and restrict styling to tokens like brand colors and fonts. Validate the output on save and block unsafe HTML. The trade-off is that the editor limits design freedom, which is often the right choice for a team that sends many messages.

## 138: What is a server-side email renderer, and why would you cache one?

A server-side renderer turns a template and data into final HTML before the send. Caching the compiled template avoids repeated work when you send to many recipients, because only the data changes. The cache key should include the template version and the locale, so updates do not mix with old output.

## 139: How do you handle CSS custom properties in email?

Outlook and many other clients do not support `var()`, so a value with `var()` may be ignored. Write the real value in the inline style, and use a custom property only in a media query or dark mode block as an extra layer. Keep the fallback value in the same declaration when you do use `var()`.

```html
<td style="background-color: #1a73e8; background-color: var(--brand, #1a73e8);">
  Brand block
</td>
```

## 140: How do you test that your template renders the same after a change?

Generate the HTML for a set of fixture data, store the output as a snapshot, and fail the test when the output changes without a review. Snapshot tests do not check the rendering in clients, but they show every change in markup. Combine them with real client previews for final checks.

## 141: How do you write an end-to-end test for a send in Node.js?

Use a local SMTP server such as Mailpit in CI, trigger the send from your app, then read the message from the server's API and check the subject, recipients and links. The test checks your code path, not the rendering in clients. Keep these tests separate from the slower client preview tests.

## 142: How do you measure the size of an email template?

Measure the size of the final HTML in bytes, and count the number of images and external requests. Set a budget, such as 80 KB for the HTML, and fail the build when a template goes over it. Keep images small and reuse the same file where possible.

## 143: How do you deliver images efficiently for email?

Serve images from a CDN with long cache headers and content-based file names. Compress PNG and JPEG files, export images at the displayed size or at 2x, and avoid large GIFs. Keep the total image weight low, so the message loads quickly on mobile networks.

## 144: How do you add a calendar invite to an email in Node.js?

Use an iCalendar text file with the METHOD set to REQUEST, and attach it with `text/calendar` content. Nodemailer supports an `icalEvent` option that adds the calendar part for you. Test the invite in Outlook and Gmail, because they handle the Accept and Decline buttons in different ways.

```javascript
await transporter.sendMail({
  from: '"Team" <team@example.com>',
  to: "guest@example.org",
  subject: "Planning meeting",
  html: "<p>Join us on Thursday.</p>",
  icalEvent: {
    method: "REQUEST",
    content: [
      "BEGIN:VCALENDAR",
      "VERSION:2.0",
      "PRODID:-//Example//Planning//EN",
      "METHOD:REQUEST",
      "BEGIN:VEVENT",
      "UID:planning-2026-12-10@example.com",
      "DTSTAMP:20261209T100000Z",
      "DTSTART:20261210T140000Z",
      "DTEND:20261210T150000Z",
      "SUMMARY:Planning meeting",
      "END:VEVENT",
      "END:VCALENDAR",
    ].join("\r\n"),
  },
});
```

## 145: How do you keep screen reader users in mind when you use tables?

Layout tables should have `role="presentation"` so screen readers do not announce them as data tables. The reading order should follow the visual order, so the heading comes before the body and the call to action comes after the content. Avoid nested tables that are many levels deep, because screen readers have to walk through each one.

## 146: What does a good email accessibility review check?

Check the language attribute, the heading order, the alt text, the contrast of every text and background pair, the link text, the reading order, the focus behavior of links and the zoom level. Test with a screen reader on at least one desktop and one mobile client. Keep the review short and repeat it when the template changes.

## 147: What are the trade-offs of hand-written table emails versus MJML or React Email?

Hand-written tables give full control and no build step, but they take longer and the Outlook fixes are easy to get wrong. MJML and React Email reduce repetition and include tested Outlook fixes, but the output is less predictable and you depend on the library's release cycle. Choose hand-written tables for a small set of stable templates, and a framework when many templates share components.

## 148: How would you structure a team that ships many emails each week?

Use a shared component set, a build step with tests, a review process that includes a preview, and a release checklist for links, images, unsubscribe and dark mode. Give the marketing team a template editor for copy and simple layouts, and keep developers on the component set. Track results so the team can see which templates perform and which need work.

## 149: How do you handle email links that expire, such as one-time login links?

Tokens should be single use, tied to the user, and short lived. Because scanners may open the link before the user does, use a confirmation page that needs a button press for the final action. Log the first visit and make the second visit show a clear message instead of an error.

## 150: How would you design the send path for a password reset email that must arrive within a minute?

Send the reset email from a dedicated transactional subdomain with DKIM, SPF and DMARC set to enforce, and never queue it behind marketing jobs. Use an idempotency key so retries do not create several valid tokens, and keep the template small so it sends quickly. Monitor delivery times and bounce events, and have a fallback provider or a status message for the support team if delivery slows down.
