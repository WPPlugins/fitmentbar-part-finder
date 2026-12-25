=== FitmentBar - Year Make Model & Parts Finder for WooCommerce ===
Contributors: fitmentbar
Tags: year make model, parts finder, woocommerce, fitment, compatibility
Requires at least: 6.3
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add a fast Year/Make/Model and OEM part-number compatibility finder, product fit badges, and WooCommerce CSV export to your WordPress store.

== Description ==

**FitmentBar** adds a fast **Year Make Model (YMM) search**, **OEM part-number lookup**, and **compatibility filter** to your WordPress or WooCommerce store without adding extra lookup tables to your WordPress database.

FitmentBar connects your site to a hosted fitment index so visitors can filter compatible parts by Year, Make, Model, Trim, or OEM part number in milliseconds. The widget renders inside a Shadow DOM container to stay visually consistent with your active theme.

### How to Configure and Use

1. Install and activate the plugin, then open **WooCommerce > FitmentBar** (or **Settings > FitmentBar** on non-WooCommerce sites).
2. Optional: click **Download WooCommerce Products CSV** to export your published products in 200-row batches, then upload the CSV on [fitmentbar.com](https://fitmentbar.com/#sandbox) to generate a hosted Catalog ID (`cat_...`).
3. Check **External Service Consent**, paste your Catalog ID, optionally adjust layout, theme, accent color, language, or attribution link visibility, and click **Save FitmentBar Settings**.
4. Insert the **FitmentBar Part Finder** Gutenberg block or `[fitmentbar]` shortcode on any page or post, or turn on automatic single-product Fit Badges and Compatibility Tables in settings.

### Key Features

* **Lightweight Storage & WooCommerce HPOS Ready**: Declares native `custom_order_tables` (HPOS) compatibility and writes zero rows to `wp_postmeta` or order tables.
* **5 Compatibility Topologies**: Classic 3-level Year / Make / Model, 4-level Year / Make / Model / Trim or Engine (YMMT), auto-collapsed 2-level Brand / Model, Maintenance Kits & Universal Fit parts, instant OEM# / Part# Cross-Reference search, and Spec-to-SKU filters (dimensions, tire sizes, bearings, belts).
* **Category Filter Pills & Saved Garage**: Shoppers filter matching parts by category in one click, and their selected machine stays saved across pages.
* **Automatic Product-Page Fit Badges & Compatibility Tables**: Enable one-click toggles to render a green "Confirmed Fit" / amber "Not Listed" badge and a searchable "Fits These Models" table on single WooCommerce product pages using each product's SKU.
* **Safe 200-Row Batched WooCommerce CSV Exporter**: Export published WooCommerce products (`Name, SKU, Regular price, Short description, Categories, Permalink`) in streamed 200-row batches with spreadsheet formula-injection protection for reliable exports on large catalogs.
* **Flexible Catalog Import**: Upload a WooCommerce CSV export, Excel file, or Google Sheet on FitmentBar to structure Brand, Model, Year, and OEM# compatibility rows.
* **Gutenberg Block & Shortcode**: Drop the **FitmentBar Part Finder** block or `[fitmentbar]` shortcode onto your Shop page, Homepage, Elementor template, or landing pages.
* **5 Built-In Storefront Languages**: Native localized UI for English (`en`), German (`de`), Japanese (`ja`), French (`fr`), and Spanish (`es`).
* **Privacy-First Explicit Opt-In**: Zero external scripts or API calls run on activation until an administrator explicitly checks the consent box and saves a hosted Catalog ID.

### Supported Store Verticals & Use Cases

* **Automotive & Motorcycle Parts**: Year / Make / Model / Maintenance Kits, batteries, brake pads, and filters.
* **Marine Outboards & Boating**: Horsepower, engine series, impellers, head gaskets, and OEM part-number cross-references.
* **Compact Tractors, Lawn & Outdoor Power**: Kubota, Yanmar, Iseki, John Deere, and mower blades or belts.
* **Forklifts & Heavy Material Handling**: Make / Model / Series replacement parts without gating buyers behind quote forms.
* **Espresso Machines & Small Appliances**: 2-level Brand / Model lookup for E61, Gaggia, La Pavoni, and Rancilio gaskets or screens.
* **HVAC, Water & Air Filters**: Nominal filter sizes (`16x25x1`, `20x25x4`), fridge filters, and HEPA replacements.
* **Printer Ink & Toner Cartridges**: 2-level Printer Brand / Model search plus OEM cartridge cross-reference (`TN-760`, `CF258A`).
* **Industrial Bearings, Belts & Tires**: Spec-driven ISO bearing numbers (`6204-2RS`, `61801`), V-belt profiles, and metric tire sizes.

== External Services ==

This plugin connects to the external [FitmentBar](https://fitmentbar.com/) compatibility search service **only after a site administrator explicitly checks the External Service Consent box and saves a valid hosted Catalog ID** in plugin settings.

* **External endpoints used**:
  * `https://fitmentbar.com/v1/embed.js` loads the isolated storefront widget runtime on pages where a FitmentBar block, shortcode, or automatic product-page badge/table is rendered.
  * `https://fitmentbar.com/api/catalog?id=<catalog_id>` fetches the merchant's public, read-only compiled compatibility index (product names, models, SKUs, prices, and store product links) from FitmentBar's edge cache.
  * `https://fitmentbar.com/api/event` optionally records non-PII storefront widget events (such as equipment selections or voluntarily submitted missed-model requests) so store owners can see popular equipment and unstocked demand.
* **Data transmitted**:
  * `Catalog ID` (`cat_...`) configured by the administrator.
  * `equipment` (for example, `brand model (year)`) and active widget `locale` (`en`, `de`, `ja`, `fr`, `es`) when a visitor interacts with the compatibility finder or submits a missed-model request.
  * `missed-model query string` when a visitor voluntarily submits the missing-model request form inside the widget.
  * Standard HTTP request metadata (IP address, User-Agent, Referer) processed transiently by FitmentBar's edge network, including a transient salted SHA-256 IP hash used strictly for abuse and rate-limiting (no raw IP addresses are stored).
  * No WordPress user accounts, customer emails, order records, or personal information are transmitted by this plugin.
* **Optional Attribution Link**: By default, the widget footer displays an optional `"Part Finder by FitmentBar"` link (`https://fitmentbar.com/?ref=embed`). This link is completely optional and can be disabled globally in **WooCommerce > FitmentBar** (**Attribution Link** checkbox), per Gutenberg block (**Hide "Part Finder by FitmentBar" link** toggle), or per shortcode (`[fitmentbar branding="false"]`), which emits `data-branding="false"`.
* **Service Provider Policies**:
  * WooCommerce Guide: [https://fitmentbar.com/solutions/woocommerce-part-finder/](https://fitmentbar.com/solutions/woocommerce-part-finder/)
  * Privacy Policy: [https://fitmentbar.com/privacy/](https://fitmentbar.com/privacy/)
  * Terms of Service: [https://fitmentbar.com/terms/](https://fitmentbar.com/terms/)

== Installation ==

1. Upload the `fitmentbar-part-finder` folder to `/wp-content/plugins/` or install via **Plugins > Add New**.
2. Activate the plugin through the **Plugins** screen in WordPress.
3. Open **WooCommerce > FitmentBar** (or **Settings > FitmentBar** on non-WooCommerce sites).
4. Click **Download WooCommerce Products CSV** to export your catalog in safe 200-row batches, then upload it on [fitmentbar.com](https://fitmentbar.com/#sandbox) to publish a free hosted Catalog ID (`cat_...`).
5. Check **External Service Consent**, paste your Catalog ID, choose your layout, theme, and language, and click **Save FitmentBar Settings**.
6. Add the **FitmentBar Part Finder** block or `[fitmentbar]` shortcode to any page, or enable automatic Product-Page Fit Badges and Compatibility Tables in settings.

== Frequently Asked Questions ==

= Does FitmentBar work with WooCommerce HPOS? =

Yes. FitmentBar declares native `custom_order_tables` (HPOS) compatibility and never queries or writes to WooCommerce order tables or `wp_postmeta`.

= Do I need a clean ACES/PIES spreadsheet to get started? =

No. Use the built-in batched CSV exporter to download your existing WooCommerce products and drop the file into FitmentBar's sandbox, which parses messy product titles and descriptions into structured compatibility rows automatically.

= Is there a free plan? =

Yes. FitmentBar includes a free tier (up to 250 fitment rows with unlimited storefront CDN lookups and a 1,500-row free sandbox) plus flat-rate paid tiers for larger catalogs (15,000 to 250,000 rows) with no visitor traffic surcharges. See [fitmentbar.com](https://fitmentbar.com/#pricing) for details.

= Does the plugin load external scripts before I configure it? =

No. Zero external scripts or API requests are made until an administrator explicitly enables External Service Consent and saves a valid Catalog ID.

= Can I override layout, theme, or mode per shortcode placement? =

Yes. Use shortcode attributes such as `[fitmentbar layout="card" theme="dark" locale="de" branding="false"]`, `[fitmentbar mode="badge" sku="SKU-123"]`, or `[fitmentbar mode="table" sku="SKU-123"]`.

== Screenshots ==

1. Storefront Year-Make-Model and OEM# cross-reference part finder bar rendered on a demo parts store with category filter pills.
2. Saved Garage chip with automatic product-page Confirmed Fit / Not Listed badges and searchable Fits These Models compatibility table.
3. WordPress and WooCommerce admin settings screen featuring explicit opt-in consent, optional attribution toggle, automatic product-page toggles, and the 200-row batched CSV exporter.
4. Responsive 390px mobile storefront view showing the part finder bar, category filter pills, and compatibility table with zero horizontal overflow.

== Changelog ==

= 1.0.0 =
* Initial release: WooCommerce HPOS compatibility, explicit opt-in FitmentBar embed integration, 200-row batched CSV exporter with formula neutralization, `[fitmentbar]` shortcode, Gutenberg block, 5 storefront languages, and automatic WooCommerce product-page Fit Badge and Compatibility Table hooks.

== Upgrade Notice ==

= 1.0.0 =
Initial release of FitmentBar - Year Make Model & Parts Finder for WooCommerce.
