En primer lloc, vaig crear la taula memory_save executant el codi del fitxer bdd.sql al Putty. Per guardar la partida dins la base de dades vaig fer la connexió amb el meu usuari amb la línia: "$conn = oci_connect('u1988481', 'lleurenb', 'ORCLCDB');" i posteriorment inserir els valors en el moment de fer el clic al botó de guardar amb: "$insert="INSERT INTO memory_save (uuid, pairs, points, cards )VALUES(:uuid, :pairs, :points, :cards )";".

Per carregar les dades em saltava un error en el qual load.php llegia el json_encode del save.php com a unsigned. Per solucionar-ho vaig afegir: "header('Content-Type: application/json');" a l'inici del load.php. Per saber quines dades s'han de carregar vaig fer un select ordenat per id descendent per mostrar específicament l'última partida guardada.

