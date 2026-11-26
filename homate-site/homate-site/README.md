# Homate Blends website

A plain HTML/CSS site. No build step, no Wix. Works on Netlify, Hostinger or any static host.

## Files
- `index.html`: the home page with all 17 blends
- `styles.css`: colours, fonts and layout
- `privacy.html`: privacy policy (mentions the Meta Pixel; review it before going live)
- `images/cut/`: the product photos with backgrounds removed (add new ones here as .webp or .png)

## 1. Meta Pixel ID
The Pixel ID `1786567952632409` is set in **both** places near the top of `index.html` (inside the "Meta Pixel Code" block). To change it, replace it in both places.
Find the ID in Meta Events Manager, under Data sources, after you select your Pixel. It is a 15–16 digit number.

The site already sends:
- **PageView** on every visit
- **InitiateCheckout** every time someone taps a "Buy on Amazon" button (with the product name)
- **Contact** when someone taps the WhatsApp button in the "Questions? Talk to Us" section

## 2. Preview it on your computer
Double-click `index.html` to open it in Chrome.

## 3. Put it online with Netlify (free)
1. Go to https://app.netlify.com/drop and sign in.
2. Drag this whole folder onto the page. Netlify gives you a link like `something.netlify.app`.
3. To use your own domain: in Netlify, open the site, then Domain management, then Add a domain. Netlify shows the DNS records to add at the company where you bought the domain.

## 4. Check the Pixel
Install the "Meta Pixel Helper" Chrome extension, open your live site, and check that PageView shows up. Tap a "Buy on Amazon" button and check that InitiateCheckout shows up, then tap the WhatsApp button and check for Contact.

## Changing products
Each blend is one `<li class="blend">` block in `index.html`. Copy a block to add a product, delete one to remove it, and put the photo in `images/cut/`. Each product's "Buy on Amazon" button links to `https://www.amazon.in/dp/<ASIN>`; change the ASIN to point it at a different listing.

The five "Our Main Masalas" are chosen in the same way: edit that section of `index.html` to swap one.


The WhatsApp number (+91 84420 88808) appears once, in the "Questions? Talk to Us" section of `index.html`, and in `privacy.html`. To change it, search and replace `918442088808` and the written number.
