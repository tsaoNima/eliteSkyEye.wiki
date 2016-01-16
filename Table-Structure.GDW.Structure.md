Dimension table; stores artificial structures, such as orbital or planetary stations. Contains:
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
* Has service: refuel (bool)? Optional.
* Has service: reload (bool)? Optional.
* Has service: shipyard (bool)? Optional.
