Documentació del joc creat per Eloi Andreu, Pau Garrido i Nil Comasólivas sobre el joc JumpFireman.

# Introducció

JumpFireman és un videojoc d'un bomber que vitatja amb el seu camió per anar a salvar un edifici que ha estat bombardejat, l'objectiu es doncs, arribar lo abans possible al edifici esquivant tots els obstacles que es troba a la carratera, i un cop alla pujar amunt a l'edifici per a salvar a la gent.

# Descriure breument el disseny implementat

Per a començar el treball, vam agafar de base l'exemple que se'ns va presentar a classe i vam fer alguns canvis per a provar com funcionava el motor phaser. A partir d'allà vam anar creant diferents mètodes que ens permeten crear els objectes del joc. El primer minijoc, està fet de manera que els objectes van pujant o baixant a l'interfície. mentre que la imatge del fons es crea a mesura que avançem. Aquesta és el doble del tamany del quadre de joc que tenim per tant al avançar es va afegint carretera amunt. El joc de saltar anem saltant cap amunt a les plataformes per arribar al cim de tot. 

# Descripció de les parts més rellevants de la implementació


Pel que fa al primer minijoc, els objectes tenen un settimeout per a que els objectes es creein cada cert temps. Això és va executant tota l'estona menys quan fem pausa, moment on no s'executen. A partir d'una variable int, a valor 0, no s'executa cap creació i a valor -1 es van creant objectes. 
Per altre banda, el camió de bombers es pot moure endevant,enradere i als costats, i té com a límit els costats de la carretera per a no poder-se sortir de la pantalla.

Per a fer el guardat del joc, s'utilitza un sistema semblant al del joc individual. Tenim un array a localStorage per a gestionar els saves, i un altre per a guardar els canvis entre el joc del camió i el de saltar. Així al menú tenim el Load Game per a carregar les partides que haguem guardat.

Per els aspectes visuals del joc, hem utilitzat la imatge de la carretera per a tenir de fons, mentre que hem centrat el requadre del joc. Els botons són de tipus div, així ens permet fer més retocs i estilitzar més. Trobem també que s'ha utilitzat groc,negre i gris per a fer de conjunt amb el fons de carretera, així veiem capses grogues plenes de gris, amb botons pixelats de color negre.

# Conclusions i problemes trobats

Generalment sempre hi ha problemes al programar, alguns d'ells que hem trobat són:

-Alhora de fer el Pause del joc, no aconsseguiem que al resumir el joc el camió avançes, en general hi havia bastants problemes perque un cop solucionat que el camió pares i llavors tornes a funcionar, sorgia el problema delas objectes que es seguien creant i s'acumulaven. AL final la solució va ser fer servir el "semàfor" int, per tant al pausar el posem a 0 i no es pot crear res. I sobretot el fet de crear una altre escena va ajudar.
-Per altre banda, per cuadrar l'estil també hi havia alguna petita falla, ja que els "botons" són un div, i per a fer la caixa també fem un div per a ajuntar els botons. 

-Per evitar generar un mapa sencer d'una ciutat plena de cotxes, hem decidit implementar un fons amb moviment que fes la sensació de desplaçament. Aconseguir-ho ha sigut bastant difícil. Inicialment, només aconseguíem que una sola imatge es mogués de dalt a baix, ja que si anàvem generant instàncies del fons se sobreposaven amb les dels cotxes i a part, les imatges no coincidien entre elles. Finalment, hem torbat la solució utilitzant una imatge al doble de llarga que la pantalla. Cada cop que la imatge es desplaçava fins a certa altura, la tornàvem a la seva posició inicial.

-Per crear les instàncies dels cotxes, tanques,... Hem tingut bastants problemes amb el mètode update. Sempre volíem crear una instància dins l'update, apareixien moltes de cop. Per solucionar-ho, hem fet servir mètodes recursius (es criden a ells mateixos al cap de cert temps) cridats per primer cop dins del create().
-També, la creació dels cotxes ha suposat una petita dificultat: aconseguir que apareguessin al carril corresponent amb la direcció corresponent al carril. Calia trobar les posicions (x) de cada carril i fent servir un parell de condicions (if) solucionar la direcció del cotxe i la velocitat.

# Enllaç al GitHub Pages 

# Manual d’usuari del joc

Per a moure'ns per el primer minijoc, hem d'utilitzar les Fletxes del teclat. Així ens mourem en les quatre direccions. En el joc de saltar, la fletxa en amunt serveix per saltar i amb les de esquerra i dreta ens movem respectivament en aquestes direccions.

En el joc de la carretera, les tanques ens paren el cotxe i fan que és finalitzi la partida. També ho fan els altres cotxes si xoquem amb aquests. Les taques de oli que apareixen ens relantitzen el cotxe i ens tiren enradere. Els objectes bidó ens omplen la gasolina al 100% i l'objecte edfici ens porta a l'altre joc on hem de escalar edificis per salavr gent. Per tornar hem de salvar la persona d'adalt l'edifici. Així tornarem on estavem de la carretera. 