- Capteur de poussière pas compatible ?  
  => code-le toi même lol
- Setup Microphone incomplet ? il ferait partie du DNMS (https://sensor.community/en/sensors/dnms)  
  => il est possible de fonctionner le micro directement sans le DNMS
- Garder *toutes* les fonctions du firmware original ? A quel point ? Comment tester les autres capteurs ?  
  => pas vraiment, plutôt garder les fonctions haut-niveau
- Comment gérer la consommation d'énergie ? le firmware original est gourmand en énergie.  
  => mettre le contrôleur / ram en veille, dans un 2e temps
- Faut-il vraiment avoir sa propre visualisation ?  
  => pas sur, peut être vu après
- ajouter un GUI sur l'écran de la gateway
- prévoir d'avoir plusieurs clients de le protocole


# A Faire

## Sensor board

- refaire le firmware
- concevoir un protocole évolutif
- transmission LoRa
- pourquoi il y autant de puces ???
- sommeil
- pas de crypto

## Gateway

- concevoir un protocole en _Rust_
- GUI sur écran
- reception LoRa

## Capteurs
- temperature en C
- pression
- batterie restante