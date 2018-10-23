Requisites are used in MissionDefs, ObjectiveDefs and also StoryIncidentDefs. So you should probably know how they work!
Requisites are made up of 5 lists:
* objectives - List of ObjectiveDefs that need to be finished*.
* missions - List of MissionDefs that need to be finished*.
* researchProjects - List of ResearchProjectDefs that need to be finished*.
* things - List of [ThingValue](https://github.com/RealTelefonmast/Missions-Objectives/wiki/ThingValue)s that need to be owned.
* jobs - List of JobDefs of which one needs to be started before the rest is checked for.

*Additionally we have 5 bools to ensure versatility:
* anyList - When true, any of the 5 lists needs to be finished, for the requisites to be complete.
* anyObjective - When true, any objective in the `objectives` list will need to be complete for the whole list to be complete.
* anyMission - When true, any mission will suffice
* anyResearch - When true, any research project will suffice
* anyThing - When true, any ThingValue will suffice

JobDefs are counted as `any` by default, so any of the listed jobs needs to be started, then when all other requisites are complete the requisite will also count as complete.
