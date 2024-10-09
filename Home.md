### Test de non-regression : 

**Scenario 1 - Salon Privee - Pas de moderateur**

* 3 Participants : 1 admin - 2 par defaut
* Admin quitte le salon
* => resultat attendu : les 2 par default deviennent admin
* Note : tous les invites seront admin

**Scenario 2 - Salon Privee - Pas de moderateur - Multi Admin**
* 3 Participants : 2 admin - 1 par defaut
* 1 Admin quitte le salon
* => resultat attendu : 1 admin doit rester admin, 1 par defaut doit rester par defaut
* Note : tous les invites seront admin

**Scenario 3 - Salon Privee - Moderateur**
* 3 Participants : 1 admin - 1 moderateur - 1 par defaut
* Admin quitte le salon
* => resultat attendu : 1 moderateur doit devenir admin

**Scenario 4 - Salon Externe - Pas de moderateur**
* 6 Participants : 1 admin - 3 par defaut - 2 externe
* Admin quitte le salon
* => resultat attendu : les 3 par default doivent devenir admin , les 2 externes doivent rester pareil

**Scenario 5 - Salon Externe - Moderateur**
* 6 Participants : 1 admin - 2 moderateurs - 1 par defaut - 2 externe
* Admin quitte le salon
* => resultat attendu : 2 moderateurs doivent devenir admin

**Scenario 6 - Salon Externe - Quitter le salon**
* Je cree un salon externe
* Je quitte le salon externe (personne n'est dans le salon)
* => resultat attendu : on peut quitter le salon sans erreur