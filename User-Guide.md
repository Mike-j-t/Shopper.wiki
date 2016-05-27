# The Shopper User Guide #

## Overview ##
Shopper is a Android App, designed for use on 10" tablets, whose prime function is to create an **Ordered Shopping List** for use when Shopping.

The **order** of the **Shopping List** is according to three levels, **Store**, **Aisle** and **Product**.
As you shop you mark the **Products** that you have picked and are going to purchase and they, rather than being ticked off, appear markedly different. 

The screen shot below shows that **Heinz Baked Beans** are still to be purchased, and that **Test** is marked as having been purchased by clicking on the **BOUGHT** button (*at least put into the shopping basket*)).

![Shoppin List Marked and Unmarked Items](http://i.imgur.com/wOSugSv.png)

Here's some brief answers to questions that may arise from this very first screen shot from Shopper.

|||
|:---|:---|
| Question | Answer |
| What does the **DONE** button do? | The **DONE** button returns you to the preivous display (in this case back to the main display). *Note, the **DONE** button is used on many displays.* |
| What does the **TIDY** button do? | The **TIDY** button clears **BOUGHT** itmes, so it tidies the **Shopping List**. *Note, it does also undertakes underlying database management functions.* |
| What does the **BOUGHT** button do?| The **BOUGHT** button indicates that you have picked the **Product** and thus intend to purchase it. It's the equivalent of crossing the **Product** off on a physical shopping list. Note, it also updates the *Approximate Amount Spent* and the *Approximate Cost of Remaining Items*. |
| What does the **REPLACE** button do?| The **REPLACE** button, has two functions depending on the whether a **Product** has been marked or not. If used against a marked **Product** then it unmarks it and sets the number of the **Product** to purchase to **1**. That is equivalent actually to replacing the **Product** in the **Store**. If it is used against an unmarked **Product**, then it increases the number to purchase (The first number after the **Product** in an entry. ).|
| What does the **DELETE** button do?| The **DELETE** button deletes the respective entry from the **Shopping List**. This is irreversable and a record of the purchase is not kept, as opposed to **TIDY**, which keeps a record.|
| Why is the **DELETE** button red?| Red is the colour used throught **Shopper** to warn you. So you are WARNED about using the **DELETE** button.|
| Why is the word **Approximate Used**?| The intention of **Shopper** is to make the task of shopping easier rather than be an accounting type tool. Due, primarily due to the **Replace** and **Delete** button, determining accurate amounts would require signifacnt additonal processing, code and database changes. |
| Why does the marked entry for **Test** not have a **Delete** button?| As **Test** has theorectically been **BOUGHT** and to maintain statistics **DELETE** has been disabled. **TIDY** when done, will effectively remove **Test** from the **Shopping List**. If you really want to **DELETE** then you can **REPLACE** and then **DELETE**. |
| What are the numbers alongside a **Product**?| The first number is the **Number** to purchase. The second number, a monetary value, is the cost per **product**. The third number, also monetary, is the total cost of the number of **products**.|
| The displays shows that you have purchased **Test** but the **Approximate Amount Spent** is **$0.00**| **Test** has a cost of **$0.00**.|
|Why all the shades of Blue?| To distinguish different areas. e.g. if there were more Stores and Aisles then a header of mid blue would exist for each Store, likewise for multiple Aisles.  Indentation is also used. *Note, this is a rather simplistic **Shopping List***. |
|I started **Shopper** but I can't find the **Shopping List**, where is it?| **Shopper** only shows button on the **Main Display** that are relevant to the data that exists. When you fist use **Shopper** there is not enough data for there to be a **Shopping List**. You need to follow the **Getting Started** section or **Add** 1 or more **Stores**, **Aisles** (*An aisle named Aisle Default is added when adding a Store*),  and **Products**; and then **Stock** the appropriate **Aisles** with **Products** and then use the **TO GET** and/or the **Rules** options to add to the **Shopping List** before you get the **Shopping** button, which displays the **Shopping List**.|  

## Overview - Continued ##

### Terminology Used and Why! ###

In the above you may have noticed that the words **Store**, **Aisle** and **Product** appear frequently and are also bolded. That is because they are the core components of shopping. That is you couldn't shop if there were no stores to shop at. It would be useless going to a store that had no aisles (or areas) in which products were placed. As such **Stores**, **Aisles** and **Products** are core items for **Shopper**. Note that the terminology is pretty loose, that is **Stores** should be considered encompassing not only Stores, but Shops or any name/type of establishments from which you can purchase products. Likewise **Aisles** can represent any place within a store. A single word is used for simplicity.

On the main menu and if there is at least 1 **Product in an Aisle** and thus at least 1 Store and at least 1 Product, the term **TO GET** is used for the button that simulates adding something to a shopping list. The term **Shopping List** should be self-explanatory. The used for putting a **Product** in an **Aisle** (noting that our Heinz Baked Beans could be sold at different Stores or even in different locations (Aisles) in the same Store) is **Stock**. However, there isn't actually a **STOCK** button. Stocking can be done from a **Store**, **Aisle** or **Product** (how will be shown later).

The last button on the main display, which hasn't been mentioned as yet, is **RULES**. A **Rule** is a means to automatically, or semi-automatically add entries to the **Shopping List**. For example, if you buy the ubiquitous can of _Heinz Baked Beans_, every week, then you can make a rule that will add that to the **Shopping List**; again how will be explained later. Semi-automatic is a rule that Prompts (asks if you want to add the entry or skip it). 
