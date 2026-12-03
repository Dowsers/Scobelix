# Flux entrants et sortants de Scobelix

Ce document recense tout ce que Scobelix reçoit de son environnement et des autres outils de l'écosystème Dowsers, et tout ce qu'il leur remet : pour chaque flux, le **fournisseur** (qui produit la donnée), le **consommateur** (qui la lit), le support de l'échange et le format échangé. Les formats eux-mêmes — champs, types, valeurs par défaut — sont regroupés dans [formats.md](formats.md).

C'est une vue de regroupement : elle ne crée aucune exigence. Chaque ligne renvoie à la section de la spécification fonctionnelle ([architecture](../specification-fonctionnelle/architecture.md), [pipeline de décompilation](../specification-fonctionnelle/pipeline-decompilation.md), [résolution des signatures](../specification-fonctionnelle/resolution-signatures.md), [génération Solidity](../specification-fonctionnelle/generation-solidity.md), [sorties](../specification-fonctionnelle/sorties.md), [intégration](../specification-fonctionnelle/integration.md)) ou de la spécification du [paramétrage](../specification-parametrage/parametrage-signatures.md) qui fait foi, et à ses exigences `FR-…` ; en cas d'écart, ces documents priment. Les flux sont identifiés `IF-FLX-NN` et les formats `IF-FMT-NN`, uniquement pour se citer l'un l'autre.

## 1. Vue d'ensemble

Scobelix est un décompilateur de bytecode EVM livré comme commande `scobelix` et comme bibliothèque Python : il s'exécute de façon synchrone dans le processus de son appelant, n'expose aucune route, n'écoute aucun port et ne lit aucune file de messages (architecture §1). Il est fournisseur de pseudo-code, d'un AST JSON, d'un payload JSON combiné, d'une reconstruction Solidity et d'un rapport de vérification ; il est consommateur d'un bytecode runtime ou d'une adresse, de données de signatures locales et, sur demande, d'un compilateur Solidity et de machines EVM. Ses seuls échanges en ligne sont la lecture du code d'une adresse auprès d'un nœud Ethereum et le téléchargement, explicitement autorisé, d'un compilateur Solidity.

```mermaid
flowchart LR
    subgraph fournisseurs["Fournisseurs"]
        APP["Programme appelant, tarkastus_server, opérateur"]
        NODE["Nœud Ethereum"]
        SIG["Données de signatures du paquet"]
        ABI["Fichiers ABI de l'utilisateur"]
        SOLC["Compilateur Solidity"]
        BIN["binaries.soliditylang.org"]
        EVM["Machines EVM pyrevm et py-evm"]
        SIGDB["Base de signatures (cache utilisateur ou SCOBELIX_SIGDB)"]
        GIT["Dépôt distant"]
    end
    SCO["Scobelix"]
    subgraph consommateurs["Consommateurs"]
        APP2["Programme appelant, tarkastus_server, opérateur"]
        FS["Système de fichiers"]
        ENV["Environnement d'installation"]
        GIT2["Dépôt distant"]
    end
    APP -- "arguments, environnement, bytecode ou adresse, appels Python" --> SCO
    NODE -- "code déployé d'une adresse" --> SCO
    SIG -- "signatures de fonctions, événements, erreurs" --> SCO
    ABI -- "ABI JSON à convertir" --> SCO
    SOLC -- "version, résultats de compilation" --> SCO
    BIN -- "liste et binaires du compilateur" --> SCO
    EVM -- "exécutions du niveau L3" --> SCO
    SIGDB -- "signatures vérifiées et fusionnées" --> SCO
    GIT -- "envois, étiquettes existantes, secret de versionnage" --> SCO
    SCO -- "pseudo-code, AST JSON, payload combiné, Solidity, rapport de vérification" --> APP2
    SCO -- "journal, résumés, code de sortie" --> APP2
    SCO -- "base de signatures, compilateurs téléchargés, profil, fichier de signatures locales régénéré" --> FS
    SCO -- "paquet Python, bytecodes de référence" --> ENV
    SCO -- "commit et étiquette de version" --> GIT2
```

## 2. Flux entrants

Scobelix est le consommateur ; la colonne « Consommateur » précise quel composant du dépôt lit la donnée.

