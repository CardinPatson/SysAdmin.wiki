La dépendance des entreprises aux réseaux informatiques les rend de plus en plus vulnérables aux cybermenaces.
Dès lors, le risque de sécurité de la VoIPl est lié à la probabilité de perte ou d'exposition à une cyberattaque ou à une violation des données. 

#### Identification des risques

- DDoS (Distributed Denial of Service)

Le but d'une attaque de type DDos est de rendre indisponible un service en submergeant toute la bande passante afin d'empêcher les utilisateurs de l'utiliser. Dans ce cadre-ci, un réseau de botnets inonde les services VoiP de demandes de données ou de connexion, les rendant inopérants.

- Attaques Man-in-the-middle 

L'attaquent intercepte le trafic des messages SIP de signalisation d'appel et se fait passer pour l'appelant. Il peut, dès lors, détourner des appels via un serveur de redirection.

- SPIT (SPam over Internet Telephony) 

Similaire aux tentatives de Phishing et autres spams dans les emails. Ces appels SPAM sont des attaques qui effectuent des appels automatiques et lancent un enregistrement lorsque le service concerné décroche.

- Vishing (hameçonnage vocal)  

L'usurpation d'identité basé sur la VoiP est un processus par lequel un pirate vous appelle en se faisant passer pour une source de confiance afin de soutirer des informations sensibles (mots de passe,, numéros de cartes de crédit...)

- Logiciels malveillants et virus

Tout comme n'importe quel application Internet, la VoiP est vulnérable aux vers, virus et autres malwares.

- Écoutes clandestines 

Interception de la signalisation et des flux multimédias associés d'une conversation

- Falsification d'appels : les pirates tentent de perturber les appels en cours, soit en injectant des paquets de bruit ce qui rend la qualité instable, soit en retardant la livraison des paquets ce qui rend la communication inégale et instaure de longues périodes de silence.

- Détournement d'enregistrement

- Phreaking
Les pirates pénètrent dans le système VoiP afin de passer des appels interurbains, de modifier les forfaits d'appels, d'ajouter plus de crédits de compte et de passer les appels téléphoniques supplémentaires qu'ils souhaitent, au frais de l'utilisateur


- VOMIT (Voice Over Misconfigured Internet Telephones)

- Logiciels malveillants et virus

Bon nombre de ces programmes malveillants peuvent créer des portes dérobées dans le système ce qui permet à leurs auteurs d'écouter les appels et de voler des informations importantes

#### Contre-mesures contrant les risques identifiés
- DDos 
     - Connexion internet distincte et dédiée uniquement à la VoiP
     - Chiffrement de la connexion
Mise en place de listes de numéros autorisés et non autorisés. 
test de Turing

- SPIT
- VPN

- Phreaking 
contrôle d'accès et mot de passe renforcés
sensibilisation du personnel aux risques
authentification des accès à Internet
cryptage des informations transmises
analyse complète et régulière du trafic
vérification régulière des factures
- Vishing
     - Eviter de fournir des informations par téléphone à toute personne prétendant appartenir à un organisme sensible (Banque, Mutuelle, Sécurité Sociale...)
     - Rejoindre le registre des numéros de téléphone exclus
     - ne pas répondre aux invites vocales via des réponses vocales ou des tonalités
- Attaques Man-in-the-Middle
     - Eviter les réseaux Wifi publics et non sécurisés
     - Cryptage WAP/WEP fort sur les points d'accès

- Falsification d'appels : 
Activer le chiffrement de bout en bout, utiliser TLS pour authentifier les paquets de données et utiliser un logiciel de détection de point de terminaison.

- VOMIT 
Utliser un fournisseur VoiP qui crypte les appels avant qu'ils ne soient envoyés

* Choix des contre-mesures et justification.

#### Identification des risques résiduels (non-couverts par des contre-mesures)

Sources

https://aircall.io/fr/blog/best-practices-fr/les-bonnes-pratiques-en-matiere-de-risques-lies-a-la-securite-de-la-voip/

https://aircall.io/blog/tech/voip-security/

https://www.monpetitforfait.com/toutes-les-aides/phreaking-piratage-mobile#:~:text=Le%20phreaking%20d%C3%A9signe%20l'activit%C3%A9,piratage%20d'un%20standard%20t%C3%A9l%C3%A9phonique.

https://getvoip.com/blog/2020/05/06/voip-security/

https://www.cloudtalk.io/blog/5-common-voip-security-risks-that-might-threaten-your-business/

https://actualiteinformatique.fr/cybersecurite/definition-vishing-hameconnage-vocal-ou-voip

https://www.vskills.in/certification/tutorial/voip-attacks/
