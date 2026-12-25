# Storefront

Storefront is an open-source online shop website for businesses that use Spree Commerce. It provides everything shoppers see and use, from browsing products to paying for an order and checking its status.

It works together with a Spree Commerce server, which manages the products, prices, stock and orders. You can change the design and features freely because you have the full source code.

## What problem does it solve?

Building an online shop from scratch takes a long time. Product pages, carts, checkout, payments and customer accounts all have to work reliably before the first sale.

Storefront provides these parts ready to adapt to your brand. This offers three benefits:

- **A faster start**: begin with a working shop instead of a blank page.
- **Freedom to customize**: change the look, layout and features without the limits of a fixed theme.
- **One website for several markets**: serve different countries, currencies and languages from the same installation.

## Key features

### Shopping

- **Product browsing**: shoppers can explore categories, search, sort, and filter by price, availability and options such as size or color.
- **Product pages**: show images, descriptions, prices and available options.
- **Shopping cart**: add products, change quantities and remove items. The cart is remembered between visits for up to 30 days.

### Checkout and payment

- **One-page checkout**: address, delivery and payment are completed on a single page.
- **Guest or account checkout**: shoppers can buy without creating an account.
- **Online payments**: accept payments through Stripe, PayPal or Adyen. Express options such as Apple Pay and Google Pay are available through Stripe.
- **Offline payments**: support methods such as bank transfer or cash on delivery.
- **Discounts and balances**: accept coupon codes, gift cards and store credit.
- **Multiple shipments**: handle orders that are sent in more than one delivery.

### Customer accounts

- **Order history**: customers can review past orders and their status.
- **Saved details**: customers can manage their profile, addresses and saved payment methods.
- **Gift cards**: customers can view the gift cards linked to their account.
- **Personal data requests**: customers can confirm a request about their personal data through a link sent by email.

### Wholesale

An optional wholesale area lets you sell to business customers from the same website.

- **Applications and approval**: businesses apply for an account, and your team approves them in Spree.
- **Restricted access**: require sign-in to enter, or show products but hide prices until the buyer signs in.
- **Business pricing**: approved buyers see the prices set for them in Spree.
- **Quick order**: buyers can order by product code without opening each product page.

The wholesale area is hidden until you turn it on.

### Running and promoting the shop

- **Countries and languages**: show the right currency and language for each market. Text is included in English, German, Spanish, French and Polish.
- **Customer email**: send messages for order confirmation, cancellation, shipment and password reset.
- **Search engine support**: page titles, descriptions, product data and a sitemap are generated automatically.
- **Measurement**: connect Google Tag Manager to record shopping activity, and Sentry to detect errors.
- **Store policies**: display policies managed in Spree and ask customers to accept them.

## How does it work?

Storefront is the part of the shop that customers see. Spree Commerce is the part that holds the business data and applies the rules. The two communicate through an API, which is a standard way for software to exchange information.

### When a shopper visits

1. **Open**: the shopper opens the website, and Storefront selects the country and language.
2. **Request**: the Storefront server asks Spree for the products and prices for that market.
3. **Display**: Storefront builds the page and sends it to the shopper's browser.

### When a shopper places an order

1. **Cart**: the shopper adds products, and Spree calculates the prices.
2. **Details**: the shopper enters an address and chooses a delivery method. Spree updates the delivery cost, tax and total.
3. **Payment**: the shopper pays through the selected payment service.
4. **Order**: Storefront asks Spree to complete the order. Spree checks that it can be placed, for example that the items are in stock.
5. **Confirmation**: the shopper sees the order confirmation page. If email is configured, Spree notifies Storefront, which sends a confirmation message.

## Who does what?

| Part | Role |
| --- | --- |
| Storefront (this repository) | Displays the shop, cart, checkout and customer account pages, and sends customer email. |
| Spree Commerce | Stores and manages products, prices, stock, customers, orders, taxes and delivery options. |
| Payment service | Processes the payment and handles card details. |
| Email service | Delivers messages to customers through Resend. |

Storefront has no database of its own. Products and orders are managed in the Spree administration screens.

## Security and customer data

- **Card details**: customers enter card details in fields provided by the payment service, so they do not pass through the Storefront server.
- **Sign-in information**: sign-in and cart details are kept in protected cookies that scripts in the browser cannot read.
- **Verified notifications**: messages from Spree are checked for a valid signature before any email is sent.
- **Error reports**: personal data is not included in Sentry reports by default. Turn it on only if your privacy policy allows it.

Measurement tools may require visitor consent in some countries. You are responsible for obtaining it.

## Getting started

You need Node.js 22, pnpm 10 and a running Spree Commerce server.

1. Install the required packages.

```bash
pnpm install
```

2. Copy the file .env.local.example and name the copy .env.local.
3. Enter the address of your Spree server and its publishable key.

```env
SPREE_API_URL=your_spree_server_address
SPREE_PUBLISHABLE_KEY=your_publishable_key
```

4. Start the website.

```bash
pnpm dev
```

5. Open localhost:3001 in your browser.

Products appear once they have been added and published in Spree.

## Optional settings

Add these settings when you need the related feature. The file .env.example explains each one.

| Feature | What it needs |
| --- | --- |
| Card payments through Stripe | A Stripe publishable key, and Stripe set up in Spree |
| PayPal or Adyen payments | The payment method set up in Spree |
| Customer email | A Resend API key, a sender address and a webhook created in Spree |
| Wholesale area | The code of a wholesale channel created in Spree |
| Shopping measurement | A Google Tag Manager ID |
| Error monitoring | A Sentry account |
| Shop name and search descriptions | Your shop's name, address and description |

## Before opening your shop

- Replace the sample name, images and text with your own.
- Set the public website address, default country and default language.
- Set up markets, taxes, delivery methods and store policies in Spree.
- Place test orders using the payment service's test mode, including failed payments and refunds.
- Confirm that each customer email arrives and shows the correct information.
- Use HTTPS on the live website.

You can run the website on Vercel, with Docker, or on any server that supports Node.js. A Docker build needs access to your Spree server because some pages are prepared during the build.

## Version note

This repository is based on a development version prepared for Spree 6.0. Check that it is compatible with your Spree server, and test it thoroughly before using it for a live shop.

## License

This project is released under the MIT license. You may use, modify and distribute it, including for commercial purposes, as long as you keep the copyright and license notice.

It is based on the Spree Storefront project by Spree Commerce. The Spree Commerce server is separate software with its own license.
