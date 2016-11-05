# The Shopper User Guide #

## Overview ##
Shopper is a Android App, designed for use on 10" tablets, whose prime function is to create an **Ordered Shopping List** for use when Shopping.

The **order** of the **Shopping List** is according to three levels, **Store**, **Aisle** and **Product**.
As you shop you mark the **Products** that you have picked and are going to purchase and they, rather than being ticked off, appear markedly different. 

The screen shot below shows that **Heinz Baked Beans** are still to be purchased, and that **Wall's Ice Cream** is marked (Text is white, so is barely visible) as having been purchased by clicking on the **BOUGHT** button (*at least put into the shopping basket*)). An entry is "Marked", *equivalent to "crossing off" on a paper list*, when the quantity reduces to 0 (i.e. the last one is **BOUGHT**)

![Shopping List Marked and Unmarked Items](http://i.imgur.com/nLYq20m.png)

Here's some brief answers to questions that may arise from this very first screen shot from Shopper.

| Question 	| Answer |
|:---|:---|
| What does the **DONE** button do? | The **DONE** button returns you to the preivous display (in this case back to the main display). *Note, the **DONE** button is used on many displays.* |
| What does the **TIDY** button do? | The **TIDY** button clears **BOUGHT** itmes, so it tidies the **Shopping List**. *Note, it does also undertakes underlying database management functions.* |
| What does the **BOUGHT** button do?| The **BOUGHT** button indicates that you have picked the **Product** and thus intend to purchase it. It's the equivalent of crossing the **Product** off on a physical shopping list. Note, it also updates the *Approximate Amount Spent* and the *Approximate Cost of Remaining Items*. |
| What does the **ADJUST** button do?| The **ADJUST** button opens a dialog that allows you to make adjustments. You can change the **Quantity**, the **Cost** or the **Product Name**.|
| What does the **DELETE** button do?| The **DELETE** button deletes the respective entry from the **Shopping List**. This is irreversable and a record of the purchase is not kept, as opposed to **TIDY**, which keeps a record.|
| Why is the **DELETE** button red?| Red is the colour used throught **Shopper** to warn you. So you are WARNED about using the **DELETE** button.|
| Why is the word **Approximate Used**?| The intention of **Shopper** is to make the task of shopping easier rather than be an accounting type tool. Due, primarily due to the **ADJUST** and **DELETE** button, determining accurate amounts would require signifacnt additonal processing, code and database changes. |
| Why does the marked entry for **Test** not have a **Delete** button?| As **Test** has theorectically been **BOUGHT** and to maintain statistics **DELETE** has been disabled. **TIDY** when done, will effectively remove **Test** from the **Shopping List**. If you really want to **DELETE** then you can use **ADJUST**, increase the **Quantity**, and then **DELETE**. |
| What are the numbers alongside a **Product**?| The first number is the **Number** to purchase. The second number, a monetary value, is the cost per **product**. The third number, also monetary, is the total cost of the number of **products**.|
| The displays shows that you have purchased **Test** but the **Approximate Amount Spent** is **$0.00**| **Test** has a cost of **$0.00**.* Note, **Test** is not shown. However, it is possible to have a **$0.00** cost. Doing so, would have no effect on either the **Approcimate Amount Apent** or **Approximate Cost of Remaining Items**  .  In the **Advanced Guide**, use is made of **$0** cost.*|
|Why all the shades of Blue?| To distinguish different areas. e.g. if there were more Stores and Aisles then a header of mid blue would exist for each Store, likewise for multiple Aisles.  Indentation is also used. *Note, this is a rather simplistic **Shopping List***. |
|I started **Shopper** but I can't find the **Shopping List**, where is it?| **Shopper** only shows button on the **Main Display** that are relevant to the data that exists. When you fist use **Shopper** there is not enough data for there to be a **Shopping List**. You need to follow the **Getting Started** section or **Add** 1 or more **Stores**, **Aisles** (*An aisle named Aisle Default is added when adding a Store*),  and **Products**; and then **Stock** the appropriate **Aisles** with **Products** and then use the **TO GET** and/or the **Rules** options to add to the **Shopping List** before you get the **Shopping** button, which displays the **Shopping List**.|  

## Overview - Continued ##

### Terminology Used by **Shopper** ###

In the above you may have noticed that the words **Store**, **Aisle** and **Product** appear frequently and are also bolded. That is because they are the core components of shopping. That is you couldn't shop if there were no stores to shop at. It would be useless going to a store that had no aisles (or areas) in which products were placed. As such **Stores**, **Aisles** and **Products** are core items for **Shopper**. Note that the terminology is pretty loose, that is **Stores** should be considered encompassing not only Stores, but Shops or any name/type of establishments from which you can purchase products. Likewise **Aisles** can represent any place within a store. A single word is used for simplicity.

On the main menu and if there is at least 1 **Product in an Aisle** and thus at least 1 Store and at least 1 Product, the term **TO GET** is used for the button that simulates adding something to a shopping list. The term **Shopping List** should be self-explanatory. The used for putting a **Product** in an **Aisle** (noting that our Heinz Baked Beans could be sold at different Stores or even in different locations (Aisles) in the same Store) is **Stock**. However, there isn't actually a **STOCK** button. Stocking can be done from a **Store**, **Aisle** or **Product** (how will be shown later).

The last button on the main display, which hasn't been mentioned as yet, is **RULES**. A **Rule** is a means to automatically, or semi-automatically add entries to the **Shopping List**. For example, if you buy the ubiquitous can of _Heinz Baked Beans_, every week, then you can make a rule that will add that to the **Shopping List**; again how will be explained later. Semi-automatic is a rule that Prompts (asks if you want to add the entry or skip it). 

# Getting Started #

When you first run **Shopper** you will be presented with the **Main Display**. This, at this stage, will appear as :-

![Shopper User Guide - First Use](http://i.imgur.com/I4cUTsA.png)

There are two buttons near the top of the display called **STORES** and **PRODUCTS**. Each allows you to go to a display that allows you to manage the respective items. 

As you add data to **Shopper** the number of available buttons will increase, thus making visible other compnenets such as **AISLES**, **TO GET** (add to the shopping list), **SHOPPING** (the shopping list) and **RULES** (caters for automated or prompted addition to the shopping list e.g. you could set a rule to add bread to the shopping list).

However, at this stage you can only either add a **Store** or a **Product**, you do so by clicking the respective button. *Without both at least one **Store** and at least one **Product**, **Shopper** has no real use.* 

At the top right of the display there are 3 dots in a column. This can be clicked to access other functions (e.g. change some Settings). These functions will be covered later.


## Getting Started - Adding your first Store or subsequnt Stores ##

From the **Main Display** click on **Stores**, the display is as follows :-

![Stores - First Use](http://i.imgur.com/5DkV4Tu.png)

You will notice two buttons **DONE** and **ADD**, some text in a green background (*will not appear if the **Disable Help Displays** has been set in **Settings***) and then a heading (blue bar with text in white, such as Current Stores), if Stores exists then these will appear below the heading.

Clicking **Done** will return you to the **Main Display**.

Clicking **ADD** allows you to add **Stores**.

Click on **ADD**.

The display will be as follows :-

![Add Store Display](http://i.imgur.com/lshmr8R.png)


| Item | Notes |
|:---|:---|
| **Store Name** | **Must** be provided in order to add a **Store**. Limited to 48 characters. It is suggested that you keep them short. | 
| **Order** | Determines the order in which **Stores** are listed in the **Shopping List**. Lower numbers appear first. If not enetered then a default will be given. It is suggested that you leave gaps so you could add new **Stores** without having to re-order all. |
| **Street** | The street in which the **Store** is located. It doesn't have to be a street. Used in displays to distinguish this **Store** from other **Stores** with the same name (e.g. Chains). It isn't required. |
| **City** | The City/Town/Suburb, or equivalent, in which the **Store** is located. As for **Street** it is used to distinguish **Stores** with the same name. Likeiwsie it isn't required. Note, **City** is generally displayed before **Street** (generally because retail chains would only have 1 store per city/Town/Suburb.) |
| ** State ** | The State/County etc, in which the **Store** is located.  This is displayed far less often than **Street** or **City**. Not required. |
| **Phone** | Purely for convenience and rarely displayed. Not required. | 
| **Notes** | Purely for convenience and rarely displayed. Not required. |

When all the information has been input, clicking on **Save** will add the new **Store** and the input fields will be emptied, you can add more **Stores** if required. 

As new **Stores** are added they will be displayed below the input fields under the blue header entitled **Current Stores**. Underneath the title There are three rows with headings according to how the data for each **Store** will appear (So the first line of data per **Store** contains the **Store Name** with the **Order** at the right and so on). You can click on the headings to sort the list according to that heading. The order will be in ascending order. 

At this stage you should go-ahead and add a **Store**, more if you wish. 

Here's a screen shot of the **Add Store(s)** display with 3 **Stores** added;

![](http://i.imgur.com/0YAG7Y3.png)

Once you are done **Adding Stores** click on the **Done** button you should be taken to the **Main Display** (note only at first as to add shops you first go through the **Shops Display**, so clicking **Done** then takes you back to the **Shops Display**). That's the first part of **Getting Started** done.

## Getting Started - The Main Display - revisited##

If you followed **Getting Started - Adding your first Store or subsequnt Store** then you would now be at the **Main Display** (as per the screen shot below). This is the display that is shown when at least 1 **Store** exists and you start **Shopper**. However, please note that the options buttons shown depend upon what exists, according to the following table;

| What exists in Shopper | The Option Buttons available | Reason |
|:---|:---|:---|
| No Data (no **Stores** or **Products**)| **STORES** **PRODUCTS** | You can do nothing other than add **Stores** and **Products** as **Aisles** require a **Store** and **TO GET** and **Rules** require **Products** to exist (be **Stocked**) into **Aisles**. Without **To Get**'s or **Rules** there can not be **Shopping List** entries.
| Only **Stores** exist| **STORES** **AISLES** **PRODUCTS** | TO GET and Rules require Products to exist (be Stocked) into Aisles. Without To Get's or Rules there can not be Shopping List entries. (Note as adding a **Store** creates an **Aisle** once a **Store** exists so does an **Aisle**) |
| Only **Stores** and **Aisles** exist| **STORES** **AISLES** **PRODUCTS**  | This is in fact the same as the previous line as a default **Aisle** is created when a **Store** is added. |
| **Stores**, **Aisles** and **Products** exist | **STORES** **AISLES** **PRODUCTS** | Even though **Products** now exist, there are no **Procuts** stocked in the **Aisles** so "To Get's" cannot be done and Rules cannot be made. To progress at least 1 **Product** has to be placed (stocked) into an **Aisle** (*which by implication includes a **Store***) |
| **Stocked Products** and thus **Stores**, **Aisles** and **Products**| **STORES** **AISLES** **PRODUCTS** **TO GET** **RULES** | All that's left is the **Shopping List** option, this requires there to be at least 1 entry made by **TO GET** or via a rule that has come into effect. Note that once a entry has been made, even if is marked off, the **Shopping List** option is available, and thus an empty **Shopping List** is permissable/viable. |
| A shopping list entry via **TO GET** or **RULES** but only if the rule has been applied/actioned. |**STORES** **AISLES** **PRODUCTS** **TO GET** **SHOPPING** **RULES** | All options are shown.|

The following is a partial screen shot that shows all of the **Main Display** option buttons;

![All Option Buttons](http://i.imgur.com/haaePxM.png)

Note, two additional buttons are available in "Developer Mode". These are **DATA** and **SCHEMA**. Data allows the actual data in the databases to be browsed, Schema displays the Database Schema. Developer mode is really an aid to developing **Shopper**, but the tools have been left in as they do no harm and could be useful in some circumstances. **Developer mode** can be selected by clicking on the standard Android options/settings, the column of three little dots on the top right, horizontally in line with **Shopper**. You then click on Settings. Two settings are available **Developer Mode** and **Disable Help Displays** (The latter hides all the green help displays). Note, if **Developer Mode** is turned on the **Main Display** includes a little more information below **Making Shopping A Little Easier**. Additionally log data will also be generated. As such you probably shouldn't keep **Developer Mode** on as it may use up valuable storgae space needlessly.

## Back to the task of progressing ##

At this stage, that is after adding a **Store** or **Stores**, the **Main Display** will appear as;

![MainDisplay - Limited](http://i.imgur.com/W7imvPp.png)

### A quick look at the Stores Option ###

Click on the **Stores** button.

At first you may think that you've seen this when you added a shop. It is similar, except there is an **Add** button instead of the **Save** button and there are no input fields. What you may not have noticed is that the title inclues a few tips as does the green help text. 

From this display, the **Store List** you can;

| What you can do| How|
|:---|:---|
| **Add** Stores| Click on the **Add** button.|
| **Edit** a listed **Store**| Click on the **Store** and then select **Edit** (invokes the  familiar **Add Store** option but inputs the data about the selected **Store** for you allowing the **Store** to be **updated**). Note, after editing a **Store** bu clicking **Save** you will automatically return to the **Store List** |
| **Stock** **Products**| Click on the **Store** and then select **Stock ...** (Note not always available, must be a product and an aisle in the store).|
| **Delete** a **Store**| Long Click on the respective **Store** and then Confirm or Cancel|
|Return to the **Main Display**| Click on **Done**|

_Note, Clicking List Items in the **Add/Edit Display** has not been made available. This is due to the potential to cause system problems and also that it could easily be very confusing as each item selection would create another depth of displays._

At this stage it is suggested that you experiment a little with adding and editing **Stores**. When you are comfortable you should return to the **Main Display**, ready for the next section on **Aisles**.

## Aisles ##

As yet, **Aisles** have not been discussed in a depth. **Aisles** are used to represent areas in **Stores** where **Products** are located. **Aisles** are also the second level of ordering the **Shopping List**. An **Aisle** is automatically added when a **Store** is added and is named **Default Aisle**. Although this could be usable it may well be preferable to change the name and perhaps the default order of an **Aisle**. To do so, click on the **Aisles** button from the **Main Display**. Here's something similar to what you would be presented with (the **Store Name** would likely be different);

![Aisles](http://i.imgur.com/opkCn3j.png) 

It follows the format of the **Store List**. However, the grey box, hasn't been seen as yet. This is officially called a _Spinner_. However, you may like to consider it as a _Dropdown Selector_. This allows you to select one of a number of possible items (**Stores** in this case) by clicking on the Spinner/Dropdown and then selecting (clicking) the appropriate item from the list. If the list of items is long then you can scroll the list by swiping the list. Here's an example of a list of **Stores**;

![AisleListShopDropdown](http://i.imgur.com/mv8YjCD.png)

If you select another **Store**, then the list of **Aisles** will be those from that **Store** and hence you can perform actions on the **Aisles** that belong to the selected **Store**.

From this display, the **Aisle List**, you can;

| What you can do| How |
|:---|:---|
| **Add Aisles** | Click on the **Add** button.|
| **Edit** a listed **Aisle**| Click on the **Aisle** and then select **Edit** (invokes the  **Add Aisle** option but inputs the data about the selected **Aisle** for you allowing the **Aisle** to be **updated**). Note, after editing an **Aisle** by clicking **Save** you will automatically return to the **Aisle List** |
| **Stock** **Products**| Click on the **Aisle** and then select **Stock ...** (Note not always available, must be a product).|
| **Delete** a **Aisle**| Long Click on the respective **Aisle** and then Confirm or Cancel. Note, the last remaining **Aisle** cannot be deleted. This is to ensure that the **Store** has at least 1 **Aisle**.|
|Return to the **Main Display**| Click on **Done**|

Adding or Editing an **Aisle** is very similar to Adding or Editing store; except that an **Aisle** only has a name and order.

When you are comfortable with **Aisles** return to the **Main Display** and click on **Products**.

## Products ##

**Products** are very simple entities, they just have a name. The more complex aspects such as the cost and order of the **Product** is only apparent when a **Product** is assigned to an **Aisle** and therefore **Store** via the **Stock** option. However, the name need not be limited to just the name. You could for example call "*Heinz Baked Beans*", "*Heinz Baked Beans 420g Tin*". This would then allow this product to be displayed when typing "*tin*" in a search box (next paragraph introduces this), along with all other products that have "*tin*". The use of the weight could help differentiate like named **Products**; perhaps there is also "Heinz Baked Beans 630g Tin". In brief, creative naming could reap benefits. 

Finally you get to being able to add the ubiquitous "Heinz Baked Beans". Unlike the other two lists, **Product List** includes an input field for a **Product**. This isn't for adding a **Product**, it's there to reduce the number of **Products** displayed, as it's quite likely that in little time "*Heinz*" products and other products will abound. As you enter data the list will reduce to only those **Products** that have the typed characters in the **Products** name. For example entering bak would leave "Heinz **Bak**ed Beans", H would also leave "**H**einz Baked Beans", typing G wouldn't as there is no G in "Heinz Baked Beans" (not that you'd use this when there is just one product). What you type does a case insensitive search. that is it doesn't matter whether a letter is upper or lower case.

Here's the **Product List** display (*Note the Title is **Shopper - Add Product***);

![ProductList Display](http://i.imgur.com/72JG9mV.png)

From this display, the **Product List**, you can;

| What you can do| How |
|:---|:---|
| **Add Products** | Click on the **Add** button.|
| **Edit** a listed **Product**| Click on the **Product** and then select **Edit** (invokes the  **Add Product** option but inputs the data about the selected **Product** for you allowing the **Product** to be **updated**). Note, after editing an **Product** by clicking **Save** you will automatically return to the **Product List** |
| **Stock** **Products**| Click on the **Aisle** and then select **Stock ...** (Note not always available, must be a product).|
| **Delete** a **Aisle**| Long Click on the respective **Aisle** and then Confirm or Cancel. Note, the last remaining **Aisle** cannot be deleted. This is to ensure that the **Store** has at least 1 **Aisle**.|

Here's the **Product Add** display;

![ProductAddDisplay](http://i.imgur.com/pv38IUb.png)

Here's the **Product Edit** display (*Note the Title is **Shopper - Edit Product***, and the Product Name is provided);

![ProductEdit Display](http://i.imgur.com/DEGxP2o.png)

Again, it is suggested that you add, edit and delete **Products** until you are comfortable and then continue ensuring that you at least 1 **Product**.

|Return to the **Main Display**| Click on **Done**|

## Placing Products into Store Aisles (aka using the **STOCK** option)##

At this stage, if you have been following the guide, you should have at least 1 **Store**, at least 1 **Aisle** and at least 1 **Product**. If you don't then please add those that are missing.

You should, at this stage, start at the **Main Display**, which should have just the three buttons **Stores**, **Aisles** and **Products**.

### An Overview of Stocking ###

Fist, there is no expectation that you are responsible for what products a store has. Stocking is rather building a representation of what is available from a **Store** and where in the **Store** you will find that **Product**. A such, stores are **Stocked** to enable you to put **Store** specific information about **Products** into the **Shopping List** repeatedly and with ease.

Again that ubiquitous tin of "*Heinz Baked Beans*" will come into play. 

As using the **Stock** option is the pivotal moment, structure wise, that allows you to add items to the **Shopping** list via the **TO GET** option, this can be achieved, as you may recall, from **Stores**, **Aisles** and **Products**. 

**Stocking** a **Product** is the action of placing a **Product** in an **Aisle** of a **Store**. As such, you need to select a combination of **Store**, **Aisle** and **Product** (listed in this order because that's order presented via the **Stock** option).

Whichever option you chose to invoke the **Stock** option takes you to the same **Add Product to Store** display. However, the automatically selected items are based upon the option choses. That is, if you use;

 * **Store** and clicking on a listed **Store** and selecting **Stock** from the dialog, sets the selected **Store**, the **Aisles** belonging to that **Store** will then be selectable (if changed then the **Ailses** belonging to the newly selected **Store** will be selectable). All **Products** are selectable.

* **Aisles** and clicking on a listed **Aisle** and selecting **Stock** from the dialog, sets that **Aisle**, as well as the **Aisles** owning **Store**. The selectable **Aisles** will be the **Aisles** belonging to the **Store** (changing the **Store** will change the selectable **Aisles**). All products are selectable.

* **Products** and clicking on a listed **Product** and selecting **Stock** from the dialog, sets the selected **Product** (another can be selected), the **Store** will be the first **Store** (according to when it was defined), the selectable **Aisles** will be those belonging to **Store**.

Breifly, it doesn't really matter which route you use. Here's some screen shots, as per using the **Store** route;

* The intermediate dialog (where you click on the **Stock** option);

![StoreListDialog](http://i.imgur.com/fW3KRYe.png) 
* (in this case click on **Stock Store - _storename_**) which results in the **Add Product to Store ** display;

![AddProductToStoreDisplay](http://i.imgur.com/JVgukBJ.png)

#### The Done button ####
The **DONE** button will return you to the respective display from which the **Add product to Store** display was invoked (**Store List**, **Aisle List** or **Product List**).

#### The Help Area ####
The green **Help Area** provides a brief guide. This can be turned off, along with all other **Help Areas** by going to the **Main Display**, clicking on the column of three dots at the top right, clicking settings and ticking **Disable Help Displays**.

#### The Product Input Field - Restricting selectable Products ####
The **Product** input area allows the list of selectable **Products** to be restricted according to what is entered in the field (e.g. **bake** would only show **Products** that contained **bake** within their **Product name**). Note this may not be apparent until you select the **Product** dropdown. This feature exists for **Products** due to the likliehood that the number of **Products** would be substantially greater then the number of **Stores** or the number of **Aisles**.

#### Store, Aisle and Product Selectors (dropdowns/spinners) ####
There are 3 dropdowns for selecting the **Store**, **Aisle** (the selectable **Aisles** dependant upon the selected **Store**) and **Product** (the selectable **Products** depednant upon the **Product** input, nothing in the unput will allow any **Product** to be selected).

#### The Price Input Field ####
**Price** (how much the product costs) must be numeric and can have 1 decimal point (**.**). The input allowed from the keyboard should be restricted accordingly. If your input is invalid then a message will appear and the **Product** will not be added. **Price** is mandatory; if left blank and **Add** is clicked a message will appear and the **Product** will not be added.

#### The Order Input Field ####
This is similar to the Store and Aisle order. It must be numeric; input is restricted accordingly. Lower numbers appear first within the **Store** and then **Aisle** in the **Shopping List**.

#### The ADD button ####
This will attempt to **Add** the displayed **Product** to the displayed **Aisle** in the displayed **Store**. If the **Product** already exists that **Store/Aisle** combination then it will not be duplicated; a message indicating that the **Product** has not been added as it already exists in the **Aisle**. However, **Products** can be added to multiple **Aisles** within a **Store** and with different **Prices** and **Order**. A message will be displayed stating if the **Product** has been added successfully. 

#### The List of Products Already in this Store/Aisle ####
This list the **Products** that are already in the display ##Aisle## that belongs to the displayed **Store**. You can click on a **Product** in the list to **Edit** that **Product**. This allows you to change the **Price** and **Order**. You  can Long Click on a **Product** in the list to **Delete** that **Product**. Both have an intermediate dialog that allows you perform the function (**Edit** or **Delete** or to **Cancel** (return without editing or deleting accordingly)).
*
Note, for **Edit**, if **Developer mode** has been turned on, then the **Edit** display has a **More** button, which will allow addditional underlying fields to be edited (WARNING editing these fields could have undesirable consequences). If **More** is click the button is replaced by a **Less** button, which if clicked hides the additional fields and sets the button back to **More** (allowing toggling of the additional fields). *

#### Editing a Stocked Product ####
Currently, this has to be done as described above i.e. Selecting the **Add Product to Store** option. Selecting the respective **Store** and **Aisle** that contains the **Product** and then clicking on the **Product**.

#### Deleting a Stocked Product ####
 Currently, to delete a specific **Stocked Product** this has to be done as described above i.e. Selecting the **Add Product to Store** option. Selecting the respective **Store** and **Aisle** that contains the **Product** and then long clicking on the **Product**. However, deleting a **Store** or **Aisle** will all the underlying **Stocked Products**, but **NOT** the actual **Product**. Deleteing a **Product** via the **Product List** display will remove any **Stocked** occurences of that **Product**.

It is suggested that you spend some time aquanting yourself with **Stocking Products** and editing them. When you are comfortable the please return to the **Main Display** and read on; ensuring that you have at least 1 **Stocked Product** (if the **TO GET** and **RULES** option aren't visible then you don't have any **Stocked Products**).

## Adding Shopping List Entries - TO GET ##

The **TO GET** option allows you to manually add entries to the Shopping List. The **TO GET** option is only visible if there are any **Products** that have been assigned to **Aisles** and therefore **Stores**. That is that the **Stock** option has successfully added a **Product** and has not been removed.

Upon selecting the **TO GET** option from the **Main Display** you will be presented with the following (the list displayed will be dependant upon **Stocked products**);

![TOGETDisplay](http://i.imgur.com/jiT13za.png) 

### DONE Button ###
Clicking the **DONE** button will return you to the **Main Display**

### Help Area ###
The **Help Area** displays a brief overview. All **Help Areas** can be turned off by clicking the column of 3 dots at the top right of the **Main Display**, clicking on **Settings** and then ticking **Disable Help Displays** (they can be turned back on by unticking **Disable Helpe Displays**).

### Product Input Field ###
Entering text into this field will restrict what **Stocked Products** are selectable. That is, the displayed/selectable **Stocked Products** are restricted to those that contain the typed text in the **Product's Name**. 

### Store Input Field ###
Entering text into this field will restrict what **Stocked Products** are selectable. That is, the displayed/selectable **Stocked Products** are restricted to those that are stocked in an **Aisle** that belongs to a **Store Name** that contains the typed text.

Note, the **Product Input Field** and the **Store Input Field** work in conjunction with each other.
Note, the **_** is a wild character (it can represent anycharacter) e.g. *b**_**d, would locate bad, bed, bid, bud or even bzd* etc. Additonally, **%** is a wildcard, that is it represents any number of characters. e.g. b**%**d would locate bad, bed etc but also bard, bend, bind or even bamboozled.
Note, inputs for selection have been changed to have a purple surround to distinguish them from data input fields.
### The List Heading ###
This contains labels for the fields that are displayed for each item in the list. Clicking on a label will cause the list to be sorted according the label in ascending order. Seconadry/Tertiary sort fields are predefined. Complex sorting isn't considered necessary as the **Product** and **Store** fields allow the list to be restricted.

### The List of Stocked Products - Actually Adding an Entry to the Shopping List ###
The core objective of the **TO GET** option is to add a desired **Product** or **Products** to the **Shopping List**. This is accomplished simply by clicking on the **Product** from the list. If you wish to add a quantity of more than 1 of a **Product** you click on that **Product** according to the quantity required. A message will be displayed, for each click, saying that the **Product** has been added.

It is suggested that you experiment with **TO GET** until you are comfortable (this would likely include adding more products, perhaps aisles and stores). *Note, using/making **Rules**, another means of adding **Shopping List** entries will follow the **Shopping** section.*

## The SHOPPING Option ##
This is what **Shopper** is about. Presenting you with a **Shopping List**. As this was actually covered at the start. You should return to the start of the **User Guide**, to recap and then return here.

To review, the **Shopping Option** disdplays the **Shopping List**. The **DONE** buttons returns to the **Main Display**. The **TIDY** button removes **Marked** entries (equivalent to crossed off on a paper shopping list). Each entry can have 2 or 3 buttons. The **BOUGHT** button reduces the **Quantity** by **1** (if 0 then), it also changes the **Approximate Amount Spent** and the **Approximate Cost of Remaining Items** accordingly. The **ADJUST** buttons causes a dialog display to appear, from which **Adjustments** to the entry can be made (as below). The **DELETE** button deletes the entry. It is **Red** as a warning, as this is irreversible.

### The ADJUST Button ###
The **ADJUST** button causes a dialog to be displayed. This allows various aspects of the respective **Entry** to be adjusted. The dialog appears as;

![The Adjust Dialog](http://i.imgur.com/3x0qE4v.png) 

Underneath the **Original Shopping-List Values** heading, the entry's original **Product Name**, **Quantity**, **Cost** and **Total Cost** are displayed; these are for reference. Underneath the **Actions** heading you there are **3** rows. 

The first row is relevant to the **Quantity**, the **+1** button, when clicked will **increase** the **Quantity** by **1** (*to a maximum of 9999*), the **-1**, will **decrease** the **Quantity** by 1 (*to a minimum of 1*). The new value is displayed to the left of the label **New Quantity**. You can **Edit** the value directly (*Note, input is restricted to 0-9 keys*).

The second row is relevant to the **Cost** of the **Product**. The **Cost** can be adjusted by entering a new amount (*Note, input is restricted to 0-9 and . keys*).

The third row is relevant to the **Product Name**, this can be changed by **Editing** the name.

**Note** changes are made are only applied by clicking the **SAVE** button. 
The **RESTORE** button will restore the original values. 
The **DONE** button will return to **Shopping**.* Note, if you have made changes then you **MUST** use the **SAVE** button before clicking on **DONE** to store those changes. *

## The RULES Option ##
Rules are another way of adding **Shopping List** entries. However, they would not typically be added immediately. Rather they are added, or prompted to be added, on a regular basis as defined by the **Rule**.

A **Rule** consists of the following;

| Item | Use |
|:---|:---|
| **Rule Name** | Used to help distinguish the rule from others (However rules can have the same name, although it is suggested that they don't) |
| **Product**| The **Product/Store/Aisle** that the rule covers *(all are obtained by clicking on the first list)*; *(Note you can have numerous rules for the same Stocked Product)*.  |
| **Start Date** | The **Date** that the **Stocked Product** will be applied to the **Shopping List** *(Note you input the date the first time, it is then automatically adjusted for the next date when the rule is applied and adds the **Shopping List** entry)*. |
| **Frequancy** | A base frequency which can be any 1 of **Days, Weeks, Fortnights, Months, Quaters** or **Years**. This is used in conjuction with **Multiplier** to determine the overall frequency at which the **Rule** is applied.|
| **Multiplier** | A numeric integer that is used to multiply the **Frequency** to determine the overall frequency at which the **Rule** is applied and thus that the respective **Shopping List** entry is added. |
| **Qauntity** | The **Quantity**, a numeric integer, of the **Product** to be added to the **Shopping List** |

### Some Frequency/ Multiplier Examples ###


| Frequency | Multiplier | Overall Frequency |
|:---|:---|:---|
| DAYS | 1 |  Every Day |
| DAYS | 7 |  Every 7 Days (same as WEEKS 1 ) |
| WEEKS | 1 |  Every week |
| WEEKS | 3 | Every 3 weeks | 
| FORTNIGHTS | 1 | Every Fortnight (same as WEEKS 2 ) |
| MONTHS | 1 | Every Month |
 and so on.

*Note, **MONTHS** may appear confusing if the **Start Date** day is greater then 28 (due to months not all having the same number of days). The action is goverened by JAVA's Calendar routines which would use the last day of the month, if the last day was exceeded i.e 31st would be come 30th for 30 day months and 28th for February in a non leap year and 29th in a leap year. It may be wise to avoid using MONTH with start dates greater than 28th.*

Here's the **TO GET** display (with some predefined rules) ;

![RulesListDisplay](http://i.imgur.com/AMit3rk.png)

### DONE Button ###
This will return you to the **Main Display**

### Product and Store Input Fields ###
Type in either to restrict the list of **Stocked Products** *(works in the same way as in the **TO GET** option)*.

Note, the **Product Input Field** and the **Store Input Field** work in conjunction with each other.
Note, the **_** is a wild character (it can represent anycharacter) e.g. *b**_**d, would locate bad, bed, bid, bud or even bzd* etc. Additonally, **%** is a wildcard, that is it represents any number of characters. e.g. b**%**d would locate bad, bed etc but also bard, bend, bind or even bamboozled.
Note, inputs for selection have been changed to have a purple surround to distinguish them from data input fields.

### Stocked Product List ###
The list of **Stocked Products** that a **Rule** could be made for. You click on a **Stocked Product** to make a **Rule**.

### Current Rules List ###
This is a list of **Rules** that exist. However, they **Rules** are displayed as a sentence with pertinent values highlighted/coloured.

For each **Rule** descibed, the first line has the **Product Name** followed by "Next Add" then the Date when the **Rule** will be applied. This is followed by "Prompt" the circle will have another filled circle inside if the **Rule** will **Prompt** before adding. The second line (which can flow into a third line), describes what the **Rule** does (get equates to add the item to the shopping list).

### Adding A Rule ###
To **Add** a **Rule**, click the respective **Product** from the **Stocked Products List** (The top list) (possibly using the Product and or Store Inputs to restrict the list). When adding the **Add/Edit Rule** disdplay will appear.

### Editing a Rule ###
To **Edit** a **Rule**, click the respective **Rule** from the **Current Rules List** (second/lower list). 
*Note (**Product** and **Store** input fields do not restrict the Rules that appear in the ** Current Rules List** *(There are not likely to be anyway near as many rules as products)*.*

### Deleting a Rule ###
To **Delete** a **Rule**, long click the respective **Rules** from the **Current Rules List** (second/lower list).

## The Add/Edit Rule Display ##
This display is invoked either by clicking a **Stocked Product** entry in the **Stocked Products List** (first/uppper list) from the **RULES** option (to **Add** a **Rule**) or by clicking a current **Rule** entry in the **Current Rules List** from the **RULES** option (to **Edit** a **Rule**).

Note that the **Prompt** has been set for **Product** **Kale**.

![AddEditRuleDisplay](http://i.imgur.com/ghfoifB.png)

### DONE Button ###
Click to return to the **Rules** option.

### SAVE Button ###
Save the **Rule** being addded or edited.
 *Note; **Rule Name** is mandatory; **Prompt** will be the state of the toggle switch; **Start Date** is mandatory and must be a **valid date** and be in the format **dd/mm/yyyy**; **Frequncy** can only be selected from the dropdown/spinnner; **Multiplier** id mandatory, 1 is set as a default, it must be a numeric integer; **Qauntity** is mandatory, 1 is set as a default, it must be a numeric integer.*

### Product, Store and Aisle ###
These are displayed but cannot be changed. They exist to act as a reminder.

### Rule Name ###
This is the name you wish to give to the **Rule**. It is mandatory. It does not have to be unqiue. Use of a **Rule** naming convention that suits may provide benefits.

### Prompt when adding rule to Shopping List? ###
This toggle switch, set to No/Off by default can be changed to Yes/On, in which case the **Rule** will appear in a, to now unmentioned display. This display only appears when using the **Shopping List** option and if there any **Prompted Rules** and they are to be applied to the **Shopping List**.

### Start Date ###
The **Start Date** is the **Date** when the rule will **first** be applied and thus the **Date** when the specified entry will be added to the **Shopping List**. If the date is in the past, when the **Shopping List** is viewed, subsequent entries may also be added as the underlying process is designed to catch-up. Note, this may cause a little confusion with **Prompted Rules** as **Adding or Skipping** a **Rule** removes that entry from the **Prompt List** but then adds the same rule, but with a different **Date**, to the **Prompt List**.

The **Start Date** is initially set to the current date, when **Adding** a **Rule**. If **Editing** a **Rule**, (clicking on a rule in the **Current Rules List**) the **Start Date** is taken from the **Rule** being **Edited**. The **Date** can be input in two ways. 
* The **Date** can be typed (the Data is initially set to the current date) or
* The **Date Picker** can be invoked by clikcing on the **Start Date** after the **Start Date** has been selected (example screen shot below)
![RulesDatePickerDisplay](http://i.imgur.com/k3y0gKK.png)

 * Using the **Date Picker**
   * The top section (blue background) displays the **Date** (Day of the Week at the top, followed by the Day of the Month (noticably larger), followed by the Month, followed by the Year)that would be used if **Ok** (in the lower section (white background with calendar like display)) is clicked. 
   * You can scroll the lower section to select the **Date** from another **Month**.
   * To select a different **Year**, click on the **Year** in the upper section. The **Year** will be highlighted (Day of Week, Day of Month and Month will be duller (not highlighted)). A list of years will replace the days of the months in the lower section. You can scroll through the list and select the approiate **Year**. Return to day/moth selection by clicking on the **Day of the Month**.

### Frequency ###
**Frequency** is selected by clicking on the dropdown/spinner. **Frequency**, is set to **Days** by default. Only the listed values can be selected (**DAYS**, **WEEKS**, **FORTNIGHTS**, **QUARTERS** & **YEARS**).

### Multiplier ###
**Multiplier** is used in conjunction with **Frequency** to derive the actual interval between the rule being applied to the **Shopping List**. That is, the **Frequency** is multiplied by the **Multiplier** and that period (*e.g. Frequeny WEEKS with Multiple 7 means that the rule will be applied every 7 weeks.*). **Multiplier** can be any value from 1-9999 (it is likely to be a pretty low number). if you enter and invalid number a message will be displayed (*0 is likely the only number that could be entered that is invalid*).

### Quantity ###
**Quantity** specifies the number of the **Product** to be purchased. **Quantity** can be any value from 1-9999 (it is likely to be a pretty low number). if you enter and invalid number a message will be displayed (*0 is likely the only number that could be entered that is invalid*).



## Prompoted Rules and the Shopping Option ##

If **Prompted Rules** are due when you select the **Shopping** option, the due **Prompted Rules** are displayed before the actual **Shopping List** is displayed. Each due entry will have **2** associateed buttons; **ADD** and **SKIP**. The **ADD** buttons adds the entry into the **Shopping List** and removes it from the list of **Prompted Rules**. The **SKIP** button skips adding the entry to the **Shopping List** but removes it from the list of **Prompted Rules**. 

When removing a **Prompted Rule** via either the **ADD** or **SKIP** buttons, the next occurence is determined. If that new occurence is due then it will appear in the list of **Prompted Rules**. Thus, it may appear that use **ADD** or **SKIP** may not reduce the list of **Prompted Rules**. However, if note is taken of the **Start Date**, then it will be seen that the list of **Prompted Rules** is changing.

Here's an example of a list of **Prompted Rules**

![PromptedRulesListDisplay](http://i.imgur.com/aE88riR.png)

## Rule Suggestion ##

**Shopper** inlcudes a feature, enabled by default, that will regularily provide a list of suggested rules based upon what you have purchased. 

This feature will only consider suggesting rules for a product that has been a '*purchasable product*' for at least 90 days. So, until you have been using **Shopper** for at least 90 days, then this feature will barely be noticeable. However, an underlying check is made  whenever you start **Shopper** (or if you return to the **Main Display** using the action bar arrow). Additionally, you can manually initiate **Rule Suggestion** from the **Main Display** by clicking the **Menu** (column of 3 dots on the top right, or, if the device has it, the **Menu** button).

Note! a '*purchasable product*' is one that has been assigned to an aisle via a **Stock** option.

There are various rules that restrict what '*purchasable products*' can be suggested as follows :-

The '*purchasable product*' must have been purchased after the product was assigned to the aisle (note! if a product is assigned to multiple aisles then each assignement is a unique '*purchasable product*').
A rule must not already exist for the '*purchasable product*'.
The '*purchasable product*' must not have had the Disabled flag set via the **Rule Suggestion List** (this will become apparent subsequently).

Regular **Rule Suggestion**, by default will be triggered on a 30 day cycle. This frequency can be altered via **Settings**. However, if there are no rules to be suggested, then this triggering will barely be noticeable (a Toast  will be issued reporting that the Number of Rule Suggestions is 0). Otherwsie, if there are suggestions, the the **Rule Suggestion List** will be displayed.

Manual **Rule Suggestion** (*selecting **Rule Suggestions** from the menu on the main display*), if triggered, will display a dialog reporting that there are no suggestions, if there are none to suggest. Otherwise, the **Rule Suggestion List** will be displayed. 
Note! The **Rule Suggestion** option will only appear as an option it there are potential Suggestions.

## The Rule Suggestion List ##

If there are rules to suggest (see above for the two ways that rules can be suggested) then the following will be displayed :-

![Rule Suggestion List](http://i.imgur.com/uJlEsUV.png)

The **DONE** button returns to the **Main Display**

The **Rule Suggestion List** lists the product, the Store, the aisle and the proposed suggested rule as a sentence. Note that the suggested frequecy is always based upon days.

The **Add** button will result in the **Rule Add** display being shown with the all the details, except the **Rule Name**, completed. You make any adjustments accordingly and then click on **SAVE** to save the rule or alternately click on **DONE** to return to the **Rule Suggestion List**. If you click on **SAVE**, then unlike when normally adding rules, which allows you to add another rule, you return to the **Rule Suggestion List**. If the suggested rule was saved then that suggestion will no longer appear in the **Rule Suggestion List**, otherwise the suggested rule will remain.

The **SKIP** button allows you to skip adding the rule and results in the suggested rule being removed, temporarily, from the **Rule Suggestion List**.

The **DISABLE** button will permenantly(*see Note below*) flag that '*purchasable product*' as not being a candidate for suggestion. Hence why the button is coloured as important (red background rather than blue). The suggestion will also be removed from the **Rule Suggestion List**.
**Note!**A menu option, accessible from the **Main Display** allows re-enablement of disabled suggestions.

## Rule Suggestion Settings ##

There are three **settings** that affect **Rule Suggestion**. These can be adjusted by selecting the menu and then selecting the **Settings** option.

**Allow Rule Suggestions** if unchecked (not ticked) will disable rule suggestions being made.

**Rule Suggestion Frequency** allows the frequency at which regular rule suggestion can display the **Rule Suggestion List**. The deafault is **30** days. Only an amount in days can be specified.

**Next Rule Suggest from When Done** allows a sublte change to the frequency of rule suggestion.

If checked then the 30 days (*if the rule suggestion frequency is 30*) will be from when the **Rule Suggestion List** was actioned. If unchecked then the 30 days will be from when the **Rule Suggestion List** would have been available.

For example, if it has been 40 days since shopper was used and the **Next Rule Suggest from When Done** is checked. Then it will be 30 days when the next suggestions are made. However, if **Next Rule Suggest from When Done** is unchecked then it will be 20 days when the next suggestions are made. That is the cycle will be strictly adhered to, this could potentially be annoying especially if the frequency were reduced. For example, if the frequency were 10 days, then after 40 days of not using Shopper, there would be 4 invocations of Rule suggestion (if all are either diabled or saved then it would barely be noticable but if rules were skipped, then they would appear again 4 times). Hence why the default to not strictly adhere to the frequency.

##Review Disabled Suggestions##
This is an option, available only if there are disabled suggestions from the **Menu**. If selected then a list of disabled suggestions is displayed. The display is similar to the **Rule Suggestion List** except that there is a sinlge **ENABLE** button and that the suggestion text does not appear.

Clicking **DONE** returns to the **Main Display**.

Clicking **ENABLE** sets the '*purchasble product*' to be a candidate for **Rule Suggestion**. The item will then not be displayed in the list 
## Data Handling ##

The **Menu**, in addition to having **Settings** and **Rule Suggestions** has and option **Data Handling**, this allows data to be backed up, restored and exported. The display is :-

![Shopper - Data Handling](http://i.imgur.com/CN8aRfK.png)

The **DONE** button will return to the **Main Display**.

**File naming**
All files managed by **Data Handling** consist of 4 parts. 

The first part being the path of directories to the actual file. The last directory in the path being **ShopperBackups** as coded into **Shopper** (this will be created if it doesn't exist). The path prior to this directory is that as is defined within Android as the **Downloads** directory in **External Public Storage**. This is device dependant and on some devices may require an SD Card. This part is displayed at the top of the display underneath the **DONE** button, with the label **Backup Directory**.

The second part is what has been termed as the **Base FileName**. This can be changed, but by default is is **Shopper** fowllowed by a type; **DB** for a copy of the database, **SQL** for an SQL based backup. The **Base FileName** is used to find files that already exist and may be candidates for the restoring data. It is suggested that the defaults be left as they are.

The third part, or the middle portion, is the part of the filename that makes it unqiue within it's type (DB or SQL). By default this is the Date/Time. **Date/Time part** can be used to adjust this part. Again it is suggested that defaults be used, *use of the **Reset** button, to reset/refresh the Date/Time included*.

The fourth/last part is the file extension. By convention this should be a period followed by normally 3 characters. Again defaults are provided and it is suggested that these be used.

In general it is recommended to use default file names as these affect both the files that are created and the files are visible to the restores.

**Backup Directory:** displays where the data will be backed up. This is device dependant but is basically external storage, even though this could be held in internal storage. However, it is a location that should be realtively easy to access rather being hidden, requireing that a device be ''rooted' and so on. More on this later.

**Date/Time part:** specifies the middle portion of file names of files that are created. It is be default the current date and time in YYYYMMDDHHMM format (Year as 4 numbers (e.g. 2016), Month as two numbers (e.g. March is 03, the third month), Day of the Month as a number (01-31), Hours in 24-hour format and Minutes (00-59). Although not recommended this can be altered as desired. The **Reset** button will reset the field, in the default format, to the current Date/Time.

**DB Backup** will create an exact copy of the **Shopper** database file as the file that appears to the right of **Full FileName:** (this being created in the path as specified by **Backup Directory**). This is the recomended method of backing up the **Shopper** database for a subsequent restore.

**DB Restore** allows the **Shopper** database to be restored using a backup that was made using the **DB Backup** option. The file can be selected from the drop down list that has **Restore File** to the left of the **DB Restore** button. The latest file should be selected by default. What files are listed is dependant upon the **Base FileName** and/or the **File Extension**, so changing either can affect what files are available. By default for a file to appear in the list it must contain the **Base FileName** **AND** end with the **File Extension**. However, in settings (accessed from the **Main Display**) there is a setting called **Strict Backup Mode**, unchecking this changes what files can appear in the list, files listed can either contain **Base FileName** and/or end with **File Extension** thus potentially allowing more files to be list. 

**WARNING** if the file is not of the correct type then unexpected results can occur as the database file may be completely wrong in which case the App may crash. The resolution is to **restore** from the **correct type of backup**, to then **stop** and **restart** **Shopper** after the restore is complete. An alternative method that does away with the need for a restart after the restore, would be to go into the device settings (not settings in shopper), select **Apps**, then **Shopper** and then **Delete** the Data. However, this latter method will result in settings being reverted to thier defaults.

The reason behind the need to restart is that running with a corrupted file and then restoring does not in itself reset what SQLite considers to be the database that it is working with.

**Note!** if there are no files to restore from then this button and the associated dropdown selector do not appear.


**SQL Backup** will create a file that contains the SQL to create the tables and to then populate them with data. Note! This is not the recommended means to backup/restore **Shopper**, rather it has been provided as an alternative that may provided an acceptable restoration and as a means of exporting the **Shopper** data to other database systems e.g. MySQL. It should also be noted that some shortcuts have been taken and that data may not be exactly as it was. For example apostrophes (**'**) are changed to **#@APOST@#** and double quotes (**"**) are changed to **#@QUOTE@#**. This option is also significantly and noticeably slower that the **DB Backup** option.

**SQL Restore** allows the **Shopper** database to be restored using a backup that was made using the **SQL Backup** option. See the notes above in **SQL Backup**. This option does not revert apostrophes and double quotes from **#@APOST@#** or **#@QUOTE@#**. The restore file is selected from the drop down list that has **Restore File** to the left of the **SQL Restore** button. The latest file should be selected by default. **Note!** if there are no files to restore from then this button and the associated dropdown selector do not appear.

## Other uses of Backup Files ##

As the backup files should be stored in a location that should be accessible, the files can be copied elsewhere. There are situations where they can then be used outside of the actual **Shopper** App that created them. The could for instance be used as a means of populating **Shopper** on another device or as previously mentioned an SQL backup file could be used to populate another database, such as MySQL.
A **DB Backup** as is can in some situations be used by another SQLite. 

For example some browsers come with an SQLite plugin, Chrome and Firefox on a Windows PC have such plugin's. A DB backup has been utilised in developing **Shopper** to create copies of the databses on both browsers. It is literally simply a matter of copying the file onto the PC and then connecting to the file (this really means to open them). Connecting, by default, expetcs a .sqlite extension, the backups have .bkp. You can rename the files to change the extension or you could change the filter to 'ALL Files'. Conversely, it is possible to copy a file from SQLite to **Shopper**. However, the requirements for **Shopper** are more demanding. Shopper expects certain tables to exist and that the tables contain certain columns and that columns contain certain data.

**Note!** It is beyond the scope of this guide to detail the many ways, some device dependant of accessing the backup files.

*While devloping **Shopper** access to the files, for some devices was via the Development utility **Android Studio**, Airdroid was also used for other devices.

On some devices a File Explorer App(there are many out there) could be used to copy/move the backups to an SD card*

It is strongly suggested that you manage the backyp files to free space, currently there is no feature in **Shopper** to faciltate such management.

## The End of the User Guide ##
You are now at the end of the **User Guide**. 
You may wish to check other documentation. The **Advanced Guide** takes you though other uses and features that may be useful and or interesting.