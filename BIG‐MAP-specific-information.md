# Organization Chart for nextGOALS

This is a Chart showing the structure of the project including the affiliations and responsibilities of partners. The contact persons for each task are assigned on the management and operative level.

```mermaid
graph TD;
FINALES2 --> server;
FINALES2 --> experimental;
FINALES2 --> simulations;
FINALES2 --> optimizer;
FINALES2 --> ontology;
FINALES2 --> archive;

server --> KIT
KIT--> HSS
HSS --> MV
HSS --> SK
server --> DTU
DTU --> 1(?)
1(?) --> SiSt

experimental --> KIT1
KIT1 --> 1_HSS(HSS)
1_HSS(HSS) --> 1_MV(MV)
experimental --> FZJ
FZJ --> ?
? --> CW

simulations --> 3DS
3DS --> FH
FH --> HaH
simulations --> DTU_1(DTU)
DTU_1(DTU) --> 2(?)
2(?) --> 3(?)
simulations --> PSI
PSI --> 1_GP(GP)
1_GP(GP) --> 1_FR(FR)
1_GP(GP) --> XW

optimizer --> DTU_2(DTU)
DTU_2(DTU) --> AB
AB --> JB
AB --> PJ

ontology --> SINTEF
SINTEF --> SC
SC --> EF
SC --> DM

archive --> 1_PSI(PSI)
1_PSI(PSI) --> GP
GP --> FL
GP --> 1_XW(XW)

```  
