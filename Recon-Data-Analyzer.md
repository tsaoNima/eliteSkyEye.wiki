The Recon Data Analyzer (RDA) handles and posts all submitted information that should update faster than one BGS tick. This includes, but is not limited to:

* Events
  * System owner changed
  * Station owner changed
  * Capital ship spotted in conflict zone
  * War pending detected
  * Major Influence change detected

The RDA also takes in [[GDW|Geographic Data Warehouse]] information and formats it for submission to the warehouse.

The RDA must decide if information is reliable or not; if it is, it must then post the information to interested users via the output modules (or send it to the GDW if it is geographic information instead). Unreliable information might still be useful and doesn't necessarily have to be discarded; it might just have a typo instead.