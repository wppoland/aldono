=== Aldono - Product Options for WooCommerce ===
Contributors: motylanogha
Tags: product addons, woocommerce product addons, woocommerce product options, woocommerce product fields, extra product options
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Requires Plugins: woocommerce
Stable tag: 1.6.8
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add WooCommerce product options, product add-ons and custom product fields before add to cart.

== Description ==

Aldono lets store owners offer WooCommerce product options, product add-ons and custom product fields that customers pick before adding a product to the cart: gift wrapping, an engraving message, an extended warranty or a colour choice.

For each product you define a list of add-ons in the WooCommerce product editor. Every add-on has a label, a field type, an optional required flag, an optional price, and optional help text.

* **Field types**, a text line, a multi-line textarea, a number, a date picker, a checkbox, a select drop-down, or a group of radio buttons.
* **Text limits**, set minimum and maximum character lengths for text and textarea product options.
* **Checked input**, a number must be numeric, a date must be a real calendar date, and a select or radio must post one of its own choices.
* **Date limits**, a date field can set the earliest and the latest day a customer can pick, in days from today (for example from 2 to 30 days ahead). The date picker greys out the other days and add to cart refuses them.
* **Price deltas**, give an add-on (or each select or radio choice) a price; the amount is added to the cart line total automatically. Taxes apply to it like to the product, and the price beside each option is shown the way your store displays prices, including or excluding tax.
* **Help text**, an optional description under each option's label, and an optional placeholder inside empty text, textarea and number fields.
* **Live subtotal**, the product page shows the line total (product price plus chosen options, times the quantity) as the cart will display it, updated as options, quantity and variations change.
* **Free or paid**, leave the price at zero for free options such as a personalised message.
* **Cart & order display**, the customer's choices appear in the cart, at checkout, and on the order.
* **Display settings**, choose the group heading, show or hide option prices, toggle the required-field asterisk, and wrap the options in a bordered card, all from the Add-Ons settings page.

Add-on definitions are stored as standard product meta, no custom database tables, so the plugin itself stays small and fast.

Settings live under **WooCommerce > Add-Ons**. Removing the plugin cleans up its own options; your per-product definitions are kept as product meta so re-installing restores them.

