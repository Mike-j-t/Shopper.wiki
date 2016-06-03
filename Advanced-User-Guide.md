# Shopper Advanced User Guide #

This guide covers two main aspects of **Shopper**, using features enabled in **Developer Mode** and **Other Uses of Shopper**.

**Developer Mode** offer two additional **Main Display** options, **Data** and **Schema**. These were included mainly to assist in the development of **Shopper**.
**Other Uses of Shopper** will use some example of how **Shopper** use can be expanded beyond regular Shopping.

##Developer Mode##

###Turning Developer Mode On###
**Developer Mode** is turned **On** or **Off** via **Settings** from within the **Shopper**, as opposed to your device's **Settings**. 
**Shopper's Settings** are accessed by **clicking** on the column of three dots at the top right of the **Main Display**. In the following screen shot the arrow points to **Settings**.

![ShopperSettings](http://i.imgur.com/C1L1VUB.png)

Clicking this will open a menu with **Settings** you click on this to change the **Settings** and the display will be like the following screen shot.

![AvailableSettings](http://i.imgur.com/CxDrKIQ.png)

*Note, **Disable Help Displays** has been selected/ticked, whilst **Developer Mode** is unslected/unticked (as per the boxes to the right of each option/setting).*

To turn on **Developer Mode** click anywhere in the **Developer Mode**, do the same to turn it off (i.e. the state toggless from on to off or from off to on).
Changing the **Disable Help Displays** option is the same.
When done **click** on the devices **Back** button/image and you will return to the **Main Display**.

When **Developer Mode** is **On** two additional options will be available. **DATA** and **SCHEMA**. Additionally, the **Main Display** will display some overall information below the the "* **Making Shopping a Little Easier** *" quip as per;

![MainDisplaywithDevModeOn](http://i.imgur.com/v7TBkj9.png)

## DATA ##
The **DATA** options allows the data in the database tables to be viewed (tables are where specific sets of data are stored in a database). 
Data in shown **red text** indicates an index and/or reference value (integer), these are crucial to linking data between the tables.

**Clicking** on the **DATA** option will display the **Stores** data in addition to displaying options to view the other tables. 

Here's an example of the **STORES** data;

![StoresTable](http://i.imgur.com/TfncoyS.png)

### The Heading(s) ###

The heading's second and subsequent lines (the number of lines in the heading varies according to the table displayed) list the fields displayed on the respective line of the entry.
 
You may notice the *deliberate mistake*; the heading has **ID - Order - Shopname**, however it should be **ID - Shopname - Order***). You may also notice the inconsistency as the word **Shop** is used instead of **Store**.
 
*Originally the term **Shop** was used (in fact the table's name is still shops). 
The order and use of the term Shop are marked as issues to be fixed (note the table will likely not be changed from shops to stores).*

The first line of the heading displays the table name and how many rows are in the table.

Headings follow the same format throughout the tables.

### Stores Data ###
The **Data** shown for **Stores** probably needs little explanation, as it is basically just the data enetered. One exception is **_ID**, that is, the number shown in red. This is the **Stores** index or unique identifer. This uniquely identifies the **Store** and it's use is why you could have stores with the same name (anything other than the index number can be the same)).

### Aisles Data ###
**Aisles Data** is displayed by clicking on the **AISLES** button. Here's an example screen shot;

![AislesTable](http://i.imgur.com/mtAtjmn.png)

Fields **ID** and **SHOP ID** may need a little explaining. 
**ID** is a unqiue identifier for the **Aisle** (you can see from the screen shot that 4 of the **Aisles** have the same name and same order and thus why some means of uniquely idetifying a specific **Aisle** is warranted). 
**Shop ID** is a reference to the the **Store** that owns/has the **Aisle**. 
For example the **Aisle** with the unique identifer **1** is owned by the **Store** that has a unique idetifier of **1**. 
Another example is that **Aisles** **2** and **5** are both in **Store 2**.
**Order** is only shown in red because it is important to ordering the **Shopping List**

### Products Data ###
**Products Data** is displayed by cliking on the **Produce** button. Here's an example screen shot;

![ProductsTable](http://i.imgur.com/O6HIj8N.png)

Products is a relatively simple table with only the **ID**, **Product Name** and **Notes** used. The other columns are unused at present.

### Product Usage ###
**Product Usage Data** is displayed by clicking on the **PrdUse** button. Here's and exampel screen shot;

![ProductUsageTable](http://i.imgur.com/NVzQBLC.png)

Product Usage is perhaps the core and most complex table. It's where products are linked to the aisle in which they are to be found (i.e. they where they have been **Stocked**).

**Aisle Ref** is a reference to the **Aisle**. **Product Ref** is a reference to the **Product** (e.g. the first row says that the **Aisle** with the unqiue aisle identifier **1** (in the **Aisles** table)) is **Stocked** with the **Product** that has a unique idetifier of **2**. Thus "Default Aisle" contains/is stocked with "Wall's Ice Cream". The combination of **aisle reference** and **product reference** will be unqiue (e.g. if you try to stock the same product in the same aisle you will get a message saying that a duplicate stopped the update).
**Cost** is a cost unique to the **Aisle/Product** combination and it's the cost that is used by the **shopping list**.

*Note, all the following product usage columns/fields are generally invisible to the user.*
**Buy Count**How many of the product that have been purchased over time.
**FirstUseDate** is the date when the product was stocked into the aisle (only done once, an assumption is made that stocking the product equates to buying the product). This column isn't made use of as yet.  * If auto rule making hinting is introduced this, the **Buy Count** column and the **Last Use Date** column may be used.*
**Last Used Date** is the date when the product was last **BOUGHT**.
**Min Cost** is currently unused.
