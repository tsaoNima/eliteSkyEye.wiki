SkyEye effectively has two kinds of tables - tables for the [[RDA|Recon Data Analyzer]], and tables for the [[GDW|Geographic Data Warehouse]]. The table schemas are serialized via the JSON-based [[Schema Specification|Schema Specification]].

# RDA Tables
* [[Events|Table Structure.RDA.Event]]
* [[Player Info|Table Structure.RDA.Player Info]]
* [[Player Alias Types|Table Structure.RDA.Player Alias Types]] (low priority)
* [[Player Aliases|Table Structure.RDA.Player Aliases]] (low priority)

# GDW Tables
* [[Government Type (Dimension)|Table Structure.GDW.Government Type]]
* [[Economy Type (Dimension)|Table Structure.GDW.Economy Type]]
* [[Faction (Dimension)|Table Structure.GDW.Faction]]
* [[System (Dimension)|Table Structure.GDW.System]]
* [[System Celestial Structure (Dimension)|Table Structure.GDW.System Celestial Structure]]. Stores permanent natural structures, such as planets and suns.
* [[Structure (Dimension)|Table Structure.GDW.Structure]]. Stores artificial structures, such as orbital or planetary stations.
* [[CZ Intensity (Dimension)|Table Structure.GDW.CZ Intensity]]
* [[War (Fact)|Table Structure.GDW.War]]
* [[Conflict Zone (Fact)|Table Structure.GDW.Conflict Zone]]
* [[Faction in System (Fact)|Table Structure.GDW.Faction in System]]