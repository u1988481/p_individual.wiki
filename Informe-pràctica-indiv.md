**Introducció**
El joc està majoritàriament desenvolupadat amb Phaser. Consisteix en descobrir parelles de cartes iguals amb diferents nivells de dificultat i modes de joc. Permet guardar i carregar partides.

**Disseny del Joc**
Menú Principal: Botons per començar una partida nova, veure puntuacions i carregar partides guardades.
Opcions de Joc: Selecció de nombre de parelles i dificultat abans de començar.
Escena de Joc: Mostra les cartes i gestiona les interaccions del jugador.
Mode 2: Joc alternatiu amb nivells progressius i punts.
Carregar Partides: Llista les últimes cinc partides guardades i permet continuar-les.

**Implementació Rellevant**
Menú Principal: Crea botons i gestiona la transició a les escenes.
Opcions de Joc: Configura els paràmetres de la partida.
Escena de Joc: Gestió de cartes, interaccions i lògica del joc.
Mode 2: Similar a l'escena de joc amb nivells progressius i possibilitat de guardar.
Carregar Partides: Mostra i carrega partides guardades.

**Conclusions i Problemes**
Solapament d'escenes: L'escena GameScene es solapa amb les altres.
Emmagatzematge local: Problemes per guardar i carregar les partides.