The code is developed in the open at [github.com/wppoland/aldono](https://github.com/wppoland/aldono), that's the place to report a bug or suggest a field type you'd like to see.

Reporting a security issue: email security@wppoland.com, and under our [coordinated disclosure policy](https://plogins.com/security/) we acknowledge reports within 72 hours, assess within 5 working days, and aim to patch or withdraw a confirmed critical issue within 7 days. Security updates are provided for 5 years from the release of each major version.

== Aldono Pro ==

Aldono Pro is a separate paid plugin that extends Aldono.

Included in Aldono:

* Field types
* Text limits
* Paid and free options
* Field validation
* Price adjustment

Aldono Pro adds:

* Conditional logic
* Front-end hiding
* Server-side validation
* File uploads
* Quantity-based options
* Swatches
* Per-option inventory

The free edition is not a trial and its features stay available without a time limit.

* **Aldono Pro** - [plogins.com/aldono-pro/](https://plogins.com/aldono-pro/)
* **Compare editions and pricing** - [plogins.com/aldono-pro/pricing/](https://plogins.com/aldono-pro/pricing/)
* **PRO documentation** - [plogins.com/aldono-pro/docs/](https://plogins.com/aldono-pro/docs/)

== Installation ==

1. Upload the plugin to `/wp-content/plugins/aldono`, or install via Plugins > Add New.
2. Activate it. WooCommerce must be active.
3. Edit a product, open the **Add-Ons** tab in the Product data panel, and add your options.

== Frequently Asked Questions ==

= Documentation and links =

* **Documentation**: [plogins.com/aldono/docs/](https://plogins.com/aldono/docs/)
* **Plugin page**: [plogins.com/aldono/](https://plogins.com/aldono/)
* **Source code**: [github.com/wppoland/aldono](https://github.com/wppoland/aldono)
* **Bug reports and feature requests**: [github.com/wppoland/aldono/issues](https://github.com/wppoland/aldono/issues)
* **Aldono Pro**: [plogins.com/aldono-pro/](https://plogins.com/aldono-pro/)


= Does it require WooCommerce? =

Yes. WooCommerce must be installed and active.

= Where do customers see the options? =

On the single product page, just above the Add to cart button. Their selections then show in the cart, at checkout, and on the order.

= What field types are included? =

The free version includes text, textarea, number and date fields, checkboxes, select drop-downs and radio buttons. Each field can be free or add a price to the cart line; a select or radio can price each choice separately.

= Can a product option change the price? =

Yes. Add a price to the row itself or to individual select or radio choices, and Aldono adds that amount to the WooCommerce cart line.

= Can I make a product option required? =

Yes. Tick the Required checkbox for an option, and the product cannot be added to the cart until the shopper completes it.

= Can I limit text option length? =

Yes. Text and textarea add-ons can have minimum and maximum character limits. The storefront shows a live counter and the server validates the same limits before add to cart. Date add-ons can have an earliest and a latest day, counted in days from today in your site's time zone; leave a field empty for no limit.

= Does it create custom database tables? =

No. Add-on definitions are stored as product meta.

= Does it support file uploads or conditional logic? =

Those are PRO features. Aldono FREE focuses on fast text, textarea, number, date, checkbox, select and radio product options.


= Does this plugin work on WordPress Multisite? =

Yes. This plugin is compatible with WordPress Multisite. Network activate it or activate it on individual sites; each site keeps its own settings and data.

== Screenshots ==

1. Text, checkbox, select and radio options on a product page, each with its price, and the live subtotal under them.
2. Settings in the WordPress admin.
3. On a mobile device.
4. The live subtotal under the product options, updated as options are picked.
== External Services ==

Aldono does not connect to any external services. It sends no data off your site and loads no remote scripts, fonts or trackers, its admin and storefront CSS/JS are served from the plugin folder on your own server. Your add-on definitions are stored as product meta (`_addons_definitions`) and the display settings in a single option (`addons_settings`), all kept in your WordPress database.

== Translations ==

Aldono is fully translatable and ships the `aldono.pot` template. Translations are delivered by WordPress.org language packs from translate.wordpress.org, which is where Polish, German and Spanish are being contributed; the package itself carries no compiled translation files.

== Privacy ==

Aldono stores its settings and each product's option definitions in your WordPress database, and keeps a shopper's chosen options in the WooCommerce cart and on the order line item; it sets no cookies of its own and sends no data off-site. Deleting the plugin removes its options and the PRO notice dismissal user meta. The option definitions you set on products (the `_addons_definitions` product meta) are your own store configuration, and the options shoppers chose (order line item meta, including any text they typed) are part of the order, so both stay in the database.

Full details: [plogins.com/aldono/privacy/](https://plogins.com/aldono/privacy/)

== Changelog ==

= 1.6.8 =
* Fixed: the readme and privacy notes now say that product option definitions and the options chosen on order lines stay after the plugin is deleted.

= 1.6.7 =
* Removed an unused field from the PRO notice config that still carried old release wording.

= 1.6.6 =
* PRO notice on the settings screen: cards corrected to what the PRO plugin does, and plainer wording.

= 1.6.5 =
* Fixed: the live subtotal counts an add-on's own quantity when Aldono Pro sets one, so it matches the cart.
* Fixed: in the product editor, the row text input styles no longer stretch inputs an add-on stacks in a column (Aldono Pro's rule value field was 12rem tall).

= 1.6.4 =
* The radio group title stays inside the options card on Storefront.
* Product data: the price and min/max fields keep a visible label once filled, and "Required" no longer slides into the WooCommerce label column.

= 1.6.3 =
* Plugins list shows a shortcut to the settings screen.

= 1.6.2 =
* Changed: dark styling follows the theme's color scheme instead of the visitor's operating system, so widgets stay light on light themes; older browsers keep the previous behaviour.

= 1.6.1 =
* Changed: every option row now keeps a fixed internal id across saves (nothing changes on screen). Aldono Pro uses it so a conditional rule keeps pointing at the same option when other options are added or removed.

= 1.6.0 =
* Fixed: "Order again" in My Account put the product back without its options, and a product with a required option could not be reordered at all. The options of the old order now come back, at today's prices; one that no longer exists is left out, and a required option added since then has to be picked again.
* Changed: on a product page with options, the Stripe and WooPayments express pay buttons (Apple Pay, Google Pay, WooPay) are hidden. They add the product without the options form, so choices were lost and a required option was skipped. The buttons still show in the cart and at checkout.

= 1.5.1 =
* Fixed: a date option saved with the earliest day after the latest day refused every date. The two are now swapped on save.

= 1.5.0 =
* New: date options can set the earliest and the latest day the customer can pick, in days from today. The date picker offers only those days and add to cart refuses a date outside them. Empty means no limit, so existing date options are unchanged.

= 1.4.5 =
* Fixed: deleting the plugin on a multisite network now removes its settings from every site, not only the main one.

= 1.4.4 =
* Fixed: the site could fatal ("Unknown named parameter") when another Plogins plugin with an older copy of the shared library was active. The plugin's bundled copy now lives under its own namespace.

= 1.4.3 =
* Links point at the new plogins.com address and the renamed GitHub repository.

= 1.4.2 =
* The Upgrade to PRO links open the pricing page in the admin's language where plogins.com has one, and tell plogins.com which plugin the visit came from (utm_source, utm_medium and utm_campaign in the link). Nothing is sent from your site.
* Readme: the PRO section lists what the free plugin includes and what the paid edition adds as two lists, which WordPress.org can display (it does not display tables).

= 1.4.1 =
* Readme only: a PRO section with links to the paid edition.

= 1.4.0 =
* Fixed: the price beside an option ignored taxes. With prices entered excluding tax and shown including tax, an option labelled 10.00 added 12.30 at 23% VAT. Option prices are now shown the way the store displays prices, so the label matches what the cart adds.
* Changed: the live subtotal now also shows when taxes change displayed prices, in all four combinations of prices entered with or without tax and shown with or without tax. With one tax rate per product it matches the cart line to the cent. It stays hidden when the shop and the cart are set to display taxes differently.
* New: an optional description under each option's label and an optional placeholder for text, textarea and number options, set per option in the product editor.
* Fixed: a required checkbox option now shows the required marker like the other field types.
* Fixed: the price beside a chosen option in the cart, at checkout, in the order confirmation and in the admin order was the amount as entered, without tax. It is now shown the way the cart displays prices, and new orders store it that way. Existing orders keep what they stored.
* Fixed: an option field posted as a list instead of text is now ignored instead of being read as the word "Array".

= 1.3.0 =
* New: a live subtotal under the product options. It adds the price of each chosen option to the product price, multiplies by the quantity, updates as options and quantity change and when a variation is chosen, and uses the store currency format. It is shown on simple and variable products when add-on prices are visible and taxes leave displayed prices unchanged; otherwise it stays hidden rather than show a figure the cart would not charge.

= 1.2.1 =
* Fixed: the mini cart and the header cart showed each line at the product's base price, without its add-ons, under a subtotal that included them. The add-on price is now on the line as soon as it is in the cart.
* Fixed: the price shown beside a choice in the order, the REST API, exports and plain-text emails is plain text. It used to keep the currency symbol as an HTML entity, such as &euro;.
* Fixed: with Add-ons switched off, carts no longer list priced choices that are not charged, and new orders no longer record them.

= 1.2.0 =
* The upgrade notice no longer lists per-character text pricing, which Aldono Pro does not ship.
* New field types: Radio (a choice list with a price per choice, like Select), Textarea (multi-line text that keeps its line breaks, with the same minimum and maximum length as Text), Number (must be numeric, adds the row price when filled) and Date (the browser's date picker, must be a real date).
* A number or date that does not parse is refused at add to cart with its own message, and a radio choice that is not one of its options is refused like a select.
* The choices box in the product editor shows only for Select and Radio, and the character limits only for Text and Textarea.
* Character limits are checked only on Text and Textarea fields, so a limit left over from a type change no longer blocks a select or checkbox.

= 1.1.4 =
* The upgrade notice's "Coming soon" and "Get notified" labels are English source strings for every language; Polish sites used to get their own Polish source text, which translators in other languages then saw untranslated.

= 1.1.3 =
* Security (low): the add-on fields on the product page now carry a nonce, and no add-on choice is read from the request unless it verifies. A page cached past the nonce lifetime asks the shopper to reload.
* A select choice must be one of the options defined for it and a checkbox must post its own value; anything else is refused at add to cart.
* The option definitions posted from the product editor are sanitised as soon as they are read, before any field is validated.

= 1.1.2 =
* Code comment correction only: the add-on value reader said WooCommerce checks a nonce on add-to-cart. It does not, the form is public, so the comment now says why no nonce is verified. No behaviour change.

= 1.1.1 =
* The sidebar upgrade promo now follows the same dismissal as the banner. Dismissing the banner used to leave a full-height advert on the settings screen for good, which is not what the WordPress.org guideline on upgrade prompts means by used with moderation.

= 1.1.0 =
* Renamed to Aldono. The WordPress.org review team asks a plugin name to lead with a distinctive, coined identifier rather than a generic descriptive word. Aldono is Esperanto for an addition. The text domain follows the name; the stored add-on definitions, the settings and every hook are unchanged.

= 1.0.11 =
* Fixed: the PRO upgrade promo kept selling to people who had already bought the paid edition. Only the banner could be dismissed, so the sidebar promo and the locked feature cards followed a paying customer around for good. The promo now checks whether the paid edition is active and steps aside when it is.
* Fixed: arrow glyphs in the admin menu paths, and in the strings handed to translators. An arrow inside a translatable string makes the glyph every translator's problem and changes the layout in any locale that drops it.

= 1.0.10 =
* Fixed: deleting the plugin left the per-user "dismiss" flag from the PRO notice in the database. Uninstall now removes it for every user, not just the one who dismissed it.

= 1.0.9 =
* Fixed the heading above the product options always printing in English. "Product options" was a packaged default rather than a translatable string, so it never reached the translation file and a shop running in Polish, German or Spanish still showed English above the fields. It is now translated with the rest of the plugin, so it follows the site language as soon as a translation for it exists. Translations are delivered by WordPress.org language packs, not bundled in this download, so on a site with no pack for this plugin the heading stays English until one is published.
* Your own heading is untouched. Only a heading still set to the exact English default is reset so the translation can take over.
* Added a "Show the heading above the options" switch. Hiding the heading used to mean clearing the field, which now means "use the default"; if you had cleared it, the switch is set to off for you on update, so nothing changes on your product pages.

= 1.0.8 =
* Renamed to Plogins Add-Ons - Product Options for WooCommerce so the name leads with the brand rather than a generic word, which is what the WordPress.org plugin review team asks for. The plugin slug is unchanged.

= 1.0.7 =
* Tested against WordPress 7.1. Verified by activating this build on a clean 7.1 install with WooCommerce 11.1, not by editing the header.

= 1.0.6 =
* Fixed the PRO promo on the settings screen quoting a price in PLN. PRO is priced and charged in EUR, so an admin on a Polish site was shown a zloty amount and then billed in euro, and the zloty figure was a fixed conversion that drifted from the real charge as the rate moved. The promo now shows the euro price that is actually taken.

= 1.0.4 =
* Translations: completed Polish, German and Spanish for the PRO upgrade panel.

= 1.0.3 =
* Accessibility improvements to the admin and storefront markup.
* Fixed low-contrast admin headings under an OS dark-mode preference.

= 1.0.2 =
* Added bundled Polish, German and Spanish translations for the plugin interface.

= 1.0.1 =
* First stable release.

= 0.3.1 =
* Renamed to Plogins Add-Ons for WooCommerce for a more distinctive plugin name.

= 0.3.0 =
* Add minimum and maximum character limits for text add-ons, with storefront counters and server-side validation.

= 0.2.0 =
* Add a customisable group heading shown above the add-on fields on the product page.
* Add display settings: show/hide option prices, toggle the required-field asterisk, and an optional bordered card style.
* Add an uninstall routine that removes the plugin's own options (product definitions are preserved as product meta).

= 0.1.0 =
* Initial release.

== Upgrade Notice ==

= 1.1.3 =
Security release. Default installations are exposed only to forged add-to-cart requests carrying add-on values. Update, nothing else to do.
