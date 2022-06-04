Documentació del joc creat per Eloi Andreu, Pau Garrido i Nil Comasólivas sobre el joc JumpFireman.

JumpFireman és un videojoc d'un bomber que vitatja amb el seu camió per anar a salvar un edifici que ha estat bombardejat, l'objectiu es doncs, arribar lo abans possible al edifici esquivant tots els obstacles que es troba a la carratera, i un cop alla pujar amunt a l'edifici per a salvar a la gent.

Per a començar el treball, vam agafar de base l'exemple que se'ns va presentar a classe i vam fer alguns canvis per a provar com funcionava el motor phaser. A partir d'allà vam anar creant diferents mètodes que ens permeten crear els objectes del joc. El primer minijoc, està fet de manera que els objectes van pujant o baixant a l'interfície. mentre que la imatge del fons es crea a mesura que avançem. Aquesta és el doble del tamany del quadre de joc que tenim per tant al avançar es va afegint carretera amunt. El joc de saltar anem saltant cap amunt a les plataformes per arribar al cim de tot. 

Pel que fa al primer minijoc, els objectes tenen un settimeout per a que els objectes es creein cada cert temps. Això és va executant tota l'estona menys quan fem pausa, moment on no s'executen. A partir d'una variable int, a valor 0, no s'executa cap creació i a valor -1 es van creant objectes. 
Per altre banda, el camió de bombers es pot moure endevant,enradere i als costats, i té com a límit els costats de la carretera per a no poder-se sortir de la pantalla.

Per a fer el guardat del joc, s'utilitza un sistema igual al del joc individual. Tenim un array a localStorage per a gestionar els saves, i un altre per a guardar els canvis entre el joc del camió i el de saltar. Així al menú tenim el Load Game per a carregar les partides que haguem guardat.


