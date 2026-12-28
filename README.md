# WordPress portfolio

Case studies from my work at Ziva Systems Limited and for clients. The source code belongs to those businesses, so it isn't published here. Live sites are linked where available.

**How I work:** I plan the features, direct the design and content, test, and manage the launch. I use Claude as a coding and technical assistant, including on the custom themes and plugins.

---

## Ziva Rentals: rental marketplace

**Live:** [zivarentals.com](https://zivarentals.com) · **Stack:** WordPress, WooCommerce, custom theme

![Ziva Rentals homepage](images/ziva-rentals.jpg)

**Problem:** the old theme's styles conflicted with WooCommerce. Product pages repeated their descriptions and product cards didn't line up.

**What was built**

- A custom theme with its own WooCommerce product templates
- One product card design used across the whole site
- Mobile navigation with a bottom app bar and slide-out menu
- City selector, category pages and a filterable portfolio
- CSV importer for partner products, saved as drafts for review

**Quality:** in local testing, Lighthouse performance reached 98–99 after image and font fixes. Colour contrast problems were found and corrected.

---

## Ziva Systems: company website

**Live:** [zivasystems.com](https://zivasystems.com) · **Stack:** WordPress block theme, custom plugin

![Ziva Systems homepage](images/ziva-systems.jpg)

**Problem:** a seven-page static site couldn't be updated easily or pass enquiries to the sales team.

**What was built**

- A custom block theme the team can edit
- A plugin for quote, contact, support and partnership forms
- Enquiries saved in the database first, then queued for the CRM
- Accessible forms that still work without JavaScript

**Quality:** Lighthouse scores of 93–100 and no axe accessibility violations in local testing.

---

## Oniks365: bathroom and kitchen store

**Stack:** WordPress, WooCommerce, custom theme and plugin

**Problem:** a shop with 582 products needed a clearer catalogue and a way to track enquiries and quotes.

**What was built**

- A custom theme designed around the client's logo
- A growth plugin covering CRM, quotations, follow-up tasks, tracking and SEO
- SKUs, descriptions and image alt text for all 582 products
- 75 price pages, 12 buying guides and finish filters

---

## Ziva Direct: online store

**Live:** [zivadirect.com](https://zivadirect.com) · **Stack:** WordPress, WooCommerce, Meta Commerce Manager

![Ziva Direct homepage](images/ziva-direct.jpg)

**What was done**

- 510 products imported into Meta Commerce Manager for catalogue ads
- Product titles, descriptions and image alt text written for search
- Sales forms and product pages improved

---

## 365 Varieties: product sales pages

**Stack:** WordPress, Elementor

![Bathroom accessories sales page](images/sales-bathroom-set.jpg)

**Live pages**

- [3-in-1 Wireless Charging Station](https://365varieties.com.ng/3-in-1-wireless-charging-station-sales/)
- [Foldable Magnetic Wireless Charger](https://365varieties.com.ng/foldable-magnetic-wireless-charger-sales/)
- [5-Piece Bathroom Accessories Set](https://365varieties.com.ng/5-piece-bathroom-accessories-set/)

**What was built**

- One focused page per product, each with its own design
- Quick order forms on the charger pages, with bundle prices and an order summary
- Pay on delivery, delivery city choice and phone number check before ordering
- Product demo sections, common questions and a WhatsApp button

![Foldable charger sales page](images/sales-foldable-charger.jpg)

![Charging station sales page](images/sales-charging-station.jpg)

---

## ZivaOne CRM: leads and operations

**Private system, so no screenshots.** I helped build and roll it out across the Ziva group.

**What it covers**

- Customer records, inventory, invoicing, point of sale, approvals and tasks
- 4,000 older customer records migrated
- Website and Meta lead forms connected through webhooks and APIs
- Leads assigned to one owner, with a follow-up task

---

## Automations

Built with n8n, Make, Zapier, webhooks and APIs.

| Trigger | What happens |
|---|---|
| Someone fills in a Meta lead form | The lead goes to the CRM, gets one owner and a follow-up task |
| Someone sends a website enquiry | It's saved in the database first, then queued for the CRM |
| A WooCommerce order comes in | The order details go to the CRM |
| A lead belongs to a particular brand | It goes to that brand's customer care staff |
| A partner sends a product list | A CSV importer creates draft products for review |

**A problem I worked on:** Meta leads stopped reaching the CRM because the connection relied on one person's login. The missed leads were recovered by import, and a dedicated system user was set up to replace that login.

---

## Website recovery and security

The site names are left out to protect the owners.

- Removed malware and four fake administrator accounts from a WordPress site
- Reduced an oversized store database from 1,381 MB to 535 MB
- Blocked harmful bot traffic and removed a 7 GB error log
- Worked with the host's support team to bring suspended sites back online
- Tightened security settings across the remaining sites

---

## Hosting migration

I planned and led the Ziva group's move from Verpex to SiteGround.

- **Scope:** 12 websites, 40 email accounts, 19 databases and about 13 GB of data
- **Main risk:** keeping company email on Zoho Mail working through the DNS changes

---

## Contact

[LinkedIn](https://www.linkedin.com/in/yusuf-abubakar-2660b8167) · yousseffabubakar@gmail.com
