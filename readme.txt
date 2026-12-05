=== HDWebmobile Invoices & Packing Slips ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: pdf invoice, packing slip, invoice, order receipt, shipping slip
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.3
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Print-ready invoices and packing slips for every WooCommerce order, saved as PDF from any browser, with secure role-based access control.

== Description ==

HDWebmobile Invoices & Packing Slips adds a clean, print-ready invoice and packing slip to every WooCommerce order. Customers get a "Download Invoice" and "Download Packing Slip" link on their order page, and admins get matching "Print" links on the Edit Order screen. Both open a standalone, print-optimized page -- click Print, choose "Save as PDF", and you have your PDF. No PDF library is bundled with this plugin, which keeps it small and avoids an entire category of library-specific bugs.

Every document request is checked before anything is shown -- this plugin never trusts an order ID alone. A request is authorized as the order's owner, an administrator, or (for guest orders) the order's own real secret key, using the same `hash_equals()`-based check WooCommerce's own core checkout pages use for guest order access.

= Key Features =
* On-demand Invoice (full line items, prices, totals, tax, payment method) and Packing Slip (shipping address and item quantities only, no prices) documents
* Print-ready HTML that becomes a PDF via the browser's own Print dialog -- no bundled PDF library, no extra plugin weight
* Upload your own logo and pick an accent color -- shown on every document, using the WordPress media library and color picker you already know
* Design fully overridable by a theme developer: copy the plugin's template to yourtheme/woocommerce/hdinv/document.php, the same override convention WooCommerce itself uses
* "Download Invoice" / "Download Packing Slip" links on the customer's My Account order page; matching "Print" links on the admin Edit Order screen
* Every document request is authorization-checked -- order owner, administrator, or a valid order key -- never a bare guessable order ID
* Shows any per-item options/customizations already attached to the order (e.g. from a product-options plugin) alongside each line item
* Works for guest and logged-in customers alike

= Scope & Limitations =
* No automatic email attachment -- documents are generated on demand, not auto-attached to WooCommerce's outgoing order emails, in this version
* No separate sequential invoice-numbering series -- the document uses the WooCommerce order number as its reference; some jurisdictions require a distinct, gapless invoice number for tax compliance, which this version doesn't provide
* No bulk/multi-order printing -- one order, one document, at a time

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-invoices-packing-slips/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-invoices-packing-slips/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-invoices-packing-slips` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > Invoices & Packing Slips** to set your business name, address, tax/VAT ID, and invoice footer note.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. It works on the order after it is created, so orders from the block-based and the classic Checkout are handled the same way.

= Will it work with my theme? =
Invoices and packing slips use their own print-ready layout, so your theme makes no difference.

= Does it send data to external services? =
No. It makes no remote requests and includes no tracking. Everything stays on your site.

== How to Use ==

= 1. Set your business details =
Go to **WooCommerce > Invoices & Packing Slips** (Screenshot 1) and fill in your business name, address, tax/VAT ID, and a footer note. Optionally upload a logo and pick an accent color -- these appear in the header, footer, and headings of every generated document.

= 2. Customers download their own documents =
On the My Account order view page, customers see "Download Invoice" and "Download Packing Slip" links. Clicking one opens a clean, standalone document (Screenshot 2) with a "Print / Save as PDF" button.

= 3. Admins print from the order screen =
On the admin Edit Order screen, a "Documents" section offers the same "Print Invoice" and "Print Packing Slip" links (Screenshot 3), authorized by your admin capability rather than an order key.

= 4. Save as an actual PDF =
Click "Print / Save as PDF" on the document page, then choose "Save as PDF" (or "Microsoft Print to PDF", depending on your OS/browser) in the print dialog.

= 5. Full design control for developers (optional) =
For complete visual control beyond the logo and accent color, a theme developer can copy `templates/hdinv/document.php` from the plugin to `yourtheme/woocommerce/hdinv/document.php` and edit it freely -- WooCommerce's own theme-override mechanism, so your custom version is never overwritten by a plugin update.

== Screenshots ==

1. The settings page: business name, address, tax ID, and footer note.
2. A generated invoice, with line items, options, totals, and payment method.
3. The "Documents" links on the admin Edit Order screen.

== Changelog ==

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: on-demand invoice and packing-slip documents, print-to-PDF with no bundled library, server-side authorization on every document request (order owner, admin, or a valid order key), logo and accent-color customization, theme-overridable template.
