schemas.json describes the table schemas for the [[GDW|Geographic Data Warehouse]] and [[RDA|Recon Data Analyzer]]. It's split up into five parts:

1. Version. Specifies what version of the schema spec this is. Contains:
  * Major version number
  * Minor version number
2. Types dictionary. Contains all the SQL types the table schemas can use.
3. Modifiers dictionary. Contains all modifiers that can be placed on a table column (NOT NULL, UNIQUE, REFERENCES...).
4. GDW schemas
  * A dictionary of schema entries. Each schema entry consists of an array of column entries, and each column entry is a tuple consisting of the following:
    * Column name
    * Column type
    * An array containing the columns modifiers. If the modifier takes a parameter (such as REFERENCES), it is itself an array starting with the modifier and followed by whatever parameters it contains.
    * Column max character length (0 if there is no limit). _This is optional_; if it is omitted, assume the value is 0.
5. RDA schemas
  * A dictionary of schema entries, as with the GDW schemas dictionary.