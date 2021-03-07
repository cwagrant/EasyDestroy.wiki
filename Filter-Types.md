A Filter "Type" refers to the actual information you filter. E.g. An Item Level filter is a type of filter. Of these, there are two categories.
* Basic - These are normally self-explanatory.
    * Item Name
    * Item ID
    * Item Level
    * Item Quality
    * Item Count
    * Item Types (Equipment, Herbs, and Ore)

* Complex - These filters are normally somewhat self-explanatory, but have some strange behaviors that should be noted.
    * Ignore BOE Items by Quality
    * Ignore Items in Equipment Sets

# Basic
Some quick notes on the basic filters for clarification.

> Item Level refers to the actual level of the item (a.k.a. ilvl), not the level to equip the item.

> The Item ID filter will include any items which match the given Item ID. You can find Item ID's with useful addons like idTip, or by looking up your item on a website like [Wowhead](https://wowhead.com). If using a site like Wowhead, you can normally find the id of the item in the URL bar. It should say something like 'item=' followed by some numbers, those numbers are the ID.

> The Item Name filter allows you to search for items that have the text you enter in the name. This is a **partial** search and therefore any item matching the text will be included. The text you enter is not case-sensitive.  
E.g. if you type "Shadowlace" then you will get any equipable items that have the name Shadowlace in them, such as **[Shadowlace Cuffs](https://www.wowhead.com/item=173222/shadowlace-cuffs?bonus=6893)**, or **[Shadowlace Cord](https://www.wowhead.com/item=173221/shadowlace-cord?bonus=6893)**.

# Complex

When these filter are used for a Search, they will do as they say. However, when using these filters for a Blacklist the [Item Window](https://github.com/cwagrant/EasyDestroy/wiki#the-item-window) has slightly different functionality. When editing a blacklist, this filter **_will_** show you the items it is going to **exclude** in the window. 

E.g. if you have a blacklist with Ignore BOE Items By Quality with Epic checked, then the Item Window is going to show you the items that are "going on" the blacklist. This means you will see the items while working on the blacklist, but when you go back to a search it will behave as expected - stopping those items from being included in your searches.





