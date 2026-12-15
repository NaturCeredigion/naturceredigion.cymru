---
title: Newsletter process & infrastructure
draft: false
description: Things to consider whilst creating the newsletter in Buttondown
date: 2026-09-18T15:05:46+01:00
modified: 2026-12-11T14:10:04
aliases:
  - /docs/newsletter
---
1. [Content](#1-content)
    1. [Template](#11-template)
    2. [Call To Action](#12-call-to-action-cta)
	3. [Structure](#13-structure)
	4. [Sections](#14-sections)
2. [Process](#2-process)
	1. [Buttondown Markdown notes](#21-buttondown-markdown-notes)
	2. [Images, URLs & PDFs](#22-images-urls--pdfs)
3. [Infrastructure](#3-infrastructure)
	1. [Spam](#31-spam)
	2. Translation

---

## 1. Content
### 1.1 Template
### Item title Heading 3
<figure><img src="https://assets.buttondown.email/images/49abfb91-ba54-4d05-84b8-f1802c2eea1f.webp?w=960&amp;fit=max" width="600" draggable="false"><figcaption>Image caption. Image 16:9 proportions. Include AltText</figcaption></figure>

Copy, about 50 words, with [links](https://en.wikipedia.org/wiki/URL). Images should ideally be in [16:9 proportions](https://en.wikipedia.org/wiki/16:9_aspect_ratio), as this takes up less vertical space. The best format for image files is generally [WebP](https://en.wikipedia.org/wiki/WebP), and the image needs to be inserted using `… ➝ Markdown mode ➝ Fancy mode`. Add a caption and the AltText, then switch back to `Markdown mode`. 

*[Place name (OpenStreetMap)](https://www.openstreetmap.org/relation/77904), Address, Town, [Postcode (What3Words)](https://w3w.co/galaxies.trappings.mild)*  
**Saturday 21st November 10am**

---

Markdown mode looks like this:
```
### Item title Heading 3

<figure><img src="https://assets.buttondown.email/images/49abfb91-ba54-4d05-84b8-f1802c2eea1f.webp?w=960&amp;fit=max" width="600" draggable="false"><figcaption>Image caption. Image 16:9 proportions. Include AltText</figcaption></figure>

Item title is 4-5 words. Copy, about 50 words, with [links](https://en.wikipedia.org/wiki/URL). Images should ideally be in [16:9 proportions](https://en.wikipedia.org/wiki/16:9_aspect_ratio), as this takes up less vertical space. The best format for image files is generally [WebP](https://en.wikipedia.org/wiki/WebP), and the image needs to be inserted using `… ➝ Markdown mode ➝ Fancy mode`. Add a caption and the AltText, then switch back to `Markdown mode`.

*[Place name (OpenStreetMap)](https://www.openstreetmap.org/relation/77904), Address, Town, [Postcode (What3Words)](https://w3w.co/galaxies.trappings.mild)*  
**Saturday 21st November 10am**
```

[↑ Top ↑](#)
### 1.2 Call to Action (CTA)
Intersperse these between long stretches

---

#### [Online Partnership Spring Meeting, 19 Jan 2027. Join us!]()

#### [Ar-lein Cyfarfod Gwanwyn y Bartneriaeth, 19 Ion 2027. Ymunwch a ni!]()

##### Partnership meeting dates
- 20 April 2027 
- 20 July 2027 
- 19 October 2027 

---

#### [Dilynwch ni ar Facebook! #NaturCeredigion](https://www.facebook.com/NaturCeredigionNature)

#### [Follow us on Facebook! #NaturCeredigion](https://www.facebook.com/NaturCeredigionNature)

---
#### [Subscribe to Ceredigion Nature News](https://buttondown.com/NaturCeredigion)

#### [Tanysgrifiwch i Newyddion Natur Ceredigion](https://buttondown.com/NaturCeredigion) 

---
#### [Visit our website naturceredigion.cymru](https://naturceredigion.cymru/en/)

#### [Ewch i’n gwefan naturceredigion.cymru](https://naturceredigion.cymru/cy/)

[↑ Top ↑](#)
### 1.3 Structure
- **Title:** 
    - Newyddion Natur Ceredigion 02/10/26
    - Ceredigion Nature News 02/10/26
- **h1:**
    - Newyddion Natur Ceredigion
    - Ceredigion Nature News
- **h5:** 
    - \[**Fflach Newyddion** —] dydd Gwener 2 Hydref 2026
    - \[**Newsflash** —] Friday 2nd October 2026
- **h4:** Call To Action
- **h2:** Section title (**not** bold!)
- **h3:** Item title (**not** bold!)

[↑ Top ↑](#)
### 1.4 Sections
#### General
- Activities
- Wild learning
- Webinars
- Wildlife talks
- Farming
- Consultations
- Funding
- Local nature services
- Jobs
#### Specific
- West Wales Wildwatch
#### Species
- Bats
- Frogs & Toads
- Water & Wildlife
- Fungi
#### Photos
- Multilingual photos (Lluniau amlieithog), daily. Eg
![](https://res.cloudinary.com/naturceredigion/image/upload/w_640/v1794951381/261117-common-polpody.webp)
*Llawredynen Gyffredin, Common Polypody (Polypodium vulgare)*
- Partner photos

[↑ Top ↑](#)
## 2. Process
### 2.1 Buttondown Markdown notes
- For Markdown reference, use [Markdown Guide](https://www.markdownguide.org/)‘s [Basic Syntax](https://www.markdownguide.org/basic-syntax/)
- Insert blank lines above & below lists eg
```
Have you captured images of:

- Low water levels in rivers, streams, reservoirs or ponds?
- Dry fields, parched land or struggling crops?
- Effects on wildlife, livestock or local habitats?

We’d love to see what you’ve noticed.
```
- List formatting in Buttondown can break (extra line spacing added) when switching between Markdown & Fancy modes. To fix, enter Markdown mode, then delete and re-insert the blank line above the list. 
- Headings
    - **Not** bold!
    - [Sentence case](https://en.wikipedia.org/wiki/Letter_case#Sentence_case) headings
- Line breaks
    - A Markdown paragraph is *two* returns.
    - A Markdown **line break** is *two* spaces followed by *one* return eg
```
To book your slot and save money per tonne call:  
Birch Farm Plastics on 01792 869 776.
```
- **Scheduled posts** - these cannot be edited! Make sure to unschedule them before editing.

[↑ Top ↑](#)
### 2.3 Images, URLs & PDFs
- Images in the body of the newsletter need to be inserted in `… ➝ Markdown mode ➝ Fancy mode`, not linked, else they won't display in Windows Outlook.
- Clean the URLs, ie remove tracking parameters, using online tool eg toolzr.com/url-cleaner or Chrome Extension eg [Get Clean URL](https://chromewebstore.google.com/detail/get-clean-url/mobpimjmmonkghndllikpdgpapkfckje)
- [Compress images](https://caesium.app/)
- [Compress PDFs](https://www.ilovepdf.com/compress_pdf)

[↑ Top ↑](#)
## 3. Infrastructure
- We use the [Buttondown](https://buttondown.com/) newsletter platform
- Our Buttondown page is here [buttondown.com/NaturCeredigion](https://buttondown.com/NaturCeredigion)
### 3.1 Spam
- To reduce our newsletters being marked as spam, I have added a subdomain `newsletter.naturceredigion.cymru` to our [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) servers (currently managed by [Netlify](https://www.netlify.com/)).
- A reply email address is set up for this subdomain, `biodiversity@newsletter.naturceredigion.cymru`
- We are using the [ImprovMX](https://app.improvmx.com/) service to route email sent to `biodiversity@newsletter.naturceredigion.cymru` to go to biodiversity@ceredigion.gov.uk 
- I have add some [`MX records`](https://en.wikipedia.org/wiki/MX_record) and a [`TXT record`](https://en.wikipedia.org/wiki/TXT_record) to the DNS server on Netlify for this to work.
### 3.2 Translation
- Community groups & organisations can use the Welsh govt. [Helo Blod](https://businesswales.gov.wales/heloblod/) translation service.

[↑ Top ↑](#)
