=== WPC Composite Products for WooCommerce ===
Contributors: wpclever
Donate link: https://wpclever.net
Tags: woocommerce, wpc, composite, component, kits
Tested up to: 7.2
Stable tag: 8.1.2
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

WPC Composite Products provide a powerful kit-building solution for WooCommerce store.

== Description ==

**WPC Composite Products for WooCommerce** is a quintessential plugin for every online shop out there that based their business on WooCommerce platform. This powerful tool can make your sales skyrocket and increase your business’s online visibility. By creating a comprehensive deal of various products, this plugin acts as a kit-builder which allows cross-selling of various product types. Customers can build a whole computer from a list of variable parts or get an amazing deal of awesome components. Indeed, a tool that should not be missed for any online store.

= Live demo =

Visit our [live demo](https://demo.wpclever.net/wooco/ "live demo") here to see how this plugin works.

= Basics to create a composite product =

https://www.youtube.com/watch?v=SJIU2Wwfu28

= Features =

- AJAX responsive search using keywords
- Drag & drop to rearrange the order of components
- Add a short description for each component
- Set the discount price by percentage
- Set the default product for each component
- Set the default quantity for each component product
- Mark a component product as required or optional
- Allow customizing the quantity of each component
- Set the min/max quantity for each component
- Configure total limits: required min/max amount of the composite total (NEW)
- Customizable text for null selection option
- Adjustable Before/ After texts
- Auto-calculate the price based on changes in quantity
- Component products are inventory-managed just like standalone sales

= Premium Version =

- Use Step-by-step and Accordion layout for components
- Use Categories, Tags, or Attributes as the source for component options

= Not what you needed? =

Please try other plugins from us:

- [WPC Product Bundles](https://wordpress.org/plugins/woo-product-bundle/ "WPC Product Bundles")
- [WPC Frequently Bought Together](https://wordpress.org/plugins/woo-bought-together/ "WPC Frequently Bought Together")
- [WPC Grouped Product](https://wordpress.org/plugins/wpc-grouped-product/ "WPC Grouped Product")
- [WPC Force Sells](https://wordpress.org/plugins/wpc-force-sells/ "WPC Force Sells")
- [WPC Linked Variation](https://wordpress.org/plugins/wpc-linked-variation/ "WPC Linked Variation")

== Installation ==

1. Please make sure that you installed WooCommerce
2. Go to plugins in your dashboard and select "Add New"
3. Search for "WPC Composite Products," Install & Activate it
4. Now when you create/edit a product, you can choose product data is "Smart composite," then add as many components as you want
5. Almost done! Click Save and see the result

== Changelog ==

= 8.1.2 =
* Fixed: Required two taps to select component products in List and Grid layouts on mobile devices
* Fixed: Security - hardened input sanitization, output escaping, nonce verification, and AJAX capability checks
* Updated: Compatible with WP 7.2 & Woo 11.4

= 8.1.1 =
* Fixed: Security - hardened wooco_ids sanitization across all cart, session, and order entry points (disallows "%" and rebuilds strictly from whitelisted id/qty/key components) and ensured order/cart item variation meta keys are HTML-escaped

= 8.1.0 =
* Fixed: Component and composite prices were reverted to the regular price in the cart by WooCommerce 11.1+ (scheduled sale price reconciler)

= 8.0.9 =
* Fixed: Security - validate on the server that each selected product belongs to its component
* Fixed: Security - enforce the Multiple selection setting and the quantity/total limits of components and composites on the server

= 8.0.8 =
* Fixed: Component products remained in the cart without their parent when the composite was removed by WooCommerce during session restoration (e.g. out of stock)

= 8.0.7 =
* Added: Filter `wooco_display_composite_total` to show the base price on the main product instead of the calculated total
* Fixed: The original price was hidden in the block cart when the total was disabled

= 8.0.6 =
* Fixed: A component without a default product could show variations of an unrelated product

= 8.0.5 =
* Fixed: Minor JS/CSS issues in the backend
* Updated: Compatible with WP 7.1 & Woo 11.2

= 8.0.4 =
* Fixed: Alert flashes when the page loads

= 8.0.3 =
* Updated: Optimized the code
* Updated: Compatible with WP 7.1 & Woo 11.1

= 8.0.2 =
* Fixed: Edit link on the cart page

= 8.0.1 =
* Fixed: Incorrect rounding price for component products

= 8.0.0 =
* Added: The "Selected Products" section allows you to easily review all products selected across the components

= 7.8.9 =
* Updated: Optimized the code
* Updated: Compatible with WP 7.0 & Woo 10.9

= 7.8.8 =
* Updated: Optimized the code

= 7.8.7 =
* Fixed: Minor JS/CSS issues in the backend

= 7.8.6 =
* Updated: Optimized the code
* Updated: Compatible with WP 7.0 & Woo 10.8

= 7.8.5 =
* Fixed: Error with Store API

= 7.8.4 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.9 & Woo 10.7

= 7.8.3 =
* Updated: Optimized the code

= 7.8.2 =
* Fixed: PHP Error with PHP version lower than 8.0

= 7.8.1 =
* Fixed: Error on the WC Blocks

= 7.8.0 =
* Updated: Optimized the code for better performance

= 7.7.0 =
* Fixed: Minor JS/CSS issues in the backend
* Updated: Compatible with WP 6.9 & Woo 10.6

= 7.6.9 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.9 & Woo 10.5

= 7.6.8 =
* Fixed: Incorrect price when using discount

= 7.6.7 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.9 & Woo 10.4

= 7.6.6 =
* Fixed: Minor JS/CSS issues

= 7.6.5 =
* Updated: Optimized the code

= 7.6.4 =
* Added: Import/export settings
* Added: Edit link for composite products on the cart page
* Updated: Compatible with WP 6.8 & Woo 10.3

= 7.6.3 =
* Added: Option to show/hide the plus/minus button
* Updated: Optimized the code

= 7.6.2 =
* Added: Filter hook 'wooco_component_product_image'
* Updated: Compatible with WP 6.8 & Woo 10.2

= 7.6.1 =
* Fixed: Get incorrect SKU for variations
* Updated: Compatible with WP 6.8 & Woo 10.1

= 7.6.0 =
* Updated: Optimized the code

= 7.5.9 =
* Fixed: Missing component products when using SKU

= 7.5.8 =
* Updated: Optimized the code

= 7.5.7 =
* Fixed: Minor JS/CSS issues in the backend
* Updated: Compatible with WP 6.8 & Woo 9.9

= 7.5.6 =
* Updated: Optimized the code

= 7.5.5 =
* Fixed: Get the product with a numeric SKU

= 7.5.4 =
* Fixed: Minor JS/CSS issues in the backend

= 7.5.3 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.8 & Woo 9.8

= 7.5.2 =
* Fixed: Shipping fee

= 7.5.1 =
* Fixed: Minor JS/CSS issues

= 7.5.0 =
* Fixed: Compatible with WooCommerce's Cart Block

= 7.4.2 =
* Fixed: Plus/minus button

= 7.4.1 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.7 & Woo 9.6

= 7.4.0 =
* Added: Order by 'menu_order'

= 7.3.9 =
* Updated: Compatible with WP 6.7 & Woo 9.4

= 7.3.8 =
* Fixed: Minor JS/CSS issues on the frontend

= 7.3.7 =
* Fixed: Minor JS/CSS issues on the backend

= 7.3.6 =
* Fixed: Remove option none for required components that have only one product

= 7.3.5 =
* Added: Drag & drop to rearrange selected products

= 7.3.4 =
* Added: Filter hooks 'wooco_cart_item_price', 'wooco_cart_item_subtotal', 'wooco_order_item_subtotal'

= 7.3.3 =
* Updated: Compatible with WP 6.5 & Woo 9.0

= 7.3.2 =
* Fixed: Minor JS/CSS issues in the backend

= 7.3.1 =
* Fixed: Import & Export
* Updated: Compatible with WP 6.5 & Woo 8.9

= 7.3.0 =
* Updated: Compatible with WP 6.5 & Woo 8.8

= 7.2.9 =
* Fixed: Quantity input

= 7.2.8 =
* Fixed: Vulnerability on the function ajax_save_components

= 7.2.7 =
* Added: Count selected products

= 7.2.6 =
* Updated: Compatible with WP 6.4 & Woo 8.7

= 7.2.5 =
* Fixed: Auto-select for required components that have only one product

= 7.2.4 =
* Fixed: Can't search products

= 7.2.3 =
* Updated: Compatible with WP 6.4 & Woo 8.6

= 7.2.2 =
* Fixed: Minor JS/CSS issues

= 7.2.1 =
* Added: Filter hook 'wooco_gallery_selector' & 'wooco_main_gallery_selector'

= 7.2.0 =
* Fixed: Select an available variation when a variable product is chosen as the default

= 7.1.8 =
* Updated: Optimized the code

= 7.1.7 =
* Fixed: Minor JS/CSS issues in the backend

= 7.1.6 =
* Fixed: Minor JS issue

= 7.1.5 =
* Added: The disabled state for dropdown options

= 7.1.4 =
* Added: Filter hook 'wooco_component_product_selected'
* Updated: Optimized the code

= 7.1.3 =
* Fixed: Minor JS/CSS issues in the backend

= 7.1.2 =
* Fixed: Minor JS/CSS issues

= 7.1.1 =
* Updated: Compatible with WP 6.3 & Woo 8.0

= 7.1.0 =
* Added: List layout
* Fixed: Minor JS/CSS issues

= 7.0.6 =
* Added: Option to hide component products on the order details (order confirmation or emails)

= 7.0.5 =
* Fixed: Minor JS/CSS issues in the backend

= 7.0.4 =
* Updated: Optimized the code
* Fixed: Minor JS/CSS issue in the backend

= 7.0.3 =
* Updated: Optimized the code
* Fixed: Minor JS issue

= 7.0.2 =
* Updated: Optimized the code
* Added: Filter hooks 'wooco_product_get_pricing', 'wooco_product_get_discount', 'wooco_product_get_components'

= 7.0.1 =
* Updated: Optimized the code

= 7.0.0 =
* Fixed: Validation to prevent adding unexpected composite to the cart

...

= 1.0.0 =
* Initial release