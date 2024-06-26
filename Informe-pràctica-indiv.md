**Introducció**
El joc està majoritàriament desenvolupat amb Phaser. Consisteix en descobrir parelles de cartes iguals amb diferents nivells de dificultat i modes de joc. Permet guardar i carregar partides.

**Disseny del Joc**
Menú Principal: Botons per començar una partida nova, veure puntuacions i carregar partides guardades.
Opcions de Joc: Selecció de nombre de parelles i dificultat abans de començar (mode1). Selecció de la dificultat per la qual es vol iniciar la partida (mode2).
Mode 1: Mostra la partida amb les opcions escollides i mostra un missatge diferent depenent de si es guanya o es perd.
Mode 2: Joc alternatiu amb nivells progressius i punts.
Carregar Partides: Llista les últimes tres partides guardades i permet continuar-les.

**Implementació Rellevant**
Menú Principal: Crea botons i gestiona la transició a les escenes.
Opcions de Joc: Configura els paràmetres de la partida.
Escena de Joc: Gestió de cartes, interaccions i lògica del joc.

**Conclusions i Problemes**
Superposició d'escenes: L'escena GameScene se superposava amb les altres.
Emmagatzematge local: Problemes per guardar i carregar les partides (transmetre valors de variables d'un script a un altre).