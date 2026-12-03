# TP Web Service SOAP avec JAX-WS RI 4.0.5

## Prérequis
- JDK 17 (ou version compatible)
- Maven 3.8+
- Connexion Internet au premier build pour télécharger les dépendances

## 1. Structure
- `model/Compte.java` : objet métier exposé en XML.
- `service/BanquePort.java` : interface du contrat SOAP.\n- `service/BanqueService.java` : implémentation des opérations SOAP.
- `server/ServeurJaxWS.java` : publication du service avec le serveur HTTP intégré à JAX-WS.
- `client/ClientSOAP.java` : client Java SOAP.

## 2. Compiler le projet
Depuis le dossier du projet :
```bash
mvn clean compile
```

## 3. Démarrer le serveur
Dans un premier terminal :
```bash
mvn exec:java -Dexec.mainClass="ma.enset.banque.server.ServeurJaxWS"
```
Le service est publié à :
`http://localhost:8080/BanqueWS`

WSDL :
`http://localhost:8080/BanqueWS?wsdl`

Laisser ce terminal ouvert.

## 4. Consulter le WSDL
Ouvrir `http://localhost:8080/BanqueWS?wsdl` dans un navigateur HTTP.
Repérer notamment :
- `service` : nom du service publié (`BanqueWS`)
- `port` : point d'accès réseau
- `portType` : opérations proposées
- `binding` : protocole SOAP et format des messages
- `types` : types XML utilisés, notamment `Compte`
- `soap:address` : URL d'accès au service

## 5. Tester avec SoapUI
1. Ouvrir SoapUI.
2. Choisir **SOAP > New SOAP Project**.
3. Donner un nom au projet.
4. Coller l'URL `http://localhost:8080/BanqueWS?wsdl`.
5. Valider : SoapUI génère les requêtes pour les trois opérations.
6. Exemples de valeurs à envoyer :
   - `convertirEuroEnDH` : `montantEuro = 100`
   - `consulterCompte` : `code = 1`
   - `consulterListeComptes` : aucun paramètre.

Le taux utilisé dans cet exemple est fixé à **1 EUR = 10,80 DH** à titre pédagogique. Il est défini dans `BanqueService.java` et doit être actualisé si le professeur demande un taux particulier.

## 6. Exécuter le client Java
Le serveur doit être démarré dans le premier terminal. Dans un deuxième terminal :
```bash
mvn exec:java -Dexec.mainClass="ma.enset.banque.client.ClientSOAP"
```

## 7. Résultats attendus (exemples)
- `100 EUR` donne `1080.00 DH` avec le taux pédagogique configuré.
- Le compte `1` retourne les informations d'Amine.
- La liste retourne les trois comptes de démonstration.

## Remarques
- Les comptes sont stockés en mémoire : ils sont réinitialisés au redémarrage du serveur.
- Les données sont fictives et servent uniquement aux tests.
- Le namespace JAX-WS 4 utilise les packages `jakarta.*`.
- Si le port 8080 est déjà utilisé, modifier l'URL dans `ServeurJaxWS.java` et dans `ClientSOAP.java` (ainsi que dans SoapUI).
