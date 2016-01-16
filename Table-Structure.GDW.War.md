Fact table. Contains:
* Faction 1 (foreign key)
* Faction 2 (foreign key)
* _Constraint:_ Shouldn't be able to add a war unless both factions have global state: war. More accurately, adding a war should set both faction's global state to War, but BGS is weird and I need to consult with BGS gurus first.
* Collected bounties for Faction 1 (float). Optional.
* Collected bounties for Faction 2 (float). Optional.
* Number of Faction 1 capships killed (int). Optional.
* Number of Faction 2 capships killed (int). Optional.
* War start date (foreign key). [Give own article.]
* War end date (foreign key). [Give own article.]