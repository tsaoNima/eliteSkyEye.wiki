SkyEye effectively has two kinds of tables - tables for the [[RDA|Recon Data Analyzer]], and tables for the [[GDW|Geographic Data Warehouse]].

# RDA Tables
* Events
  * Event type
  * Event parameters
# GDW Tables
* Government Type (Dimension)
* Economy Type (Dimension)
* System (Dimension)
* Faction (Dimension)
* System (Dimension)
  * System name (string)
  * Galactic coordinates (3 floats)
  * Owning faction (foreign key, can be null)
* System Celestial Structure (Dimension). Stores permanent natural structures, such as planets and suns.
  * Celestial name (string)
  * Celestial type (foreign key)
  * Ring type (foreign key)
  * Distance from entry point (float, can be null)
* Structure (Dimension). Stores artificial structures, such as orbital or planetary stations.
  * Structure name (string)
  * Structure type (foreign key)
  * Related celestial (foreign key). This is the celestial this structure is based on or orbits.
  * Celestial relationship (foreign key). This defines if the structure orbits or is physically based on the given celestial.
    * Constraint - a structure can't be physically based on a star!
  * Economy (foreign key). Low priority.
  * Has service: refuel (bool). Low priority.
  * Has service: reload (bool). Low priority.
  * Has service: shipyard (bool). Low priority.
* Conflict Zone (Fact)