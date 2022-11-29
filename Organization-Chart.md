# Organization Chart for nextGOALS

This is a Chart showing the structure of the project including the affiliations and responsibilities of partners. The contact persons for each task are assigned on the management and operative level.

```mermaid
graph TD;
nextGOALS --> server;
nextGOALS --> experimental;
nextGOALS --> simulations;
nextGOALS --> optimizer;
nextGOALS --> ontology;
nextGOALS --> archive;
nextGOALS --> AiiDA;

server --> WP_10_KIT
WP_10_KIT--> HSS
HSS --> MV

experimental --> WP_10_/_WP_6_KIT
WP_10_/_WP_6_KIT --> 1_HSS(HSS)
1_HSS(HSS) --> 1_MV(MV)

simulations --> WP_10_3DS
WP_10_3DS --> FH
FH --> HaH

optimizer --> WP_10_DTU
WP_10_DTU --> AB
AB --> JB

ontology --> WP_9_SINTEF
WP_9_SINTEF --> SC
SC --> EF
SC --> DM

archive --> WP_9
WP_9 --> GP
GP --> FL
GP --> XW

AiiDA --> WP_9_EPFL
WP_9_EPFL --> 1_GP(GP)
1_GP(GP) --> 1_FL(FL)

```  
