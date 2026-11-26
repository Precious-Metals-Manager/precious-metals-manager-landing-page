---
title: Create a sale
layout: article
order: 4
---

> Recording sales is a Pro feature. Without a subscription, tapping "Add Sale" opens the upgrade screen.

> An item is required before you can record a sale. Follow the [Create an Item](https://preciousmetalsmanager.com/help/create-item/) steps and come back if you haven't created an item yet.

The concept of "Sale" in Precious Metals Manager represents a transaction with a third-party organization or individual. In other words, a sale refers to a decrease in the stock of a particular item, whether for a profit, a loss, or as a gift.

1) Tap on an inventory item on the "Inventory" tab.

{% include theme-image.html
   data_light="/assets/images/light/getting-started/shared/inventory_with_item_light.webp"
   data_dark="/assets/images/dark/getting-started/shared/inventory_with_item_dark.webp"
   alt="Inventory screen" %}

2) On the inventory item page, purchases and sales are shown. Tap on one of the purchases to see the item details.

> Alternatively, you can see the item details by tapping on an order in the "Orders" tab, then tapping on "Items," and selecting a particular item.

{% include theme-image.html
   data_light="/assets/images/light/getting-started/shared/inventory_item_light.webp"
   data_dark="/assets/images/dark/getting-started/shared/inventory_item_dark.webp"
   alt="Inventory item screen" %}

3) Tap on "Add Sale".

> You can also create a sale by long-pressing an item on the order items page.

{% include theme-image.html
   data_light="/assets/images/light/getting-started/shared/item_details_1_light.webp"
   data_dark="/assets/images/dark/getting-started/shared/item_details_1_dark.webp"
   alt="Inventory screen" %}

4) The input screen for registering a new sale consists of the following fields:

* Recipient (Optional)
* Quantity: capped at the number of units still available (total quantity minus already sold).
* Unit price (Optional)
* Shipping (Optional)
* Sale date: defaults to today. Cannot be before the item's order date or after today.

{% include theme-image.html
   data_light="/assets/images/light/getting-started/create-sale/create_sale_light.webp"
   data_dark="/assets/images/dark/getting-started/create-sale/create_sale_dark.webp"
   alt="Create sale screen" %}

5) Tap on "Save" to register the sale.

6) Review your sales.

Once you have saved a sale, you can review it from the item's page on the "Inventory" tab.

{% include theme-two-images.html
   data_light_1="/assets/images/light/getting-started/shared/inventory_item_sales_light.webp"
   data_dark_1="/assets/images/dark/getting-started/shared/inventory_item_sales_dark.webp"
   data_light_2="/assets/images/light/getting-started/shared/sale_details_light.webp"
   data_dark_2="/assets/images/dark/getting-started/shared/sale_details_dark.webp"
   alt="Sale details screens" %}

## How gain or loss is calculated

The gain or loss on a sale depends on which purchase the app treats as its cost basis. You choose the method under **Settings → Cost Basis Method**:

* **Specific Lot** (default): the cost basis is the unit cost of the exact item the sale is linked to.
* **Average Cost**: the cost basis is the weighted-average unit cost of every lot of that product acquired on or before the sale date.

> Changing the method re-calculates the gain or loss shown on existing sales as well — it doesn't alter the sales themselves. Pick whichever matches how you report to your tax authority.
