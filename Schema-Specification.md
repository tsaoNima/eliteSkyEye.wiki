schemas.json describes the table schemas for the [[GDW|Geographic Data Warehouse]] and [[RDA|Recon Data Analyzer]]. It's split up into three parts:

* Types dictionary
  * Contains all the SQL types the table schemas can use.
* GDW schemas
  * A dictionary of schema entries. Each schema entry consists of an array of column entries, and each column entry is a tuple consisting of the following:
    * Column name
    * Column type
    * Column max character length (0 if there is no limit)
    * Column can be null (true if the column can be null, false otherwise).
* RDA schemas
  * A dictionary of schema entries, as with the GDW schemas dictionary.