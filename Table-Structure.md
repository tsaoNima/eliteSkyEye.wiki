SkyEye effectively has two kinds of tables - tables for the [[RDA|Recon Data Analyzer]], and tables for the [[GDW|Geographic Data Warehouse]].

# RDA Tables
* Events
  * Event type
  * Event parameters

# GDW Tables
* Government Type (Dimension)
  * Name (string)
  * Generates police? (bool)
  * _Must_ have a "None" government.
* Economy Type (Dimension)
  * Name (string)
  * _Must_ have a "None" economy.
* Faction (Dimension)
  * Name (string)
  * Government type (foreign key)
  * _Must_ have a "None" faction.
  * Global state (foreign key)
* System (Dimension)
  * System name (string)
  * Galactic coordinates (3 floats)
  * Owning faction (foreign key)
* System Celestial Structure (Dimension). Stores permanent natural structures, such as planets and suns.
  * Celestial name (string)
  * Celestial type (foreign key)
  * Ring type (foreign key)
  * Distance from entry point (float, can be null)
* Structure (Dimension). Stores artificial structures, such as orbital or planetary stations.
  * Structure name (string)
  * Structure type (foreign key)
  * Owning faction (foreign key)
    * _Constraint:_ Cannot be None.
  * Economy (foreign key)
    * _Constraint:_ Cannot be None.
  * Related celestial (foreign key). This is the celestial this structure is based on or orbits.
  * Distance from celestial (float)
  * Celestial relationship (foreign key). This defines if the structure orbits or is physically based on the given celestial.
    * _Constraint:_ a structure can't be physically based on a star! [Give own article.]
  * Economy (foreign key). Low priority.
  * Has service: refuel (bool). Optional.
  * Has service: reload (bool). Optional.
  * Has service: shipyard (bool). Optional.
* CZ Intensity (Dimension)
  * Name (string)
* War (Fact)
  * Faction 1 (foreign key)
  * Faction 2 (foreign key)
  * _Constraint:_ Shouldn't be able to add a war unless both factions have global state: war. More accurately, adding a war should set both faction's global state to War, but BGS is weird and I need to consult with BGS gurus first.
  * Collected bounties for Faction 1 (float). Optional.
  * Collected bounties for Faction 2 (float). Optional.
  * Number of Faction 1 capships killed (int). Optional.
  * Number of Faction 2 capships killed (int). Optional.
  * War start date (foreign key). [Give own article.]
  * War end date (foreign key). [Give own article.]
* Conflict Zone (Fact)
  * Related celestial (foreign key)
  * Distance from celestial (float)
  * Intensity (foreign key)
  * Related war (foreign key)
  * Faction 1 has deployed capital ship? (bool)
  * Faction 2 has deployed capital ship? (bool)
  * Still visible? (bool)
  * Last updated date (foreign key). [Give own article.]
* Faction in System (Fact)
  * Faction (foreign key)
    * _Constraint:_ Cannot be None.
  * System State (foreign key). [Give own article.]
  * Faction entered system Date (foreign key). [Give own article.]
  * Faction left system Date (foreign key). [Give own article.]
  * Last updated date (foreign key). [Give own article.]