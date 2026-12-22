# INUBIL Verify

Plateforme de certification et de vérification de diplômes sur la blockchain Polygon, réalisée pour ISTAMA INUBIL (Douala, Cameroun).

Ce dépôt présente le projet. Le code source complet est privé ; je peux le montrer lors d'un entretien.

**Démo :** https://inubil-verify.onrender.com

![Page d'accueil d'INUBIL Verify](captures/accueil.png)

## Le problème

Au Cameroun, vérifier un diplôme passe souvent par des courriers à l'établissement et des semaines d'attente. Avec INUBIL Verify, l'établissement inscrit l'empreinte du diplôme sur la blockchain au moment de l'émission. Un recruteur scanne ensuite le QR code ou saisit le numéro, et sait en quelques secondes si le document est authentique, modifié ou révoqué.

## Fonctionnement

```mermaid
flowchart LR
    E[Établissement] -->|émet le diplôme PDF| B[API NestJS]
    B -->|PDF| S[(Stockage S3)]
    B -->|SHA-256 du PDF| C[Smart contract<br/>Polygon]
    V[Vérificateur] -->|QR code / numéro| B
    B -->|compare l'empreinte| C
    B -->|authentique, modifié ou révoqué| V
```

La blockchain ne reçoit que l'empreinte SHA-256 du PDF, l'identifiant de l'université et la date d'émission. Aucune donnée personnelle n'y est écrite. Un diplôme révoqué n'est pas effacé : il reste inscrit et marqué comme révoqué.

## Fonctionnalités

- **Émission** : ajout du PDF du diplôme par l'établissement, inscription de son empreinte sur la blockchain, création d'un QR code de vérification (à part, sans modifier le PDF), e-mail à l'étudiant
- **Vérification publique** en déposant le PDF, par QR code ou par numéro unique, sans créer de compte
- **Révocation**, avec un registre public des diplômes révoqués
- **Espace étudiant** (web et mobile) : consultation des diplômes, partage par lien avec un recruteur
- **Gestion de l'établissement** : universités, départements, filières, mentions, étudiants, invitations
- **Partenaires** : clés d'API et webhooks pour vérifier des diplômes depuis un autre système
- **Sécurité** : rôles et permissions, journal d'audit, limitation du nombre de requêtes, sauvegardes planifiées

## Le smart contract

Le contrat et ses tests sont publiés dans [`contrat/`](contrat) :

- [`InubilVerify.sol`](contrat/InubilVerify.sol) (Solidity 0.8, 137 lignes)
- [`InubilVerify.test.ts`](contrat/InubilVerify.test.ts) (22 tests Hardhat)

Seul le backend, propriétaire du contrat, peut enregistrer ou révoquer un diplôme. La lecture est ouverte à tous et gratuite. Un même numéro ne peut pas être enregistré deux fois, et la propriété peut être transférée pour changer la clé du backend sans redéployer le contrat.

## Technologies

| Couche | Technologie |
|---|---|
| Blockchain | Solidity 0.8, Hardhat, Ethers.js v6, Polygon (réseau de test Amoy) |
| Backend | NestJS (30 modules), Prisma, PostgreSQL 16 |
| Frontend web | React, Vite |
| Mobile | Flutter |
| Stockage des fichiers | AWS S3 |
| Documents | PDFKit, QR codes |
| Déploiement | Docker, Render |

## Équipe

- **Flanc Bel** ([@BelCodeur2005](https://github.com/BelCodeur2005)) : backend, blockchain
- **Belvie Scindie** ([@NGANGUE-conception](https://github.com/NGANGUE-conception)) : frontend
