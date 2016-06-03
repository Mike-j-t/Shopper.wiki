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

**Order** is only shown in red because it is important to ordering the **Shopping List**.


### Products Data ###

**Products Data** is displayed by cliking on the **Produce** button. Here's an example screen shot;

![ProductsTable](http://i.imgur.com/O6HIj8N.png)

Products is a relatively simple table with only the **ID**, **Product Name** and **Notes** used. The other columns are unused at present.

### Product Usage *(this is effectively the list, albiet expanded, shown by the TO GET option)* ###

**Product Usage Data** is displayed by clicking on the **PrdUse** button. Here's and exampel screen shot;

![ProductUsageTable](http://i.imgur.com/NVzQBLC.png)

Product Usage is what is termed as an associative table, or to use a simpler common term a link. That is, it links two tables that have a many to many relationship. 

In this case a **Product** can exist in a number of **Aisles**, likewise an **Aisle** can have many **Products** (this is unlike the relation between **Stores** and **Aisles** where a **Store** can have many **Aisles** BUT an **Aisle** can only exist in **1 Store**, a 1 to many relationship exists in this case). 

As such, a *"Use of a **Product**"* (in this case *"Use"* equates to the **Product** being held/**Stocked** in an **Aisle**) requires a refrence to the **Product** and a reference to the **Aisle** and together they must be unqiue. As such, the columns (fields) for the **Product Usage** table are;

**Aisle Ref** is a reference to the **Aisle**. 

**Product Ref** is a reference to the **Product** (e.g. the first row says that the **Aisle** with the unqiue aisle identifier **1** (in the **Aisles** table)) is **Stocked** with the **Product** that has a unique idetifier of **2**. 

Thus "Default Aisle" contains/is stocked with "Wall's Ice Cream". 

The combination of **aisle reference** and **product reference** will be unqiue (e.g. if you try to stock the same product in the same aisle you will get a message saying that a duplicate stopped the update).

**Cost** is a cost unique to the **Aisle/Product** combination and it's the cost that is used by the **shopping list**.

*Note, all the following product usage columns/fields are generally invisible to the user.*

**Buy Count**How many of the product that have been purchased over time.

**FirstUseDate** is the date when the product was stocked into the aisle (only done once, an assumption is made that stocking the product equates to buying the product). This column isn't made use of as yet.  * If auto rule making hinting is introduced this, the **Buy Count** column and the **Last Use Date** column may be used.*

**Last Used Date** is the date when the product was last **BOUGHT**.

**Min Cost** is currently unused.

It was mentioned, in the title for this section, that this table is the basis for the **TO GET** list, albeit expanded. 

That is for an entry, the **Product Name** is obtained by what is termed as a **Join** to the **Products table** (the product reference is used to point to the respective row/entry in the **Products table**). The **Aisle** is also referenced so that the **Aisle Name** can be retrieved, the **Store Id** in the **Aisles table** is used to retrieve the respective **Store** details.

### ShpLst - Shopping List ####
The shopping list, as you would expect conatins the data related to doing the shopping. However, it also retains, old data with the exception of **Deleted** shopping list rows, as these are deleted from the table. Although not a link/associative table it is still quite complex. Here's a screen shot;

![ShoppingListTable](http://i.imgur.com/A5wT5oK.png)

**ID** is the unqique identifer for an entry.

**ProductRef** is a reference to the underlying **Product** that is to be (or has been) purchased.

**DateAdded** is the date as a timestamp (all dates are stored as such, a timestamp goes down to milliseconds), when the entry was added to the **Shopping List**.

**NumberToGet** is the **Quantity** to be purchased.

**Done** is a boolean flag indicating whether or not the entry has been completed. 

* Note, when completed (i.e. it is 1 rather than 0), then it no longer appears in the **Shopping List**. However, a marked entry (White Text), is one whose quantity has been reduced to 0. Thus a **Shopping List** entry has 3 states, **to be purchased**, marked (purchased by not **Tidied Up**) and **Tidied Up** (i.e. it will not appear in the **Shopping List** ).
* 
**DateGot** is the date, as a timestamp, when the **Product** was **BOUGHT** (if Quantity is greater than 1, the last **BOUGHT** applies).

**Cost** is now unused and the cost of 1 **Product** is retrieved from the **Product Usage entry**.

**ProductUsageRef** is unused as the the **ProductRef** and **AisleRef** combined references the respective **ProductUsage** entry.

**Aisleref** is a reference to the underlying **Aisle** *(which then allows a reference to the **Store**)*.

* Note, currently entries are kept as they could be useful for potential enhancements in regards to historical information.

### Rules ###
Here's a screen shot of the **Rules** option;

![RulesTable](http://i.imgur.com/UBWzo1g.png)

**ID** is the unique identifier.

**Name** is the **Rule's Name** (in the example it would be easy to consider this as the **Product Name**, it can be different/needn't be the **Product Name**).

**Type** is currently unused.

**Prompt** is a boolean flag indicating whether the **Rule** is prompted or not *(0 (false) is not prompted 1 (true) is prompted)*.

**Period** is an integer that represents one of the defined periods *(e.g. DAYS (0), WEEKS  (1) etc [defined in  values table])*.

**Multiplier** is an integer used in conjucntion with **Period** in order to determine when the next occurence of the rule activate (via **ActON**).

**ActON** is a date. When the date is reached, or passed, then a **Shopping List** entry is added.

**ProductRef** references the **Product**  and in combination with **AisleRef** references the **Product Usage** *(where the actual **Product Name** is retrieved from)*.

**AisleRef** references the **Aisle** and in cobmination with **Productref** references the **Product Usage**.

**Uses** the number of times that the **Rule** has **Acted** and thus added a **Shopping List** entry.

**MaxCost** is currently unused.

**MinCost** is currently unused.

### Values ###
**Values** is used to store values used by **Shopper**. Currently it only holds the **Period** names, as used by **Rules** and one unused value called Debug.
This table supports storing 3 Types of values. Text, Integers and Real/Decimal numbers.

Here's a screen shot of the **Values** option;

![ValuesTable](http://i.imgur.com/1c3yy6N.png)

**ID** is the unique identifier for a row/entry.

**Name** is the name of the entry. Duplicate names (e.g. AutoAddPeriods) faciltates build arrays (e.g. all AutoAddPeriods can be extracted as a TEXT array).

**Type** is the type of the data associated with the stored data.

**IntVal** is the value of the integer stored, if the type is INTEGER.

**RealVal** is the value of the real/decimal number stored, if the type is REAL.

**StrVal** is the value of the text/string stored, if the type is TEXT.

**Flag** is currently unused (it was going to be used to drive settings, that is if 1 then the value would be adjustable via the settings).

**Notes** is currently unused (it was going to the text displayed by settings describing the respective setting). 


## The SCHEMA Option ##

The **SCHEMA** option displays the tables and the columns within the tables, and the column attributes as extracted from the database via a **SELECT** query to get all the tables from the **sqlite_master  table** and then a **PRAGMA table_info** query for each table. 

The displayed **ListView** is dynamically built. 

Rather than the table pseudo table/column names used in the previous section covering the **DATA** option, the names provided are accurate. An exception being that table names have been changed from lowecase to uppercase. 

Here's a screen shot* (Note, the list is scrollable and thus will/may not show all information on the screen at once)*;

![Schema](http://i.imgur.com/Hp2VQ1Z.png)