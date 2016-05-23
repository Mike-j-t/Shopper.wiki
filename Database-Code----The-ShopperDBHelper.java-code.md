# Database Code the ShopperDBHelper.java file

All database related code is held in the one file **ShopperDBHelper.java**

This file consists of two primary sections, the class definitions for DB objects and the primary **DBHelper** code.

The class definitions define three classes that allow a pseudo DB structure to be built as objects namely **DBColumn**, **DBTAble** and **DBDatabase**. This structure is then used to build or amend the Database via methods that generate appropriate **SQL**.

## Creating and Amending the Database Tables
Note that the methodology used differs from the frequently used method of coding the table creation and amendment in the DBHelper's **onCreate** and **onUpgrade** methods. 


### Initial table creation via the DBHelper's onCreate method
Method **onCreate** is still used to create the tables however methods **generateDBSchema(db)** and **actionDBBuildSQL(db)** are used to create the tables. Method **generateDBSchema(db)** creates the pseudo schema to ensure that it is usable. Method **actionDBBuildSQL(db)** actually builds the tables according to the pseudo schema.

### Amendments via the introduced onExpand method
Method **onUpgrade** and it's version management is not used, rather an added **onExpand** method is used. This being called whenever the app is started. The **onExpand** method replicates the **onCreate** generation of the pseudo schema and build, the build would typically do nothing as the SQL for the table creation includes `IF NOT EXISTS`. If a new table were added then it would be created (note that SQL is only built for new tables anyway, as the pseudo schema is compared against the current Database).

Methods of these objects then build the SQL for the creation and or update of the actual tables via the creation of a pseudo DB schema which is compared against
what actually exists.  This comparison against what currently exists being undertaken at two points. In the mandatory DBHelper onCreate method and in
an added method onUpgrade, invoked everytime the app is run. This bypasses the standard SQLite version control methodology used.
Basically it caters for relatively simple database modifications.

**Class DBColumn - Properties**

| Property | Type | Use |
|----------|------|-----|
| usable| Boolean | Flag to indicate if the object is in a usable state |
| name | String | Column name |
| type | String | SQLite Type e.g. INT, REAL (note converted to TEXT, INTEGER, REAL or NUMERIC by the DBCOLumn\'s simplifyColumnType method)|
| primary\_index| Boolean | Flag primary index or not |
| default\_value | String | The default value of the column  as a string, if empty then no default value is set|
| order | Integer | unused at present but could facilitate ordering of columns accordingly |
| problem\_msg| String | For holding error messages |





This includes Classes :-
DBColumn						A class used for the define of table columns; an instance cconsists of a single column :-
									usable		- boolean flag indicating wheter or not this column is deemed usable
									name 		- string, that contains the name of the column
									type 		- string,(can be any of the types allowable by SQLite, however converted to stored type by simplifyColumnType(String type))
									primary_index - (boolean, defaults to false, true if the column is a primary index or part of a primary index)
									default_value - string, that is empty (not null) if no default value otherwise contains the default value for the column
									order		- integer, the order of the column NOTE ordering isn't implemented
									problem_msg - string, for messages regarding errors encountered
									
								5 constructors :-
									DBColumn()
									DBColumn(String column_name)
									DBColumn(String column_name, int sortorder)
									DBColumn(String column_name, String column_type, boolean primary_index, String default_value)
									DBColumn(String column_name,String column_type, boolean primary_index, String  default_value, int sortorder)
									
								3 Methods for setting properties :-
									setDBColumnName(String column_name)
									setDBColumnType(String column_type)
									setDefault_value(String default_value)
									
								10 methods for retrieving properties :-
									String getDBColumnName()
									String getDBColumnType()
									boolean getDBColumnIsUsable()
									boolean isDBColumnUsable() NOTE same as getDBColumnIsUsable()
									boolean getDBColumnIsPrimaryIndex()
									String getDBColumnDefaultValue()
									boolean isDBColumnPrimaryIndex() Note same as getDBColumnisPrimaryIndex()
									String getDBColumnProblemMsg()
									String getUnusableMsg() Note same as getDBColumnProblemMsg()
									int getSortorder()
									
								2 internal methods used during construction
									boolean checkDBColumnIsUsable(String caller) - Checks that column is usable and if not sets appropriate message(s)
									String simplifyColumnType(String type) (converts valuetype to core type e.g. INT, BIG INT etc returns INTEGER)
									
		example usage for the columns in the Aisles table (note uses predefined varialbes e.g. AISLES_COLUMN_ID ):-

					// Aisles Table and columns
					ArrayList<DBColumn> aislescolumns = new ArrayList<DBColumn>();					//arraylist to hold all columns for the aisles
					aislescolumns.add(new DBColumn(AISLES_COLUMN_ID,"INTEGER",true,""));			// _id column, INTEGER type, is primary index column with no default value		
					aislescolumns.add(new DBColumn(AISLES_COLUMN_NAME,"TEXT",false,""));			// name column, TEXT type, isn't primary, no default value
					aislescolumns.add(new DBColumn(AISLES_COLUMN_ORDER,"INTEGER",false,"100"));		// order columh, INTEGER type, isn't PI, defaults to 100
					aislescolumns.add(new DBColumn(AISLES_COLUMN_SHOP,"INTEGER",false,""));
					// Followed by (see DBTable classs below)
					DBTable aisles = new DBTable(AISLES_TABLE_NAME,aislescolumns);					// creates a DBTable instance called aisles which uses the ailses
					AISLES_COLUMN_COUNT = aisles.numberOfColumnsInTable();							// sets variable to number of columns in the table
					
					
DBTable							A class used for the definition of DB tables; and instance consists of the table name and an array of DBColumn instances
DB