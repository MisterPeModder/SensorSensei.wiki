<html><head></head><body><h2>DNMS - Description et Manuel de Construction</h2>
<h3>Version 2.2</h3>
<p><strong>© Helmut Bitter</strong></p>
<hr>
<h3>Table des matières</h3>
<ol>
<li>Introduction</li>
<li>Matériel
<ul>
<li>2.1 Aperçu du matériel</li>
<li>2.2 Cartes électroniques (PCB)</li>
</ul>
</li>
<li>Logiciel</li>
<li>Instructions de construction</li>
<li>Conditions de licence</li>
<li>Historique des modifications</li>
</ol>
<hr>
<h3>1. Introduction</h3>
<p>Le <strong>DNMS (Digital Noise Measurement Sensor)</strong> est un module de capteur conçu pour la mesure du niveau sonore. Il est optimisé pour une surveillance continue du bruit ambiant. Les valeurs mesurées sont transmises via une interface <strong>I²C</strong> à un microcontrôleur qui les analyse et les stocke.</p>
<p>L'élément central du DNMS est un microphone numérique <strong>MEMS TDK InvenSense ICS-43434</strong>. Un microcontrôleur <strong>Teensy 4.0</strong> traite les données du microphone sous forme numérique via une interface <strong>I²S</strong>, avec un échantillonnage PCM 16 bits à <strong>44,1 kHz</strong>. Les données audio sont ensuite filtrées, analysées et converties en pression acoustique en fonction de la sensibilité du microphone.</p>
<p>Le capteur DNMS fournit trois valeurs principales sur une période définie (pouvant varier entre <strong>1 et 3600 secondes</strong>), déterminée par le microcontrôleur interrogateur :</p>
<ul>
<li><strong>LAeq</strong> : Niveau sonore équivalent pondéré A, représentant l'énergie sonore moyenne sur la période donnée. C'est la valeur clé pour l'évaluation du bruit.</li>
<li><strong>LAmax</strong> : Niveau sonore maximal atteint pendant la période donnée (mesuré toutes les <strong>35 ms</strong>).</li>
<li><strong>LAmin</strong> : Niveau sonore minimal atteint pendant la période donnée.</li>
</ul>
<p>À partir du <strong>LAeq</strong>, il est possible de calculer des valeurs moyennes horaires, journalières, ou des indices de bruit utilisés par les réglementations européennes.</p>
<p>Le développement du capteur a été réalisé en collaboration avec <strong>l'Université des Sciences Appliquées de Stuttgart</strong>. Des tests comparatifs ont été effectués dans un laboratoire acoustique avec un appareil de classe 1. Plusieurs ajustements logiciels ont permis d'optimiser les signaux du microphone pour obtenir des mesures fiables.</p>
<p>L'idée de ce capteur est née dans le cadre du projet <strong>Sensor.community</strong>, qui vise à étendre la surveillance des particules fines aux mesures du bruit environnemental. Ainsi, les données collectées par le DNMS peuvent être transmises aux serveurs du réseau <strong>Sensor.community</strong> pour analyse et visualisation.</p>
<p>Deux configurations sont possibles pour l'utilisation du DNMS :</p>
<ol>
<li><strong>Capteur de bruit autonome</strong> avec un microcontrôleur et un processeur de communication intégrés.</li>
<li><strong>Capteur combiné avec un capteur de particules fines</strong>, utilisant un processeur de communication commun pour transmettre les données.</li>
</ol>
<p>Un boîtier résistant aux intempéries a été conçu pour garantir une mesure continue en extérieur.</p>
<hr>
<h3>2. Matériel</h3>
<h4>2.1 Aperçu du matériel</h4>
<p>Le capteur DNMS repose sur les composants suivants :</p>
<ul>
<li><strong>Microphone numérique ICS-43434</strong> : Il capte le son et transmet un signal numérique via I²S.</li>
<li><strong>Microcontrôleur Teensy 4.0</strong> : Il traite le signal audio, applique un filtrage et calcule les valeurs LAeq, LAmax et LAmin.</li>
<li><strong>Interface I²C</strong> : Permet la communication avec un processeur externe (ex. NodeMCU ESP8266).</li>
<li><strong>Alimentation électrique</strong> : 3,3V pour le microphone et 5V pour le Teensy 4.0.</li>
</ul>
<p>La connexion entre le microphone et le Teensy 4.0 suit le schéma suivant :</p>

Signal ICS-43434 | Signal Teensy 4.0 | Broche Teensy
-- | -- | --
GND | GND | GND
VDD | 3.3V | 3.3V
L/R | GND | GND
WS | LRCLK1 | 20
SD | IN1 | 8
SCK | BCLK1 | 21


<p>La longueur du câble I²C ne doit pas dépasser <strong>25 cm</strong>. Pour des distances plus longues, un <strong>bus I²C étendu</strong> avec le composant <strong>P82B715</strong> peut être utilisé.</p>
<h4>2.2 Cartes électroniques (PCBs)</h4>
<p>Trois versions de circuits imprimés sont disponibles :</p>
<ul>
<li><strong>Airrohr-PCB-V1.4</strong> : Carte pour le processeur de communication (NodeMCU ESP8266) avec extension de bus I²C.</li>
<li><strong>DNMS-T4.0-V1.4</strong> : Carte pour Teensy 4.0 et microphone ICS-43434.</li>
<li><strong>DNMS-T4.0+NodeMCU-V1.4</strong> : Carte combinée intégrant le Teensy 4.0 et le NodeMCU ESP8266.</li>
</ul>
<p>Les fichiers de conception sont disponibles sur <strong>GitHub</strong> : <a href="https://github.com/hbitter/DNMS">https://github.com/hbitter/DNMS</a>.</p>
<hr>
<h3>3. Logiciel</h3>
<p>Le DNMS utilise la <strong>Teensy Audio Library</strong> et un protocole I²C pour communiquer avec un processeur externe. Le logiciel est disponible sur <strong>GitHub</strong> et permet d'envoyer les données à <strong>Sensor.community</strong>.</p>
<hr>
<h3>4. Instructions de construction</h3>
<ol>
<li><strong>Assemblage du microphone</strong> : Fixation du ICS-43434 dans un tube de protection.</li>
<li><strong>Soudure et connexion des composants</strong>.</li>
<li><strong>Flashage du firmware</strong> sur le Teensy 4.0.</li>
<li><strong>Tests et calibration</strong>.</li>
<li><strong>Montage dans un boîtier résistant aux intempéries</strong>.</li>
<li><strong>Installation et mise en réseau avec Sensor.community</strong>.</li>
</ol>
<hr>
<h3>5. Conditions de licence</h3>
<p>Ce projet est open-source sous licence <strong>MIT</strong>. L'utilisation et la modification sont libres tant que la source est créditée.</p>
<hr>
<h3>6. Historique des modifications</h3>
<ul>
<li><strong>V1.1</strong> : Version initiale basée sur Teensy 3.6.</li>
<li><strong>V2.2</strong> : Mise à jour pour Teensy 4.0 avec amélioration du filtrage et de la connectivité I²C.</li>
</ul>
<hr>
<p><strong>Fin du document.</strong></p></body></html>