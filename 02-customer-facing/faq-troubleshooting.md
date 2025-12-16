# FAQ & Troubleshooting Guide

**Popcorn Media - Common Questions & Solutions**

This comprehensive guide answers the most frequently asked questions and provides step-by-step solutions to common technical issues.

---

## Table of Contents

1. [Account & Billing](#account--billing)
2. [NFT Verification](#nft-verification)
3. [Storefront Setup](#storefront-setup)
4. [Product Catalog](#product-catalog)
5. [Order Management](#order-management)
6. [Consultation Forms](#consultation-forms)
7. [Technical Issues](#technical-issues)
8. [Dr. Green Integration](#dr-green-integration)
9. [SEO & Marketing](#seo--marketing)
10. [Compliance & Legal](#compliance--legal)

---

## Account & Billing

### Q: How do I change my subscription plan?

**A:** Navigate to **Tenant Admin → Settings → Billing**, select your desired plan (Starter, Growth, or Pro), and click **"Upgrade"** or **"Downgrade"**. Changes take effect immediately, and you'll be prorated for any difference.

**Upgrade:** Charged immediately for the difference  
**Downgrade:** Credit applied to next billing cycle

---

### Q: Can I cancel my subscription?

**A:** Yes. Go to **Tenant Admin → Settings → Billing** and click **"Cancel Subscription"**. Your storefront remains active until the end of your billing period, then reverts to read-only mode.

**Data Retention:** We retain your data for 90 days after cancellation. To permanently delete, submit a request to support@popcornmedia.io.

---

### Q: Do you offer refunds?

**A:** We offer a **30-day money-back guarantee** for first-time subscribers. After 30 days, we don't provide refunds, but you can cancel anytime.

**Refund Process:** Email billing@popcornmedia.io with your tenant ID. Refunds are processed within 5-7 business days.

---

### Q: What payment methods do you accept?

**A:** We accept:
- Credit/Debit Cards (Visa, Mastercard, Amex)
- Bank Transfers (EU only, via SEPA)
- Cryptocurrency (Bitcoin, Ethereum via Coinbase Commerce)

**Note:** Cryptocurrency payments receive a 10% discount.

---

### Q: How do I update my payment method?

**A:** **Tenant Admin → Settings → Billing → Payment Methods**. Click **"Add Payment Method"**, enter new card details, then set it as default and remove the old one.

---

### Q: Why was my payment declined?

**Common Reasons:**
1. **Insufficient Funds:** Check your account balance
2. **Card Expired:** Update expiration date
3. **Banking Restrictions:** Some banks block cannabis-related transactions (even for SaaS). Contact your bank to whitelist "Popcorn Media"
4. **3D Secure Failed:** Ensure you complete the 3D Secure/SMS verification

**Solution:** Try a different card or use bank transfer/cryptocurrency.

---

### Q: Can I get an invoice for my subscription?

**A:** Yes. **Tenant Admin → Settings → Billing → Invoices**. Download PDFs for all past payments. Invoices include VAT/tax details if applicable.

---

### Q: Do you offer discounts for annual subscriptions?

**A:** Yes! **Annual plans save 20%** compared to monthly. Contact sales@popcornmedia.io to switch to annual billing.

**Example:**  
- Monthly: $299/month × 12 = $3,588/year  
- Annual: $2,870/year (save $718)

---

## NFT Verification

### Q: I can't find my Dr. Green NFT Token ID. Where is it?

**A:** Your Token ID is in:
1. **Dr. Green Purchase Confirmation Email** (subject: "Your Dr. Green NFT")
2. **Dr. Green Dashboard:** Login to drgreen.com/nft-dashboard
3. **Blockchain Explorer:** Search your wallet address on Etherscan.io (ERC-721 tokens)

**Format:** Token IDs are numeric (e.g., `4231`, `10592`)

---

### Q: Error: "Invalid NFT Token ID"

**Troubleshooting:**
1. **Check for Typos:** Token ID should be numbers only (no letters, no spaces)
2. **Verify Ownership:** Ensure the NFT is in YOUR wallet (not transferred to someone else)
3. **Blockchain Sync:** Our system syncs hourly. If you just purchased, wait 1-2 hours and try again
4. **Contact Dr. Green:** If the error persists, email nft-support@drgreen.com with your wallet address

---

### Q: Error: "NFT Already Registered"

**A:** Each Dr. Green NFT can only be used once to create a Popcorn Media account. This error means someone already registered with this Token ID.

**Possible Causes:**
1. **You Already Registered:** Try logging in instead at budstack.to/auth/login
2. **Transferred NFT:** If you bought a used NFT, the previous owner may have already used it
3. **Fraud:** If you suspect someone stole your Token ID, contact support@popcornmedia.io immediately

**Solution:** If you own multiple Dr. Green NFTs, use a different Token ID to create a second tenant account (one account per NFT).

---

### Q: Can I transfer my Popcorn Media account if I sell my Dr. Green NFT?

**A:** No. Popcorn Media accounts are permanently tied to the NFT Token ID used during registration. If you transfer the NFT to a new owner, they cannot use it to create a Popcorn Media account.

**Workaround:** The new NFT owner can purchase their own subscription or buy a different Dr. Green NFT that hasn't been registered yet.

---

## Storefront Setup

### Q: How do I change my storefront template?

**A:** **Tenant Admin → Branding → Change Template**. Preview each template, click **"Apply Template"**, and save. Changes go live immediately.

**Data Preservation:** Your logo, hero image, and products are preserved when switching templates.

---

### Q: My logo looks blurry/pixelated. How do I fix it?

**Solutions:**
1. **Upload Higher Resolution:** Minimum 200x200px, recommended 500x500px or higher
2. **Use SVG Format:** Vector logos (SVG) scale infinitely without pixelation
3. **PNG with Transparency:** If using PNG, ensure 300 DPI resolution
4. **Test Mobile:** Some logos look fine on desktop but blurry on mobile. Test at budstack.to/store/[your-subdomain] on your phone

**Pro Tip:** Upload a square logo (1:1 aspect ratio) for best results across all templates.

---

### Q: My hero video won't upload. What's wrong?

**Common Issues:**
1. **File Too Large:** Maximum 20MB. Compress with HandBrake (aim for <10MB)
2. **Wrong Format:** Only MP4 and WebM are supported. Convert with VLC or online tools
3. **Corrupted File:** Re-export from your video editor
4. **Slow Internet:** Upload may timeout. Try a wired connection or compress the file further

**Compression Settings (HandBrake):**
- Resolution: 1920x1080
- Framerate: 24fps
- Quality (RF): 25-28
- Encoder: H.264
- Target size: 8-12MB

---

### Q: Can I use a custom domain (www.mydispensary.com) instead of budstack.to/store/my-subdomain?

**A:** Yes, **Pro Plan** includes custom domains. Setup:
1. **Tenant Admin → Settings → Custom Domain**
2. Enter your domain
3. Add CNAME records to your DNS provider (we provide instructions)
4. Wait 24-48 hours for DNS propagation
5. SSL certificate is automatically issued (free HTTPS)

**Note:** You must own the domain (purchase from Namecheap, GoDaddy, etc. first).

---

### Q: How do I change my subdomain (budstack.to/store/old-name → budstack.to/store/new-name)?

**A:** Subdomain changes are **not currently supported** to prevent broken links. Contact support@popcornmedia.io if you have a compelling reason (e.g., legal name change).

**Workaround:** Upgrade to Pro Plan and use a custom domain instead.

---

### Q: My storefront shows a 404 error. What happened?

**Troubleshooting:**
1. **Check Subdomain:** Verify you're using the correct URL (budstack.to/store/[your-subdomain])
2. **Account Status:** Ensure your subscription is active (**Tenant Admin → Settings → Billing**)
3. **Onboarding Complete:** Verify your account was approved (check email for confirmation)
4. **Server Issue:** Check status.popcornmedia.io for platform outages

**Still Broken?** Email support@popcornmedia.io with your subdomain and we'll investigate.

---

## Product Catalog

### Q: How do I add products to my storefront?

**A:** You don't manually add products. Your storefront automatically syncs with Dr. Green's product catalog. To show/hide products:

1. **Tenant Admin → Products**
2. Browse the full Dr. Green catalog
3. Toggle **"Show on Storefront"** for each product
4. Changes are instant

**Recommended:** Start with 10-20 best-selling SKUs, then expand.

---

### Q: Why are some products showing "Out of Stock"?

**A:** Inventory syncs with Dr. Green's warehouse in real-time (every 5 minutes). If a product shows "Out of Stock", it means Dr. Green's inventory is depleted.

**When Will It Restock?** Contact Dr. Green support at inventory@drgreen.com for restock ETAs.

---

### Q: Can I set my own prices for products?

**A:** No. Pricing is controlled by Dr. Green to ensure consistency across their network. All Dr. Green NFT holder dispensaries sell at the same prices.

**Why?** This prevents price wars and protects the Dr. Green brand ecosystem.

---

### Q: Can I sell products NOT from Dr. Green (e.g., my own cannabis brands)?

**A:** Not currently. Popcorn Media is exclusively integrated with Dr. Green's catalog. Support for third-party products is on our roadmap for Q3 2025.

**Workaround:** Contact Dr. Green at partnerships@drgreen.com to discuss adding your products to their catalog.

---

### Q: Product images are missing or broken. How do I fix this?

**A:** Product images come from Dr. Green's API. If images are missing:
1. **Refresh the Page:** Sometimes images load slowly
2. **Clear Cache:** Hard refresh (Ctrl+Shift+R on Windows, Cmd+Shift+R on Mac)
3. **API Issue:** Check status.drgreen.com for Dr. Green API outages
4. **Report to Dr. Green:** If specific products have missing images, email api-support@drgreen.com with SKU numbers

---

### Q: How do I feature specific products on my homepage?

**A:** **Tenant Admin → Products → Featured Products**. Select up to 5 products to display prominently on your homepage.

**Best Practices:**
- Feature high-margin products (oils, concentrates)
- Rotate featured products monthly to keep content fresh
- Highlight seasonal items (e.g., sleep aids in winter, outdoor strains in summer)

---

## Order Management

### Q: A customer placed an order. What do I do now?

**A:** Nothing! Dr. Green handles fulfillment automatically:
1. Customer order appears in **Tenant Admin → Orders**
2. Dr. Green receives the order
3. Dr. Green processes payment
4. Dr. Green ships the order
5. Customer receives tracking number

**Your Role:** Provide customer support (answer questions, handle complaints)

---

### Q: Customer says their order hasn't arrived. How do I help?

**Steps:**
1. **Tenant Admin → Orders**, find the order
2. Check **Status:**
   - **Pending:** Payment not confirmed. Customer may need to complete payment
   - **Processing:** Dr. Green is preparing shipment (1-2 days)
   - **Shipped:** Out for delivery. Copy tracking number and share with customer
   - **Delivered:** Order confirmed delivered by carrier
3. **If Shipped:** Share tracking link with customer (provided in order details)
4. **If Delayed:** Contact Dr. Green fulfillment at shipping@drgreen.com with order ID

---

### Q: Customer wants to cancel their order. Can I do that?

**A:** Yes, **only if status = Pending** (payment not confirmed or order not yet shipped).

**Steps:**
1. **Tenant Admin → Orders**, find the order
2. Click **"Cancel Order"**
3. Customer receives refund within 3-5 business days

**If Status = Shipped:** Orders cannot be cancelled. Customer must refuse delivery (package returns to Dr. Green, then refund is issued).

---

### Q: Customer wants a refund. How do I process it?

**A:** You don't process refunds directly. Dr. Green handles all payments.

**Steps:**
1. **Tenant Admin → Orders**, find the order
2. Click **"Request Refund"**
3. Dr. Green reviews the request (usually approved within 24 hours)
4. Customer receives refund to original payment method

**Refund Policy (Dr. Green):**
- Unopened products: Full refund within 30 days
- Opened products: No refund (medical cannabis regulations)
- Damaged/defective: Full refund + replacement

---

### Q: Where do I see my commission earnings from orders?

**A:** **Tenant Admin → Analytics → Revenue Report**. This shows:
- Total order volume
- Your commission rate (10-15% depending on your agreement with Dr. Green)
- Monthly earnings
- Payment status (Pending, Paid)

**Payment Schedule:** Commissions are paid monthly by Dr. Green (via bank transfer or crypto).

---

## Consultation Forms

### Q: Customer submitted a consultation form. What happens next?

**A:** The form data is sent to Dr. Green's physician network:
1. Doctor reviews within 24-48 hours
2. Doctor approves/denies prescription
3. Customer receives email notification
4. If approved, customer can purchase recommended products

**Your Role:** None. Dr. Green handles medical review.

---

### Q: Customer says they never received prescription approval email. How do I help?

**Troubleshooting:**
1. **Check Spam Folder:** Dr. Green emails may be filtered as spam
2. **Verify Email Address:** Ensure customer entered correct email in consultation form
3. **Timeline:** Prescription reviews take 24-48 hours (sometimes 72 hours on weekends)
4. **Contact Dr. Green:** If >72 hours, email prescriptions@drgreen.com with customer's email address

---

### Q: Can I customize the consultation form questions?

**A:** Yes, **Pro Plan** only. **Tenant Admin → Settings → Consultation Form** allows you to:
- Add custom fields
- Conditional logic (show/hide questions based on answers)
- Translate into other languages

**Starter/Growth Plans:** Use the standard 5-step form (cannot customize).

---

### Q: Customer doesn't want to fill out the consultation form. Can they still buy products?

**A:** **Depends on your country's laws:**
- **Prescription Required (UK, Portugal, Germany, etc.):** No. Consultation + doctor approval is mandatory
- **OTC CBD Products (Thailand, US, Canada):** Yes, if Dr. Green offers OTC products. Customer can skip consultation and buy directly

**Check with Dr. Green:** Email compliance@drgreen.com to clarify which products require prescriptions in your market.

---

## Technical Issues

### Q: My storefront is loading very slowly. How do I fix it?

**Common Causes & Solutions:**

**1. Large Hero Video:**
- **Symptom:** Homepage takes 5-10 seconds to load
- **Solution:** Compress video to <10MB with HandBrake
- **Alternative:** Use a hero image instead (faster load times)

**2. Too Many Products Enabled:**
- **Symptom:** Product page takes long to load
- **Solution:** Hide slow-moving products (**Tenant Admin → Products**). Keep <50 SKUs visible

**3. Browser Cache:**
- **Symptom:** Old images/styles still showing
- **Solution:** Hard refresh (Ctrl+Shift+R or Cmd+Shift+R)

**4. Server Issue:**
- **Check:** Visit status.popcornmedia.io
- **Contact:** If outage, wait for resolution or email support@popcornmedia.io

---

### Q: My storefront looks broken on mobile. What's wrong?

**Troubleshooting:**

**1. Logo Too Large:**
- **Symptom:** Logo overlaps navigation menu on mobile
- **Solution:** Upload a smaller logo (max 150px height)

**2. Hero Image Wrong Aspect Ratio:**
- **Symptom:** Image is cropped weirdly on mobile
- **Solution:** Use 16:9 aspect ratio (1920x1080px). Avoid portrait images

**3. Custom CSS Conflicts (Pro Plan Only):**
- **Symptom:** Buttons, text, or layout broken
- **Solution:** Remove custom CSS (**Tenant Admin → Branding → Advanced**) and re-add incrementally to identify the conflict

**4. Browser Compatibility:**
- **Test On:** Chrome, Safari, Firefox, Samsung Internet
- **Issue:** If broken on only one browser, report to support@popcornmedia.io

---

### Q: Buttons on my storefront don't work (Add to Cart, Checkout, etc.)

**Troubleshooting:**

**1. JavaScript Error:**
- **Check:** Open browser console (F12 key → Console tab)
- **Look For:** Red error messages
- **Solution:** Screenshot errors and email support@popcornmedia.io

**2. Ad Blocker:**
- **Symptom:** Buttons appear but don't respond to clicks
- **Solution:** Disable ad blockers (uBlock Origin, AdBlock Plus) on your storefront

**3. Dr. Green API Down:**
- **Symptom:** "Add to Cart" works but checkout fails
- **Check:** status.drgreen.com
- **Solution:** Wait for Dr. Green to resolve API issues

---

### Q: I'm getting a "403 Forbidden" error. What does this mean?

**A:** You're trying to access a page you don't have permission for.

**Common Causes:**
- Accessing **Tenant Admin** without being logged in → Login at budstack.to/auth/login
- Trying to access another tenant's admin panel → Only your own tenant is accessible
- IP ban (if you triggered rate limiting) → Email support@popcornmedia.io to unblock

---

### Q: How do I report a bug?

**A:** Email support@popcornmedia.io with:
1. **Description:** What happened vs. what you expected
2. **Steps to Reproduce:** How to trigger the bug
3. **Screenshots/Video:** Show the issue (use Loom or CloudApp)
4. **Browser/Device:** Chrome on Mac, Safari on iPhone, etc.
5. **URL:** Where the bug occurred

**Priority Bugs (Respond in <4 hours):**
- Storefront completely down
- Checkout not working (revenue impact)
- Security vulnerabilities

---

## Dr. Green Integration

### Q: Dr. Green API is down. Will my storefront still work?

**A:** Partially. If Dr. Green's API is down:
- **Product Catalog:** Shows cached products (last sync data), but inventory may be outdated
- **Checkout:** Will NOT work (requires live API)
- **Consultation Forms:** Will NOT work (requires live API)

**Solution:** Wait for Dr. Green to restore API (monitor status.drgreen.com).

---

### Q: Can I use Popcorn Media without Dr. Green integration?

**A:** No. Popcorn Media is exclusively designed for Dr. Green NFT holders and requires Dr. Green API integration for products, orders, and fulfillment.

**Alternative:** If you want a standalone storefront (not Dr. Green integrated), consider Shopify, WooCommerce, or Dutchie.

---

### Q: Dr. Green added new products. When will they show on my storefront?

**A:** New products sync automatically every 5 minutes. They appear in **Tenant Admin → Products** but are set to **"Hidden"** by default.

**To Display Them:**
1. **Tenant Admin → Products**
2. Find new products (sort by "Recently Added")
3. Toggle **"Show on Storefront"**

---

## SEO & Marketing

### Q: How do I improve my storefront's Google ranking?

**SEO Checklist:**

**1. Custom Domain (Pro Plan):**
- Use yourstore.com instead of budstack.to/store/yourstore
- Google prioritizes root domains over subpaths

**2. Content Marketing:**
- Add blog posts (**Tenant Admin → Blog** - coming Q1 2025)
- Write educational content (e.g., "How CBD Helps Anxiety")
- Target keywords: "[your city] medical cannabis", "buy CBD [your country]"

**3. Google My Business:**
- Claim your business listing
- Add your storefront URL
- Collect patient reviews

**4. Backlinks:**
- Get listed on Weedmaps, Leafly (if legal in your region)
- Partner with wellness bloggers for guest posts
- Join Dr. Green community directory

**5. Page Speed:**
- Compress hero video to <10MB
- Use JPEG images (not PNG)
- Run PageSpeed Insights test (aim for 85+ score)

**Pro Tip:** Focus on local SEO (e.g., "Lisbon cannabis clinic") instead of broad terms ("buy cannabis online").

---

### Q: Can I run Google Ads for my dispensary?

**A:** **No.** Google Ads prohibits cannabis advertising, even for legal medical dispensaries.

**Alternatives:**
- **Facebook/Instagram Ads:** Allowed in some countries (Portugal, Thailand) for CBD/wellness (not THC)
- **Weedmaps/Leafly Ads:** Cannabis-specific ad platforms
- **Reddit Ads:** Allowed in some cannabis subreddits
- **SEO + Content Marketing:** Long-term strategy, more effective than paid ads

---

### Q: How do I collect customer emails for marketing?

**Built-In Features:**
- **Consultation Form:** Automatically collects emails (synced to **Tenant Admin → Customers**)
- **Newsletter Signup (Coming Q1 2025):** Footer signup form

**Export Emails:**
- **Tenant Admin → Customers → Export CSV**
- Use with Mailchimp, SendGrid, or Klaviyo

**Email Marketing Ideas:**
- Weekly newsletter (new products, educational content)
- Abandoned cart reminders (if customer adds to cart but doesn't checkout)
- Seasonal promotions ("Summer Wellness Sale")

---

## Compliance & Legal

### Q: Is Popcorn Media legal in my country?

**A:** Popcorn Media is a software platform (legal everywhere). However, **selling medical cannabis** has varying legality:

**Legal (With Prescription):**
- Portugal, UK, Germany, Australia, Canada, South Africa, Thailand, Israel, etc.

**Restricted/Illegal:**
- Countries where medical cannabis is not legalized

**Your Responsibility:** Ensure you have the proper licenses to operate a dispensary in your jurisdiction. Popcorn Media does not provide legal advice.

**Resources:**
- Consult a cannabis lawyer in your country
- Check local regulations (e.g., INFARMED in Portugal, MHRA in UK)

---

### Q: Do I need a medical cannabis license to use Popcorn Media?

**A:** **Yes**, in most countries. Even though Dr. Green handles fulfillment, you're still representing yourself as a dispensary/clinic, which typically requires:
- Medical cannabis dispensary license
- Business registration
- Compliance with advertising laws

**Exception:** If you're only offering CBD products (no THC), licensing requirements may be less strict in some countries.

---

### Q: Does Popcorn Media provide GDPR/HIPAA compliance?

**A:** Yes. Popcorn Media is:
- **GDPR Compliant (EU):** Cookie consent, data export/deletion, audit logs
- **HIPAA Considerations (US):** Encryption (AES-256), access controls, audit logs (but we're not a HIPAA Business Associate - consult your lawyer)

**Your Responsibility:**
- Display Privacy Policy and Terms of Service on your storefront
- Collect patient consent for data processing
- Appoint a Data Protection Officer (DPO) if required in your country

---

### Q: Can I advertise cannabis products on social media?

**A:** **Depends on platform and country:**

**Facebook/Instagram:**
- **Allowed:** CBD products (no THC), wellness content, educational posts
- **Banned:** THC products, direct product sales links, "Buy Now" CTAs
- **Workaround:** Promote educational content (e.g., "Benefits of CBD"), not direct sales

**Twitter/X:**
- **Allowed:** More permissive, cannabis brands can advertise in legal markets
- **Check:** Twitter Ads policy for your region

**TikTok:**
- **Banned:** All cannabis content (even CBD)

**YouTube:**
- **Allowed:** Educational content (not direct sales)
- **Banned:** Links to storefronts in video descriptions

**Best Practices:**
- Focus on education, not sales ("Learn About CBD" vs. "Buy CBD")
- Use lifestyle imagery (wellness, nature) instead of cannabis plants
- Link to your "About" page, not product pages

---

### Q: How do I handle customer data privacy requests (GDPR)?

**Customer Rights (Under GDPR):**
1. **Right to Access:** Customer requests all data you have on them
2. **Right to Deletion:** Customer requests account deletion
3. **Right to Portability:** Customer requests data export (CSV/JSON)

**How to Handle:**
- **Tenant Admin → Customers**, find the customer
- Click **"Export Data"** (sends PDF with all order history, consultation data)
- Click **"Delete Account"** (permanently removes customer data)

**Timeline:** You must respond within **30 days** of receiving the request.

---

### Q: What happens if I violate cannabis advertising laws?

**A:** Consequences vary by country:
- **Warnings:** First offense is usually a warning from regulators
- **Fines:** €500 - €50,000 depending on severity
- **License Suspension:** Temporary or permanent loss of dispensary license
- **Platform Bans:** Facebook/Google may ban your business accounts

**Popcorn Media's Role:** We're not liable for your advertising practices. It's your responsibility to comply with local laws.

**Preventive Measures:**
- Consult a cannabis lawyer before launching campaigns
- Use age-gating on your storefront (18+ or 21+ depending on country)
- Display compliance disclaimers ("Medical prescription required")

---

## Still Need Help?

### Support Channels

**Tier 1: Self-Service**
- **Knowledge Base:** docs.budstack.to
- **Community Forum:** forum.popcornmedia.io (coming Q1 2025)

**Tier 2: Email Support**
- **Email:** support@popcornmedia.io
- **Response Time:** 24 hours (Starter), 12 hours (Growth), 4 hours (Pro)

**Tier 3: Priority Support (Pro Plan)**
- **Dedicated Slack Channel**
- **Phone Support:** Schedule calls via support@popcornmedia.io
- **Response Time:** 1 hour during business hours

**Tier 4: Managed Services ($199/month Add-On)**
- **White-Glove Onboarding**
- **Monthly Content Updates**
- **Dedicated Account Manager**

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Next Review:** March 2025