| Flux | Fournisseur | Consommateur | Support | Format | Référence |
|---|---|---|---|---|---|
| **IF-FLX-01** — Arguments et variables d'environnement | opérateur au terminal ; programme appelant, dont le worker Scobelix de tarkastus_server | commande `scobelix` ; interface Python, pour les variables d'environnement et pour les seuls mots `--verbose` et `--explain` des arguments du processus hôte (FR-ARCH-58) ; outil de régénération des signatures, pour ses deux variables | arguments du processus et environnement | IF-FMT-01 | architecture §4, §7 et §9 (FR-ARCH-20 à FR-ARCH-30, FR-ARCH-46 à FR-ARCH-60, FR-ARCH-75, FR-ARCH-78) |
| **IF-FLX-02** — Entrée à décompiler : bytecode runtime ou adresse de contrat | opérateur ; programme appelant | commande `scobelix` ; fonctions de décompilation de l'interface Python | argument positionnel, entrée standard (valeur `-`, toujours lue comme un bytecode) ou paramètre de la fonction | IF-FMT-02 | architecture §2 et §7 (FR-ARCH-07, FR-ARCH-08, FR-ARCH-47 à FR-ARCH-50) ; pipeline de décompilation §2 (FR-DEC-03, FR-DEC-04) |
| **IF-FLX-03** — Appels de l'interface Python | programme Python hôte, dont la construction de l'image `scobelix` de tarkastus_server (construction anticipée de la base de signatures, liste des compilateurs installés) | interface de programmation Python : décompilation, génération, validation, vérification, slots de proxy, base de signatures | appel de fonction, dans le processus et sur le fil d'exécution de l'appelant | IF-FMT-03 | architecture §8 (FR-ARCH-62 à FR-ARCH-74) |
| **IF-FLX-04** — Code déployé d'un contrat | nœud Ethereum (point d'accès JSON-RPC) | décompilation depuis une adresse | requête émise par la bibliothèque d'accès Ethereum vers le point d'accès de `WEB3_PROVIDER_URI`, sinon vers un nœud local par défaut | IF-FMT-04 | intégration §1 (FR-INT-01 à FR-INT-06) ; architecture §4 (FR-ARCH-28) |
| **IF-FLX-05** — Données de signatures embarquées | paquet Scobelix (`abi_dump.xz`, `extra_sigs.json`, `local_sigs.json`) | construction de la base de signatures | fichiers lus à l'intérieur du paquet installé | IF-FMT-05 | paramétrage §1 à §4 ; résolution des signatures §2 (FR-SIG-01 à FR-SIG-08) ; intégration §3 (FR-INT-15) |
| **IF-FLX-06** — Base de signatures | Scobelix lui-même (construction unique, à la première recherche) ; exploitant qui désigne une base déjà construite par `SCOBELIX_SIGDB` | nommage des points d'entrée et du texte, générateur Solidity, interface Python de la base | fichier SQLite `sigdb-<schéma>-<empreinte>.sqlite` du répertoire de cache utilisateur, ouvert en lecture seule | IF-FMT-06 | résolution des signatures §3 (FR-SIG-09 à FR-SIG-25) ; paramétrage §6 (FR-PARAM-28, FR-PARAM-29) ; intégration §3 (FR-INT-13, FR-INT-14) |
| **IF-FLX-07** — Fichiers ABI à convertir | utilisateur de l'outil de régénération (aucun fichier de ce genre n'est livré avec le dépôt) | outil de régénération des signatures | fichiers `abi*.json` lus récursivement sous les répertoires de `SCOBELIX_ABI_ROOTS` | IF-FMT-07 | paramétrage §5 (FR-PARAM-20 à FR-PARAM-27) ; résolution des signatures §5 (FR-SIG-36 à FR-SIG-43) |
| **IF-FLX-08** — Version et résultats du compilateur Solidity | compilateur `solc` installé ou téléchargé (binaire externe facultatif) | génération (contrôle des déclarations de stockage), validation, vérification | processus fils : `--version`, `--standard-json` par l'entrée et la sortie standard, `--bin` sur un fichier temporaire | IF-FMT-08 | intégration §2.1 (FR-INT-07 à FR-INT-09) ; génération Solidity §5 (FR-SOL-52 à FR-SOL-56) |
| **IF-FLX-09** — Liste et binaires officiels du compilateur | `https://binaries.soliditylang.org` | résolution des compilateurs, sur autorisation explicite seulement | HTTPS, requêtes portant un en-tête `User-Agent` propre au système | IF-FMT-09 | intégration §2.1 (FR-INT-10) ; architecture §4 (FR-ARCH-30) |
| **IF-FLX-10** — Exécutions des machines EVM | pyrevm et py-evm (option d'installation `verify`) | niveau L3 de la vérification | appels de bibliothèque, dans le processus | aucun format propre ; résultats repris dans IF-FMT-14 | intégration §2.2 (FR-INT-11, FR-INT-12) ; architecture §5 (FR-ARCH-37) |
| **IF-FLX-24** — Envois, étiquettes existantes et secret de versionnage | dépôt distant : envois de commits et demandes de fusion sur la branche de travail (`Tokenix`, nom constaté dans les workflows) ou `master`, étiquettes `vX.Y.Z` existantes ; exploitant du dépôt, pour le secret `BUMP_VERSION_TOKEN` | workflow de tests ; workflow de versionnage | déclencheurs et secret du dépôt ; historique git | IF-FMT-18 | intégration §5 (FR-INT-24 à FR-INT-31) |

*Note contextuelle : la nature de l'argument positionnel se décide sur sa seule longueur, sans contrôle du contenu : un code runtime de 20 octets écrit avec son préfixe `0x` (42 caractères) est pris pour une adresse et déclenche IF-FLX-04, à moins que `--bytecode` ne soit passé ; une adresse écrite sans son préfixe `0x` est décompilée comme un bytecode (architecture §7, FR-ARCH-48). Un bytecode de 21 octets écrit sans préfixe (42 chiffres) est lui aussi pris pour une adresse, mais la conversion au format checksum le rejette avant tout accès au nœud (intégration §1, FR-INT-02) : la commande se termine avec le code 1 et une trace d'exception, sans IF-FLX-04. La note contextuelle qui suit FR-ARCH-48 annonce au contraire, pour ce cas, un accès au nœud ; le code suit FR-INT-02.*

*Note contextuelle : un point d'accès désigné par `WEB3_PROVIDER_URI` mais injoignable est silencieusement remplacé par un nœud local joignable ; le système n'applique ni reprise ni délai propre à cet échange (intégration §1, FR-INT-04 et FR-INT-05).*

*Note contextuelle : aucun service de signatures en ligne n'est jamais consulté : les quatre sources de signatures sont locales, la quatrième étant une table interne qui fait partie du système et non de ses données (architecture §1, FR-ARCH-03 ; résolution des signatures §2, FR-SIG-01 et FR-SIG-08).*

## 3. Flux sortants

Scobelix est le fournisseur ; la colonne « Fournisseur » précise quel composant du dépôt produit la donnée.

| Flux | Fournisseur | Consommateur | Support | Format | Référence |
|---|---|---|---|---|---|
| **IF-FLX-11** — Pseudo-code texte | commande sans drapeau de format ; champ `text` du résultat de décompilation | opérateur ; programme appelant | sortie standard ; clé `text` du payload combiné ; valeur de retour Python | IF-FMT-10 | sorties §2 (FR-SOR-03 à FR-SOR-34) ; sorties §4 (FR-SOR-47) |
| **IF-FLX-12** — AST JSON | commande avec `--json` ; champ `json` du résultat de décompilation | programme appelant ; générateur Solidity en mode dégradé | sortie standard ; clé `json` du payload combiné ; valeur de retour Python | IF-FMT-11 | sorties §3 (FR-SOR-35 à FR-SOR-45) ; sorties §4 (FR-SOR-47) |
| **IF-FLX-13** — Payload JSON combiné | commande avec `--combined-json` | tout programme appelant, dont le worker Scobelix de tarkastus_server : c'est le contrat d'intégration générique du système | sortie standard, un objet JSON sur une seule ligne par entrée | IF-FMT-12 | sorties §4 (FR-SOR-46 à FR-SOR-51, FR-SOR-64, FR-SOR-65) |
| **IF-FLX-14** — Code Solidity reconstruit | générateur Solidity (commande avec `--solidity` ; fonction de génération) | opérateur ; programme appelant ; compilateur Solidity qui le valide ou le vérifie | sortie standard ; clé `solidity` du payload combiné ; champ `solidity` du résultat de génération | IF-FMT-13 | sorties §5 (FR-SOR-52) ; génération Solidity §2 (FR-SOL-09 à FR-SOL-21) |
| **IF-FLX-15** — Rapport de vérification | vérification (commande avec `--combined-json --solidity --verify` ; fonction de vérification ; génération avec vérification) | programme appelant | clé `solgen_verification` du payload combiné ; valeur de retour Python | IF-FMT-14 | sorties §4 et §6 (FR-SOR-50, FR-SOR-55 à FR-SOR-58) |
| **IF-FLX-16** — Résumé de vérification et statut de validation | commande avec `--solidity` sans `--combined-json`, accompagné de `--verify` ou de `--validate-solidity` ; avec `--combined-json`, ces informations passent par les clés `solgen_verification` et `solgen_validation` de IF-FLX-13 | opérateur | sortie d'erreur, jamais la sortie standard | IF-FMT-15 | sorties §5 (FR-SOR-52 à FR-SOR-54) |
| **IF-FLX-17** — Journalisation et message d'entrée invalide | commande ; interface Python, par la hiérarchie de journalisation du programme hôte | opérateur ; programme appelant | sortie d'erreur de la commande | IF-FMT-16 | sorties §7 (FR-SOR-59 à FR-SOR-62) ; architecture §8 (FR-ARCH-72) |
| **IF-FLX-18** — Code de sortie | commande `scobelix` | programme appelant ; opérateur | code de retour du processus | IF-FMT-01 | architecture §7 (FR-ARCH-61) |
| **IF-FLX-19** — Résultats de l'interface Python | fonctions publiques de l'interface Python | programme Python hôte, dont la construction de l'image `scobelix` de tarkastus_server | valeur de retour et exceptions | IF-FMT-03 | architecture §8 (FR-ARCH-63 à FR-ARCH-70) |
| **IF-FLX-20** — Fichiers écrits | construction de la base de signatures ; résolution des compilateurs ; validation ; option `--profile` | processus Scobelix ultérieurs ; opérateur (outils standards d'analyse de profil) | système de fichiers : répertoire de cache utilisateur, `SCOBELIX_SOLC_DIR`, répertoire temporaire, répertoire courant | IF-FMT-06, IF-FMT-17 | intégration §3 (FR-INT-13 à FR-INT-18) ; sorties §7 (FR-SOR-63) |
| **IF-FLX-21** — Fichier de signatures locales régénéré | outil de régénération des signatures | construction de la base de signatures des processus suivants (IF-FLX-05), pour la seule destination par défaut ; un fichier écrit ailleurs par `SCOBELIX_SIGS_OUT` n'est jamais lu par la décompilation (FR-SIG-46) ; opérateur, pour les messages | fichier désigné par `SCOBELIX_SIGS_OUT`, par défaut le fichier livré dans le paquet ; messages sur la sortie standard | IF-FMT-05, IF-FMT-17 | résolution des signatures §5 (FR-SIG-44 à FR-SIG-46) ; paramétrage §2 (FR-PARAM-06) |
| **IF-FLX-22** — Paquet Python et étiquette de version | construction du paquet ; workflow de versionnage | environnement qui installe Scobelix, dont la construction de l'image `scobelix` de tarkastus_server, qui clone la branche de travail (ou une étiquette), installe le paquet et lit les étiquettes `v<X.Y.Z>` pour figer la version qu'elle publie ; dépôt distant | paquet `scobelix` construit par poetry-core ; commit de version et étiquette git `v<X.Y.Z>` | IF-FMT-18 | intégration §4 et §5 (FR-INT-19 à FR-INT-23, FR-INT-28 à FR-INT-31) |
| **IF-FLX-23** — Bytecodes de référence de la suite de tests | suite de tests du dépôt (fichiers `tests/fixtures/bytecode/*.hex`) | suite de tests ; test de fumée de la construction de l'image `scobelix` de tarkastus_server, qui décompile `FunctionTraits.hex` | fichiers du dépôt cloné | IF-FMT-02 | intégration §6 (FR-INT-34) |

*Note contextuelle : une base déjà complète désignée par `SCOBELIX_SIGDB` n'est pas reconstruite et n'a pas d'empreinte dans son nom : un fichier de signatures locales régénéré, même à l'emplacement par défaut, n'y est pas pris en compte tant que cette base reste en place (résolution des signatures §3, FR-SIG-12, FR-SIG-14 ; paramétrage §6, FR-PARAM-28 ; architecture §8, FR-ARCH-74).*

*Note contextuelle : les spécifications de ce dépôt ne décrivent aucune intégration avec un programme appelant particulier : Scobelix y est un outil autonome, que tout programme utilise par sa commande ou par son interface Python (intégration, préambule ; sorties §4, FR-SOR-51). Son emballage en worker de file Redis est porté par tarkastus_server, qui lance la commande et lit le payload combiné (IF-FLX-13) : la file, le message de tâche, le résultat et les événements relèvent de la spécification de tarkastus_server et ne sont pas des flux de ce dépôt.*

*Note contextuelle : la commande n'écrit sa sortie principale qu'une fois l'entrée entièrement traitée ; un processus arrêté de l'extérieur avant ce moment n'en écrit rien. Un appelant qui impose un délai doit accorder le budget de temps global augmenté d'une marge, que ce budget ne borne pas (architecture §4, FR-ARCH-81).*

*Note contextuelle : le drapeau `--explain` écrit des étapes intermédiaires sur la sortie standard avant la sortie principale : il rend invalides les flux IF-FLX-12 et IF-FLX-13, qui cessent d'être du JSON (architecture §7, FR-ARCH-59).*

*Note contextuelle : le pipeline Jenkins et le script shell hérités que contient le dépôt ne font pas partie du contrat d'intégration et ne portent aucun flux de ce document (intégration §7, FR-INT-38).*

## 4. Flux par façade

Les mêmes capacités sont atteintes par deux façades d'invocation, auxquelles s'ajoute l'outil satellite de régénération des signatures (architecture §2, §7 à §9) ; toutes n'empruntent pas les mêmes flux.

| Façade | Flux entrants propres | Flux sortants propres |
|---|---|---|
| Commande `scobelix` | IF-FLX-01 (arguments et environnement), IF-FLX-02 (argument positionnel ou entrée standard) | une seule sortie principale par entrée parmi IF-FLX-11 à IF-FLX-14, selon la précédence des drapeaux de format ; IF-FLX-15 dans le seul payload combiné ; IF-FLX-16 (avec `--solidity` sans `--combined-json` seulement), IF-FLX-17 et IF-FLX-18 ; fichier de profil de IF-FLX-20 |
| Interface Python | IF-FLX-02 et IF-FLX-03 (paramètres des fonctions) ; les variables d'environnement de IF-FLX-01, sauf `SCOBELIX_TIME_BUDGET`, jamais lue par cette façade, et sauf `SCOBELIX_ABI_ROOTS` et `SCOBELIX_SIGS_OUT`, réservées à l'outil de régénération (FR-ARCH-29) ; les mots `--verbose` et `--explain` des arguments du processus hôte (FR-ARCH-58) | IF-FLX-19, dont les objets portent IF-FLX-11, IF-FLX-12, IF-FLX-14 et IF-FLX-15 ; le désassemblage, le bytecode et les fonctions en mémoire, exposés par cette seule façade ; IF-FLX-17 sous le contrôle du programme hôte |
| Outil de régénération des signatures | IF-FLX-07 ; les variables `SCOBELIX_ABI_ROOTS` et `SCOBELIX_SIGS_OUT` de IF-FLX-01 | IF-FLX-21 |

Les flux IF-FLX-05 et IF-FLX-06 sont communs aux deux façades de décompilation et de génération, de même que les écritures de IF-FLX-20 autres que le fichier de profil (base de signatures, compilateurs téléchargés, répertoire temporaire de la validation). IF-FLX-04 n'existe qu'en mode adresse ; IF-FLX-08 à IF-FLX-10 ne sont sollicités que par la génération, la validation et la vérification, qui toutes tolèrent l'absence du compilateur et des machines EVM. IF-FLX-22 à IF-FLX-24 ne dépendent d'aucune façade : ils décrivent la distribution du système, sa suite de tests et son intégration continue.
