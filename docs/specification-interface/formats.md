# Formats de données échangés par Scobelix

Ce document regroupe le format de chaque donnée échangée entre Scobelix, son environnement et les autres outils de l'écosystème Dowsers : la ligne de commande, l'interface Python, les données lues (nœud Ethereum, signatures, compilateur Solidity), les sorties de la décompilation, la reconstruction Solidity et son rapport de vérification, les journaux et les fichiers écrits. Chaque format `IF-FMT-NN` est rattaché aux flux `IF-FLX-NN` de [flux.md](flux.md) qui le transportent.

Comme [flux.md](flux.md), c'est une vue de regroupement : la règle complète de chaque champ (valeurs tolérées, comportement sur valeur absente ou invalide) reste énoncée par l'exigence `FR-…` citée, dans la spécification fonctionnelle ou dans la spécification du paramétrage. Les noms de fonctions Python cités viennent de la [traçabilité d'architecture](../specification-architecture/architecture.md), seule partie de la documentation qui cite le code.

## 1. Ligne de commande

### 1.1 Arguments, environnement et code de sortie

**IF-FMT-01** — arguments, variables d'environnement et code de sortie de la commande `scobelix`, également invocable par l'interpréteur Python en mode module sous le même nom (flux IF-FLX-01 et IF-FLX-18 ; architecture §7, FR-ARCH-46).

| Argument | Forme | Défaut | Rôle |
|---|---|---|---|
| Entrée | positionnel, exactement un | — | bytecode, adresse, liste séparée par des virgules ou `-` (IF-FMT-02) |
| Bytecode forcé | `--bytecode` | absent | fait lire comme un bytecode un argument de 42 caractères (FR-ARCH-48) |
| Filtre de fonctions | `--function <préfixe>` | vide : toutes les fonctions | ne décompile que les fonctions dont le nom affiché commence par ce préfixe (FR-ARCH-09, FR-ARCH-54) |
| Niveau de journalisation | `-v <niveau>` | INFO (20) | nom de niveau, insensible à la casse, ou entier (FR-ARCH-51) |
| AST JSON | `--json` | texte | sortie principale IF-FMT-11 |
| Reconstruction Solidity | `--solidity` | texte | sortie principale IF-FMT-13 |
| Payload combiné | `--combined-json` | texte | sortie principale IF-FMT-12 |
| Validation | `--validate-solidity` | absent | compile le code généré ; statut dans IF-FMT-12 ou IF-FMT-15 |
| Vérification | `--verify` | absent | génère avec la boucle de vérification ; rapport IF-FMT-14 |
| Durée de la vérification | `--verify-timeout <secondes>` | 300 | durée totale de la boucle, nombre strictement positif et fini |
| Version visée | `--target-solc X.Y.Z` | choisie par le générateur (FR-SOL-09) | version du compilateur pour laquelle le code est écrit |
| Téléchargement du compilateur | `--allow-solc-download` | variable `SCOBELIX_ALLOW_SOLC_DOWNLOAD` | autorise IF-FLX-09 |
| Niveau de réécriture | `--idiom-level` | `full` | `full` ou `exact` |
| Budget de temps global | `--time-budget <secondes>` | variable `SCOBELIX_TIME_BUDGET`, sinon aucun | borne la décompilation de chaque entrée ; nombre strictement positif et fini (FR-ARCH-78) |
| Profil | `--profile` | absent | écrit `scobelix.prof` ; sans effet sur une liste d'entrées (FR-ARCH-52, FR-ARCH-53) |
| Diagnostic | `--verbose`, `--explain` | absents | actifs par la seule présence du mot parmi les arguments du processus (FR-ARCH-58) |

Les drapeaux de format suivent une précédence stricte : `--combined-json` l'emporte sur `--solidity`, qui l'emporte sur `--json`, qui l'emporte sur le texte ; une seule sortie principale est produite par entrée (FR-ARCH-55). Toute abréviation non ambiguë d'une option déclarée est acceptée ; une option non déclarée ou une abréviation ambiguë est refusée (FR-ARCH-60).

*Note contextuelle : les options `--validate-solidity`, `--verify`, `--verify-timeout`, `--target-solc`, `--allow-solc-download` et `--idiom-level` employées sans `--solidity` sont ignorées sans message, leurs valeurs restant contrôlées (architecture §7, FR-ARCH-56).*

| Variable d'environnement | Défaut | Rôle | Exigence |
|---|---|---|---|
| `PANORAMIX_FUNCTION_TIMEOUT` | 720 | budget, en secondes, de la décompilation d'une fonction | FR-ARCH-21 |
| `PANORAMIX_VM_RUN_TIMEOUT` | 600 | budget, en secondes, de l'exécution symbolique d'une fonction | FR-ARCH-22 |
| `PANORAMIX_WHILES_TIMEOUT` | 600 | limite, en secondes, de la simplification d'une fonction | FR-ARCH-23 |
| `PANORAMIX_LOADER_TIMEOUT` | 120 | budget, en secondes, de la découverte des fonctions | FR-ARCH-24 |
| `PANORAMIX_MAX_NODE_COUNT` | 500000 | nombre maximal de nœuds d'exploration par exécution symbolique | FR-ARCH-26 |
| `SCOBELIX_TIME_BUDGET` | aucun | budget de temps global de la commande, en l'absence de `--time-budget` | FR-ARCH-78 |
| `WEB3_PROVIDER_URI` | aucun | point d'accès du nœud Ethereum, lu par la bibliothèque d'accès Ethereum | FR-ARCH-28 |
| `SCOBELIX_SIGDB` | fichier du répertoire de cache utilisateur | fichier de la base de signatures | FR-ARCH-30 |
| `SCOBELIX_SOLC_DIR` | aucun | répertoire de compilateurs consulté en premier et destination des téléchargements | FR-ARCH-30 |
| `SCOBELIX_ALLOW_SOLC_DOWNLOAD` | refus | autorise le téléchargement lorsqu'elle vaut `1`, `true`, `yes` ou `on` | FR-ARCH-30 |
| `SCOBELIX_ABI_ROOTS` | vide | répertoires parcourus par l'outil de régénération, séparés par des deux-points | FR-ARCH-29, FR-SIG-37 |
| `SCOBELIX_SIGS_OUT` | fichier de signatures locales du paquet | fichier écrit par l'outil de régénération | FR-ARCH-29, FR-SIG-44 |

Les variables `PANORAMIX_*` sont lues une seule fois, au chargement du système ; une valeur nulle d'un budget de temps désactive la limite correspondante, une valeur non entière provoque une erreur dès le chargement (FR-ARCH-20, FR-ARCH-25, FR-ARCH-27). Aucun fichier de configuration n'est lu (architecture §4).

*Note contextuelle : deux préfixes coexistent : les budgets par étape gardent le préfixe `PANORAMIX_` hérité de l'outil amont, les variables propres au système portent le préfixe `SCOBELIX_` (architecture §4).*

| Code de sortie | Signification (FR-ARCH-61) |
|---|---|
| 0 | sortie principale produite — y compris lorsque des fonctions figurent parmi les échecs, lorsque la vérification ou la validation n'a pas pu s'exécuter et, avec `--combined-json`, lorsque la génération Solidity a échoué ou a été écartée par le budget global (clé `solgen_error`) |
| 1 | toute autre exception non rattrapée (niveau de journalisation invalide, adresse invalide, erreur du nœud Ethereum) ; avec `--solidity` sans `--combined-json`, exception de la génération ou de la validation, génération sautée ou interrompue par le budget global ; une trace d'exception est écrite sur la sortie d'erreur |
| 2 | erreur de l'analyseur d'arguments (argument positionnel absent, option non déclarée, abréviation ambiguë, valeur refusée, budget de temps refusé) ; entrée invalide, qui n'est pas une chaîne hexadécimale |

L'outil de régénération des signatures est invoqué comme module dédié du paquet (`scobelix.tools.build_local_sigs` selon la traçabilité) ; il ne lit aucun argument, n'est piloté que par `SCOBELIX_ABI_ROOTS` et `SCOBELIX_SIGS_OUT`, et, lorsque la première est absente ou vide, affiche sur la sortie standard un message d'aide (variable à renseigner, exemple d'invocation) puis se termine normalement sans écrire aucun fichier (architecture §9, FR-ARCH-75, FR-ARCH-76 ; résolution des signatures §5, FR-SIG-36).

### 1.2 Entrée à décompiler

**IF-FMT-02** — bytecode runtime ou adresse de contrat (flux IF-FLX-02 et, pour les bytecodes de référence de la suite de tests, IF-FLX-23). Seul un bytecode runtime est accepté : ni code source, ni ABI ; un bytecode de création serait décompilé tel quel (FR-ARCH-04). Un bytecode de référence est un bytecode runtime écrit sur une seule ligne hexadécimale, sans préfixe `0x` ni saut de ligne final (intégration §6, FR-INT-34).

| Forme | Reconnue par | Règle | Exigence |
|---|---|---|---|
| Bytecode hexadécimal | argument d'une longueur autre que 42 caractères, ou `--bytecode` ; contenu de l'entrée standard ; paramètre de la fonction de décompilation, qui accepte aussi une suite d'octets | deux chiffres par octet, minuscules ou majuscules, préfixe `0x` ou `0X` facultatif, blancs de bord ignorés | FR-ARCH-07, FR-DEC-03 |
| Adresse de contrat | argument d'exactement 42 caractères sans `--bytecode` ; fonction de décompilation par adresse | caractères alphanumériques seulement ; convertie en minuscules puis au format checksum, conversion qui rejette une chaîne qui n'est pas une adresse hexadécimale valide ; déclenche alors seulement IF-FLX-04 | FR-ARCH-48, FR-INT-02 |
| Liste | argument contenant au moins une virgule | éléments traités successivement dans le même processus, sans retrait de leurs espaces ; une erreur interrompt les suivants | FR-ARCH-50 |
| Entrée standard | valeur `-` | contenu entier lu, blancs de bord retirés, toujours traité comme un bytecode | FR-ARCH-49 |
| Code vide | chaîne vide, ou bytecode réduit au bloc de métadonnées du compilateur | résultat « aucun code », sans erreur | FR-ARCH-14 |

Une entrée invalide est refusée avant toute analyse, avec l'une des raisons suivantes (FR-DEC-04) :

| Raison | Cas |
|---|---|
| `not hexadecimal: '<caractère>' at position <n>` | caractère non hexadécimal, blanc interne compris |
| `odd number of hex digits (<n>): the last byte is incomplete` | nombre impair de chiffres |
| `expected a hex string, got <type>` | entrée qui n'est ni une chaîne ni une suite d'octets (interface Python) |

## 2. Interface Python

**IF-FMT-03** — fonctions publiques et objets résultat de l'interface de programmation Python (flux IF-FLX-03 et IF-FLX-19 ; architecture §8).

| Capacité | Fonction | Entrées | Retour | Exigence |
|---|---|---|---|---|
| Décompilation d'un bytecode | `decompile_bytecode()` | bytecode (IF-FMT-02) ; préfixe de nom de fonction optionnel ; paramètre nommé optionnel `time_budget`, en secondes | résultat de décompilation | FR-ARCH-62 |
| Décompilation d'une adresse | `decompile_address()` | adresse (IF-FMT-02) ; mêmes paramètres optionnels | résultat de décompilation | FR-ARCH-62 |
| Génération Solidity | `generate_solidity()` | résultat de décompilation, ou son seul AST JSON en mode dégradé ; paramètres nommés `verify`, `target_solc`, `idiom_level`, `budget`, `allow_solc_download`, `contract_name` | résultat de génération | FR-ARCH-66, FR-SOL-05 |
| Validation | `validate()`, `validate_solidity()` | résultat de génération, ou texte source ; autorisation de téléchargement, délais, version préférée, chemin d'un compilateur imposé | résultat de validation | FR-ARCH-67 |
| Budget de la boucle de vérification | `SearchBudget` | `time_limit` (300 s par défaut, aucune limite si nul), `max_rounds` (20), `l4` (vrai, faux ou nul), `l4_max_size` (4096 octets), `verify` (budget du vérificateur) | valeur du paramètre `budget` de `generate_solidity()`, qui accepte aussi un budget du vérificateur ou un dictionnaire de ces champs | FR-ARCH-66, FR-SOL-71 |
| Vérification | `verify()` | bytecode runtime d'origine (octets ou hexadécimal), code Solidity, nom du contrat ; options de FR-ARCH-68 | rapport IF-FMT-14 | FR-ARCH-68 |
| Outillage de vérification | `available_backends()`, `installed_solcs()`, `find_solc()`, `compile_standard_json()` ; types `Budget`, `Settings`, `VerificationReport`, `LevelResult`, `FunctionReport`, `Verdict` | version visée et autorisation de téléchargement ; sources et réglages de compilation | liste des machines EVM disponibles ; dictionnaire version vers chemin des compilateurs installés ; chemin du compilateur d'une version ; sortie de la compilation en mémoire | FR-ARCH-68 |
| Slots de proxy | `detect_proxy_slots()` | lignes désassemblées (position, mnémonique, immédiat) | liste d'indices, au format de `proxy_hints` (IF-FMT-11) | FR-ARCH-69 |
| Base de signatures | `lookup_function()`, `lookup_error()`, `lookup_event()` | sélecteur de 4 octets ou topic0 de 32 octets : entier, chaîne hexadécimale ou, pour un topic0, suite d'octets | liste de candidats classés | FR-ARCH-74, FR-SIG-20 à FR-SIG-25 |
| Gestion de la base de signatures | `default_path()`, `ensure_built()`, `build()`, `SigDB`, `set_default()`, `function_selector()`, `event_topic()`, `canonical_type()`, `canonical_signature()` | emplacement, sources, signature canonique ou type | emplacement par défaut ; chemin de la base, construite seulement si elle n'est pas complète ; statistiques de construction ; base ouverte en lecture seule ; sélecteur ou topic0 ; forme canonique | FR-ARCH-73, FR-ARCH-74 |

Objet résultat de décompilation (FR-ARCH-63) :

| Champ | Type | Contenu |
|---|---|---|
| `text` | chaîne | pseudo-code (IF-FMT-10) |
| `asm` | liste de chaînes | désassemblage, une chaîne par instruction : `<position en hexadécimal>, <mnémonique>, <immédiat en hexadécimal>` (FR-DEC-11) |
| `json` | dictionnaire | AST (IF-FMT-11), garanti sérialisable en JSON, ou `{}` (FR-ARCH-64) |
| `proxy_hints` | liste de dictionnaires | indices de slots de proxy, mêmes objets que la clé homonyme de l'AST |
| `bytecode` | chaîne | code complet en hexadécimal sans préfixe, bloc de métadonnées compris |
| `metadata` | dictionnaire ou valeur nulle | métadonnées du compilateur, même objet que la clé homonyme de l'AST |
| `dispatcher` | dictionnaire ou valeur nulle | analyse du dispatch, même objet que la clé homonyme de l'AST |
| `functions` | dictionnaire | identifiant de chaque fonction décompilée vers son objet fonction en mémoire, qui porte sa trace exacte et sa payabilité |
| `time_budget` | objet ou valeur nulle | état du budget de temps global : durée en secondes, épuisement, identifiants des fonctions laissées de côté |

Objet résultat de génération (FR-ARCH-66, FR-SOL-08) ; il se convertit en JSON :

| Champ | Type | Contenu |
|---|---|---|
| `solidity` | chaîne | code généré (IF-FMT-13) |
| `confidence` | dictionnaire | identifiant de chaque fonction vers `high`, `medium`, `low` ou `none` |
| `warnings` | liste de chaînes | avertissements du générateur (FR-SOL-63) |
| `functions` | dictionnaire | table par fonction, au format de `solgen_functions` (IF-FMT-12) |
| `target_solc` | chaîne | version du compilateur visé |
| `verification` | rapport ou valeur nulle | rapport de vérification (IF-FMT-14), nul sans vérification possible |
| `storage_layout` | liste d'objets | variables d'état déclarées, dans l'ordre des emplacements : `name`, `slot`, `offset`, `type`, `public`, `id`, `encoding`, `bytes` |

Le résultat porte aussi le nom du contrat, le compilateur d'origine et le niveau de réécriture demandé (FR-SOL-08).

Objet résultat de validation (FR-ARCH-67) :

| Champ | Type | Contenu |
|---|---|---|
| `status` | chaîne | `valid`, `invalid` ou `skipped` |
| `errors` | liste de chaînes | lignes d'erreur du compilateur (FR-SOL-56) |
| `warnings` | liste de chaînes | avertissements du compilateur et de la validation |
| `solc_version` | chaîne ou valeur nulle | version employée, si connue |
| `via_ir` | booléen | vrai lorsque seul le pipeline IR accepte le texte |
| `out_of_time` | booléen | vrai lorsque le délai total a coupé une exécution du compilateur ou n'en a pas laissé pour la seconde compilation |

Un candidat de signature décrit sa signature à la manière d'une entrée d'ABI : nature, nom, paramètres (nom, type canonique, composants d'un tuple, drapeau `indexed` d'un événement), types de retour et mutabilité d'une fonction (valeur absente si inconnus), drapeau `anonymous` d'un événement, clé `selector` sur 8 chiffres hexadécimaux ou `topic0` sur 64 ; il porte en outre sa signature canonique, la liste de ses sources et les marques « noms génériques », « non typée » et « bibliothèque » (FR-SIG-25).

Erreurs et contraintes d'appel :

| Situation | Effet | Exigence |
|---|---|---|
| Entrée invalide | erreur dédiée, sous-classe de l'erreur de valeur standard | FR-ARCH-70 |
| Budget de temps global refusé (zéro, négatif, infini, non numérique, booléen) | erreur de valeur, levée avant la découverte des fonctions | FR-ARCH-78 |
| Niveau de réécriture inconnu, version visée qui n'est pas `X.Y.Z`, nom de contrat refusé par le compilateur | erreur de valeur | FR-ARCH-66 |
| Adresse invalide, erreur du nœud Ethereum | exception propagée sans reprise | FR-ARCH-44 |
| Compilateur introuvable, code refusé par le compilateur, machine EVM indisponible | erreurs dédiées de l'outillage de vérification : `SolcNotFound`, `CompilationError`, `BackendUnavailable` | FR-ARCH-68 |
| Échec d'une fonction, fonction laissée de côté par le budget global | retour normal ; fonction listée dans `problems` de l'AST | FR-ARCH-70 |
| Appel hors du fil d'exécution principal | aucune exception, mais toutes les fonctions aboutissent parmi les échecs | FR-ARCH-71 |

*Note contextuelle : des appels successifs dans un même processus partagent des caches et l'ensemble des emplacements de stockage déjà nommés, ce qui peut influer sur le nommage des décompilations suivantes ; un appelant qui exige des résultats strictement indépendants lance un processus par décompilation (architecture §6, FR-ARCH-40).*

## 3. Données lues

### 3.1 Nœud Ethereum

**IF-FMT-04** — échange avec le nœud Ethereum en mode adresse, seul échange réseau du système hors téléchargement autorisé d'un compilateur (flux IF-FLX-04).

| Élément | Contenu | Exigence |
|---|---|---|
| Point d'accès | celui de `WEB3_PROVIDER_URI` (schéma `http`/`https`, `ws`/`wss`, ou `file` pour une socket IPC), puis les points d'accès locaux par défaut (socket IPC, HTTP, WebSocket) ; le premier joignable est retenu | FR-INT-04 |
| Requête | méthode JSON-RPC standard de lecture du code d'un compte, pour l'adresse au format checksum et le bloc le plus récent | FR-INT-02, FR-INT-03, FR-INT-06 |
| Réponse | bytecode runtime en hexadécimal, décompilé comme un bytecode fourni directement ; un compte sans code donne le résultat « aucun code » | FR-INT-03, FR-INT-06 |
| Erreurs | propagées à l'appelant sans transformation, sans reprise ni délai propre | FR-INT-05 |

### 3.2 Données de signatures

**IF-FMT-05** — les trois fichiers de signatures livrés dans le paquet, et le fichier que l'outil de régénération écrit (flux IF-FLX-05 et IF-FLX-21 ; paramétrage §1 à §4).

| Fichier | Conteneur | Clé d'une entrée | Natures | Exigence |
|---|---|---|---|---|
| `local_sigs.json` (signatures locales) | un unique objet JSON, sélecteur vers entrée | sélecteur de fonction | fonctions seulement | FR-PARAM-04 à FR-PARAM-08 |
| `extra_sigs.json` (signatures organisées) | un unique objet JSON dont la clé `abi` est une liste d'entrées d'ABI ; les clés `format` et `description` sont libres | aucune : chaque entrée est rangée sous le haché de sa propre signature | `function`, `event`, `error` | FR-PARAM-09 à FR-PARAM-12 |
| `abi_dump.xz` (dump compressé) | archive xz de JSON Lines en UTF-8, un objet par ligne portant `selector` et `abi` | `selector`, clé de 4 octets ; pour un événement, les 4 premiers octets de son topic0 | `function`, `event`, `error`, ou signature non typée | FR-PARAM-13 à FR-PARAM-19 |

Une clé est un entier hexadécimal d'au plus 4 octets, préfixe `0x` facultatif et casse indifférente ; la forme recommandée est `0x` suivi de 8 chiffres minuscules (FR-PARAM-01). La signature canonique s'écrit `nom(t1,t2,…)`, sans espaces ni noms de paramètres, les alias de types étant remplacés par leur forme canonique (FR-PARAM-02). Champs d'une entrée (FR-PARAM-03, FR-PARAM-10, FR-PARAM-11, FR-PARAM-14, FR-PARAM-15) :

| Champ | Type | Obligatoire | Rôle |
|---|---|---|---|
| `name` | chaîne, identifiant | oui | nom de la fonction, de l'événement ou de l'erreur |
| `inputs` | liste de paramètres | non — absente : aucun paramètre | paramètres |
| `inputs[].type` | chaîne | oui | type du paramètre (FR-PARAM-02) |
| `inputs[].name` | chaîne | non — peut être vide | nom du paramètre |
| `inputs[].components` | liste de paramètres | pour un type `tuple` | composants du tuple |
| `inputs[].indexed` | booléen | non — absent : non indexé | paramètre indexé d'un événement |
| `type` | `function`, `event` ou `error` | oui dans `extra_sigs.json` ; dans le dump, absente ou autre : signature non typée ; sans objet dans `local_sigs.json` | nature de l'entrée |
| `outputs` | liste de paramètres | non — absente : types de retour et mutabilité inconnus | types de retour d'une fonction |
| `stateMutability` | `pure`, `view`, `nonpayable` ou `payable` | non — à défaut, anciens drapeaux `constant` et `payable` | mutabilité d'une fonction |
| `anonymous` | booléen | non | événement anonyme |

Les autres champs (`internalType`, `gas`…) sont ignorés. Forme d'une entrée du fichier de signatures locales (FR-PARAM-04) :

```json
{
  "<sélecteur>": {
    "name": "<nom>",
    "inputs": [{"type": "<type>", "name": "<nom du paramètre>"}]
  }
}
```

Le fichier écrit par l'outil de régénération est trié par clé à tous les niveaux, indenté de deux espaces, encodé en UTF-8 avec les caractères non ASCII échappés, et sans saut de ligne final ; ses clés ont la forme `0x` suivie de 8 chiffres minuscules et ses paramètres sans nom s'appellent `param<k>` (FR-PARAM-06, FR-SIG-41). L'outil remplace entièrement le contenu antérieur et termine par le message `wrote <fichier> with <N> signatures (<C> conflicts skipped)` sur la sortie standard ; un répertoire inexistant y produit `warning: <répertoire> does not exist, skipping` (FR-SIG-38, FR-SIG-44, FR-SIG-45). Sans répertoire à parcourir, la sortie standard ne porte que le message d'aide de IF-FMT-01, qui commence par `SCOBELIX_ABI_ROOTS is not set - nothing to scan.` (texte constaté dans le code), et aucun fichier n'est écrit (FR-SIG-36).

*Note contextuelle : un fichier de signatures locales ou organisées qui n'est pas un JSON valide, comme une archive de dump tronquée, rend la base de signatures indisponible pour toutes les sources, et non pour ce seul fichier (paramétrage §2 à §4, FR-PARAM-07, FR-PARAM-09, FR-PARAM-19).*

*Note contextuelle : l'outil de régénération calcule le sélecteur sur les types tels qu'écrits, sans les canonicaliser : une fonction écrite avec `uint` reçoit une clé qui n'est pas le sélecteur de sa signature canonique, et son entrée est rejetée à la construction de la base (paramétrage §5, FR-PARAM-26). Un parcours dont aucun répertoire n'existe écrit un fichier vide, qui remplace le fichier livré lorsque `SCOBELIX_SIGS_OUT` n'est pas définie (résolution des signatures §5).*

### 3.3 Base de signatures

**IF-FMT-06** — fichier de la base de signatures (flux IF-FLX-06 et IF-FLX-20).

| Élément | Contenu | Exigence |
|---|---|---|
| Nom | `sigdb-<schéma>-<empreinte>.sqlite` ; schéma actuel 2 ; empreinte de 16 chiffres hexadécimaux, issue de la version de schéma et du contenu de chaque source | FR-SIG-09 |
| Emplacement | fichier de `SCOBELIX_SIGDB` lorsqu'elle est définie, seul emplacement alors essayé, sans repli ; sinon répertoire de cache utilisateur de l'application `scobelix` (sous Linux `~/.cache/scobelix`, ou le sous-répertoire `scobelix` de `XDG_CACHE_HOME`) et, à défaut de cache utilisable, répertoire privé `scobelix-<uid>` du répertoire temporaire, droits 0700 | FR-INT-13, FR-INT-14, FR-SIG-14, FR-SIG-16 |
| Nature | base SQLite dont la table de métadonnées `meta` indique `schema` = `2` et `complete` = `1`, et enregistre l'empreinte des données, la date de construction et les statistiques de construction | FR-PARAM-28, FR-SIG-12 |
| Espaces de noms | fonctions, signatures non typées comprises (clé de 4 octets) ; événements (topic0 complet de 32 octets) ; erreurs (clé de 4 octets) | FR-SIG-04 |
| Fichiers voisins | verrou exclusif `<nom>.lock` ; fichier temporaire renommé atomiquement à la place de la base | FR-SIG-11 |
| Ouverture | lecture seule et immuable, sans verrou ni journal ; plusieurs processus la lisent simultanément | FR-SIG-13 |

Un fichier désigné par `SCOBELIX_SIGDB` qui n'est pas une base de signatures (fichier de données, base SQLite d'un autre programme, base illisible, répertoire) n'est jamais remplacé ni modifié : la base est alors indisponible et la décompilation se poursuit sans noms (FR-PARAM-29, FR-SIG-15, FR-SIG-19).

### 3.4 Fichiers ABI de l'outil de régénération

**IF-FMT-07** — fichiers JSON lus par l'outil de régénération (flux IF-FLX-07 ; paramétrage §5). Leur nom commence par `abi` et se termine par `.json` ; ils sont lus en UTF-8, à toute profondeur sous les répertoires désignés (FR-PARAM-20, FR-PARAM-21).

| Forme du contenu | Lecture | Exigence |
|---|---|---|
| (a) liste d'entrées ABI | entrées de type `function` pourvues d'un nom non vide | FR-PARAM-22, FR-PARAM-23 |
| (b) objet dont la clé `abi` est une liste d'entrées ABI | comme (a) | FR-PARAM-22, FR-PARAM-23 |
| (c) objet dont la clé `result` est un objet dont la clé `abi` est une liste d'entrées ABI | comme (a) | FR-PARAM-22, FR-PARAM-23 |
| (d) tout autre objet JSON | chaînes de caractères analysées comme du texte, à toute profondeur : `function <nom>(<paramètres>)`, `<nom>(<paramètres>)` ou `<type>:<nom>` | FR-PARAM-22, FR-PARAM-27 |

Chaque paramètre porte un `type` et, pour un tuple, la liste `components` ; les types acceptés sont ceux de FR-PARAM-24, et une fonction dont un paramètre a un type non accepté est ignorée entièrement (FR-PARAM-25). Tout fichier, entrée ou signature non conforme est ignoré sans message (FR-SIG-40).

*Note contextuelle : une réponse d'explorateur de blocs dont la clé `result` contient l'ABI sous forme de chaîne JSON relève de la forme (d) et ne produit en pratique aucune signature ; elle doit être convertie dans l'une des formes (a) à (c) (paramétrage §5).*

### 3.5 Compilateur Solidity

**IF-FMT-08** — ce que le système attend du binaire `solc`, lancé comme processus fils (flux IF-FLX-08 ; intégration §2.1).

| Invocation | Entrée | Sortie attendue | Usage | Exigence |
|---|---|---|---|---|
| `--version` | — | sortie contenant `Version: X.Y.Z`, sans suffixe de préversion | identification de chaque candidat, jamais d'après son nom | FR-INT-07, FR-INT-08 |
| `--standard-json` | document JSON sur l'entrée standard | résultat JSON sur la sortie standard | génération et vérification, qui compilent en mémoire | FR-INT-07, FR-INT-18 |
| `--bin <fichier>` | fichier `Decompiled.sol` d'un répertoire temporaire | code de sortie non nul en cas d'échec ; diagnostics sur la sortie d'erreur, lignes commençant par `Error` ou `Warning` | validation | FR-INT-07, FR-SOL-53, FR-SOL-56 |
| `--via-ir --optimize --bin <fichier>` | même fichier ; version au moins 0.8.13 | comme `--bin` | seconde compilation lorsque la première signale « Stack too deep » | FR-INT-07, FR-SOL-54 |

Les compilateurs installés sont recherchés dans l'ordre de FR-INT-08 (`SCOBELIX_SOLC_DIR`, cache de l'application, répertoires des gestionnaires de versions usuels, `PATH`) ; un script n'est jamais retenu. La version employée est choisie selon FR-INT-09 ; faute de compilateur, l'étape est déclarée impossible (validation `skipped`, niveau L0 `skipped`). Chaque exécution de la validation est bornée à 30 secondes par défaut (FR-SOL-53).

### 3.6 Binaires officiels du compilateur

**IF-FMT-09** — échanges HTTPS avec `https://binaries.soliditylang.org`, sur autorisation seulement (flux IF-FLX-09 ; intégration §2.1, FR-INT-10).

| Échange | Requête | Donnée lue |
|---|---|---|
| Liste des versions | `list.json` du répertoire de la plateforme courante : `linux-amd64`, `macosx-amd64` ou `windows-amd64` | nom du binaire de la version demandée et son empreinte SHA-256 |
| Binaire | binaire de la version, dans le même répertoire | fichier dont l'empreinte SHA-256 est contrôlée contre la liste, puis la version annoncée contre la version demandée |

Le binaire n'est installé qu'après ces deux contrôles, par un renommage atomique, sous le nom `solc-<version>` dans `SCOBELIX_SOLC_DIR` ou, à défaut, dans le répertoire `solc` du répertoire de cache utilisateur. Les requêtes portent un en-tête `User-Agent` propre au système.

## 4. Sorties de la décompilation

### 4.1 Pseudo-code texte

**IF-FMT-10** — texte dans le style de l'outil amont (flux IF-FLX-11 ; sorties §2). Sa syntaxe détaillée — instructions (sorties §2.3, FR-SOR-14 à FR-SOR-25) et expressions (sorties §2.4, FR-SOR-26 à FR-SOR-33) — n'est pas reprise ici ; seule son organisation l'est.

| Bloc, dans l'ordre | Forme | Présence | Exigence |
|---|---|---|---|
| En-tête | ligne `# Palkeoramix decompiler. `, espace final compris | toujours, sauf code vide | FR-SOR-03 |
| Slots de proxy | bloc de commentaires `Detected known proxy storage slot(s):`, une ligne par indice | au moins un slot reconnu | FR-SOR-04 |
| Échecs | bloc de commentaires `I failed with these: `, une ligne par fonction en échec | au moins un échec | FR-SOR-05 |
| Constantes | une ligne `const <nom> = <valeur>` par constante | s'il y en a | FR-SOR-06 |
| Stockage | ligne `def storage:`, puis une ligne `<nom> is <type> at storage <emplacement>` par définition | au moins une définition | FR-SOR-07 |
| Getters, puis fonctions régulières | en-tête `def <nom>[ payable]: <commentaire>`, corps indenté de deux espaces puis de quatre par niveau ; séparateur `Regular functions` entre les deux groupes | selon le contrat | FR-SOR-06, FR-SOR-08, FR-SOR-11, FR-SOR-12 |
| Marque de limite de temps | ligne `# (simplification stopped at its time limit: exact, not fully simplified)` avant la fonction régulière concernée | simplification arrêtée | FR-SOR-09 |
| Code vide | seule ligne `# No code found for this contract.`, sans en-tête | bytecode vide ou réduit à ses métadonnées | FR-SOR-10 |

Le nom d'une fonction est `nom(type nom, …)`, `_fallback(?)` pour la fonction de repli ou `_receive(?)` pour la fonction de réception ; un sélecteur sans signature connue donne `unknown` suivi de ses huit chiffres hexadécimaux, complété des paramètres inférés (FR-SOR-11, FR-SIG-26 à FR-SIG-28).

Le texte contient toujours des séquences d'échappement ANSI de couleur, qu'il soit destiné à un terminal ou non ; un consommateur qui veut un texte brut les retire (FR-SOR-34).

*Note contextuelle : l'en-tête hérité ne porte pas le nom du système (architecture §1, FR-ARCH-05). Le pseudo-code est une interprétation : des heuristiques de lisibilité non signalées s'y appliquent (pipeline de décompilation §9.1, FR-DEC-91). Une règle héritée affiche un multiple de 86 400 sous la forme `<n> * 24 * 3600` où n est un nombre d'heures, soit 24 fois la valeur réelle ; l'AST JSON conserve la valeur exacte (sorties §2.4, FR-SOR-32).*

### 4.2 AST JSON

**IF-FMT-11** — objet JSON à six clés, dans l'ordre du tableau (flux IF-FLX-12 ; sorties §3, FR-SOR-35). Avec `--json`, il est imprimé indenté de deux espaces, les caractères non ASCII échappés, suivi d'un saut de ligne (FR-SOR-45). Il vaut l'objet vide `{}`, sans aucune clé, pour un bytecode vide et en cas d'échec de sérialisation (FR-SOR-44).

| Clé | Type | Contenu | Exigence |
|---|---|---|---|
| `problems` | objet | identifiant de chaque fonction en échec vers son nom affiché ; vide en l'absence d'échec | FR-SOR-36 |
| `stor_defs` | liste | définitions de stockage, quadruplets `["def", <nom>, <emplacement>, <type>]` | FR-SOR-37 |
| `functions` | liste d'objets | une entrée par fonction décompilée avec succès | FR-SOR-38 |
| `proxy_hints` | liste d'objets | indices de slots de proxy reconnus | FR-SOR-41 |
| `metadata` | objet ou `null` | métadonnées du compilateur | FR-SOR-42 |
| `dispatcher` | objet | analyse du dispatch | FR-SOR-43 |

L'identifiant d'une fonction est `_fallback`, `_receive`, ou un sélecteur écrit `0x` suivi de huit chiffres hexadécimaux en minuscules (FR-SOR-36).

Dans `stor_defs`, l'emplacement est un entier et le type l'une des formes `["mapping", T]`, `["array", T]` ou `["mask", <taille>, <décalage>]`, T étant une taille en bits, la chaîne `"struct"` ou `["struct", <N>]`.

*Note contextuelle : `stor_defs` est une liste, vide si aucun stockage n'est accédé, mais vaut l'objet vide `{}` lorsque la reconstruction du stockage a échoué : un consommateur doit accepter les deux types (sorties §3, FR-SOR-37).*

Entrée de `functions`, clés dans cet ordre (FR-SOR-38 à FR-SOR-40) :

| Clé | Type | Contenu |
|---|---|---|
| `hash` | chaîne | identifiant de la fonction |
| `name` | chaîne | nom affiché |
| `color_name` | chaîne | nom avec les noms de paramètres colorés |
| `abi_name` | chaîne | `nom(type,type)`, `_fallback(?)` ou `_receive(?)` |
| `length` | couple d'entiers | `[nombre de lignes, nombre de caractères]` du texte de la fonction, séquences de couleur comprises |
| `getter` | expression ou `null` | expression lue par le getter |
| `const` | instruction ou `null` | instruction de retour de la constante |
| `payable` | booléen | la fonction accepte une valeur |
| `print` | chaîne | texte de la fonction tel qu'affiché, avec couleurs |
| `trace` | liste | trace arborescente non pliée de la vue d'affichage |
| `params` | objet | décalage du paramètre, en chaîne décimale (`"4"`, `"36"`), vers le couple `[<type>, <nom>]` |
| `time_limited` | `true` | présente seulement lorsque la simplification a été arrêtée par sa limite de temps |

La clé `trace` emploie le vocabulaire de la représentation intermédiaire — instructions `if`, `while`, `continue`, `require`, `setvar`, `setmem`, `store`, `log`, `call`, `return`, `revert`, `undefined`…, expressions `mask_shl`, `stor`, `cd`, `mem`, `param`… — défini par le pipeline de décompilation §11 (FR-DEC-100 à FR-DEC-107). À la sérialisation, les n-uplets deviennent des listes, `None` la valeur `null`, et tout objet non natif sa représentation textuelle (FR-SOR-39, FR-DEC-108).

*Note contextuelle : `trace` ne doit pas être prise pour la sémantique exacte de la fonction : c'est la trace d'affichage, à laquelle s'appliquent les heuristiques de lisibilité ; la trace exacte n'est exposée que par les fonctions en mémoire de l'interface Python (sorties §3, FR-SOR-39).*

*Note contextuelle : l'AST écrit ses entiers en décimal, sans limite de longueur ; une copie de code d'environ 1 786 octets ou plus y devient un entier de plus de 4 300 chiffres, que les interpréteurs Python récents refusent par défaut de convertir. Un consommateur écrit en Python doit relever cette limite, ou lire ces nombres sous une autre forme, pour analyser IF-FMT-11 comme IF-FMT-12 (sorties §4).*

Entrée de `proxy_hints` (FR-SOR-41) :

| Clé | Type | Contenu |
|---|---|---|
| `line` | entier | position de l'instruction |
| `slot` | chaîne | constante en hexadécimal minuscule, préfixée `0x` |
| `name` | chaîne | nom du slot (`eip1967.proxy.implementation`, `eip1967.proxy.admin`, `eip1967.proxy.beacon`, `PROXIABLE`) |
| `description` | chaîne | description du slot (FR-STOR-38) |

Objet `metadata`, clés dans cet ordre (FR-SOR-42) :

| Clé | Type | Contenu |
|---|---|---|
| `compiler` | chaîne | `solc` ou `vyper` |
| `version` | chaîne ou `null` | version exacte `X.Y.Z` lorsque le bloc l'indique |
| `version_range` | couple ou `null` | `[minimum, maximum]` lorsque seule une plage peut être déduite |
| `prerelease` | chaîne ou `null` | texte complet d'une version de préversion |
| `hash_kind` | chaîne ou `null` | `ipfs`, `bzzr0` ou `bzzr1` |
| `hash` | chaîne ou `null` | haché en hexadécimal |
| `experimental` | booléen | drapeau `experimental` du bloc de métadonnées |
| `offset`, `length` | entiers | position et taille en octets du bloc dans le bytecode |
| `raw` | objet | contenu décodé du bloc, les chaînes d'octets en hexadécimal |

Objet `dispatcher`, clés dans cet ordre (FR-SOR-43) :

| Clé | Type | Contenu |
|---|---|---|
| `selectors` | liste d'objets | par sélecteur : `selector`, `function`, `target`, `callvalue_hoisted` |
| `fallback` | objet | `function`, `target`, `kind` (`nomatch`, `short`, `empty` ou `whole_code`), `present`, `default_revert`, `consistent` |
| `receive` | objet ou `null` | `function`, `target`, `kind` |
| `callvalue_hoisted` | booléen | test de la valeur transférée remonté au-dessus du dispatcher pour tous les points d'entrée par sélecteur (FR-DEC-20) |
| `regular` | booléen | faux lorsqu'une sortie a dû commencer à une condition ou à une instruction que le dispatcher ne reconnaît pas (FR-DEC-15) |
| `exits` | liste d'objets | sorties du dispatcher : `kind`, `target`, `function` |
| `guard_reverts` | entier | compteur de l'analyse, dont la spécification ne précise pas le sens |
| `duplicates` | liste d'objets | sélecteurs atteints avec une autre cible : `selector`, `target`, `ignored_target` |

Un code sans dispatch de sélecteurs donne une liste `selectors` vide et une fonction de repli de genre `whole_code` à la position 0.

### 4.3 Payload JSON combiné

**IF-FMT-12** — unique objet JSON imprimé par entrée sur une seule ligne, sans indentation, séparateurs `, ` et `: `, caractères non ASCII et séquences de couleur échappés, suivi d'un unique saut de ligne (flux IF-FLX-13 ; sorties §4, FR-SOR-46). C'est le contrat d'intégration générique du système (FR-SOR-51). Les clés apparaissent dans l'ordre du tableau.

| Clé | Type | Présence | Contenu | Exigence |
|---|---|---|---|---|
| `text` | chaîne | toujours | pseudo-code (IF-FMT-10), couleurs comprises | FR-SOR-47 |
| `json` | objet | toujours | AST (IF-FMT-11), éventuellement `{}` | FR-SOR-47 |
| `solidity` | chaîne | avec `--solidity` | code généré (IF-FMT-13) ; chaîne vide lorsque la génération a échoué | FR-SOR-48, FR-SOR-64 |
| `solgen_confidence` | objet | avec `--solidity` | identifiant de chaque fonction vers `high`, `medium`, `low` ou `none` | FR-SOR-48 |
| `solgen_warnings` | liste de chaînes | avec `--solidity` | avertissements du générateur | FR-SOR-48 |
| `solgen_functions` | objet | avec `--solidity` | table par fonction, ci-dessous | FR-SOR-49 |
| `solgen_verification` | objet | avec `--solidity --verify` | rapport de vérification (IF-FMT-14) complété de la clé `search` | FR-SOR-50 |
| `solgen_validation` | objet | avec `--solidity --validate-solidity` | trois clés : `status` (`valid`, `invalid` ou `skipped`), `errors`, `warnings` | FR-SOR-48 |
| `solgen_error` | chaîne | seulement après un échec de la génération ou de la validation | message de l'échec, ci-dessous | FR-SOR-64 |
| `time_budget` | objet | seulement sous un budget de temps global | état du budget, ci-dessous | FR-SOR-65 |

Entrée de `solgen_functions`, par identifiant de fonction — `0x` suivi du sélecteur, `_fallback` ou `_receive` (FR-SOR-49 ; signification dans génération Solidity §1, FR-SOL-08) :

| Champ | Contenu |
|---|---|
| `name`, `signature`, `selector`, `kind` | nom et signature déclarés (nuls pour une fonction routée, le repli et la réception) ; sélecteur `0x…` (nul pour le repli et la réception) ; genre `function`, `fallback` ou `receive` |
| `routed`, `payable`, `mutability` | fonction routée, acceptation de valeur, mutabilité déclarée |
| `tier`, `passes`, `disabled_passes` | niveau `exact`, `idiomatic` ou `partial` ; réécritures appliquées ; réécritures retirées par la vérification |
| `verdict`, `calls`, `coverage` | `unverified` ou un verdict de IF-FMT-14 ; nombre d'appels comparés et couverture obtenue (0 et nul sans vérification) |
| `flags`, `guards` | indicateurs de la fonction ; ceux pour lesquels les gardes statiques l'ont laissée exacte (FR-SOL-60) |
| `folded` | déclaration dont l'accesseur généré remplace la fonction, nul sinon |
| `abi`, `arith`, `loops`, `naming`, `modifiers` | constats des réécritures correspondantes, nuls lorsqu'elles n'ont rien fait |
| `confidence` | `high`, `medium`, `low` ou `none` (FR-SOL-62) |
| `counterexample`, `reason` | présents seulement lorsque la vérification a trouvé une différence, ou a donné une raison |

`flags` et `guards` sont des listes de chaînes. Les indicateurs qui gardent la fonction exacte, et peuvent donc figurer dans `guards`, sont `problem`, `unstructured`, `loop_exit_unstructured`, `wide_int`, `code_unknown`, `json_trace`, `json_storage_ambiguous` et `engine:*` ; les autres indicateurs sont `label_lowered`, `arr_expanded`, `codecopy_blob`, `signature_rejected`, `signature_name_reserved`, `dispatcher_inconsistent`, `dispatcher_duplicate`, `abi:*`, `anonymous_event_form` et `time_limited` (FR-SOL-60). Une fonction sur laquelle le décompilateur a échoué, écrite comme une fonction qui rejette, porte `problem` et `unstructured` (FR-SOL-21).

`solgen_warnings` reprend les avertissements du générateur dans l'ordre de FR-SOL-63. Plusieurs ont une forme fixe, dont `<n> function(s) kept in exact form by the static guards (risk flags): <clés>` (FR-SOL-60), `the decompiler failed on <n> function(s), written as stubs that revert: <clés>` (FR-SOL-21) et ceux de la vérification, qui commencent par `verification` (FR-SOL-66 à FR-SOL-71) ; toute liste de clés y est limitée à ses huit premiers éléments, suivis de `, ...` lorsqu'il y en a d'autres (FR-SOL-63).

Échec de la génération (FR-SOR-64) : le jeu de clés demandé reste présent, vide — `solidity` vaut la chaîne vide, `solgen_confidence` et `solgen_functions` l'objet vide, `solgen_warnings` la liste réduite au message — et `solgen_error` porte ce message :

| Cause | Valeur de `solgen_error` |
|---|---|
| Exception de la génération, vérification comprise, ou de la validation | `<type de l'exception>: <texte de l'exception>` |
| Génération sautée par le budget de temps global | `time budget exhausted before the Solidity generation` |
| Génération interrompue par le budget de temps global | `Solidity generation interrupted by the time budget` |

Objets de repli publiés dans ce cas, et rapport publié lorsqu'aucune vérification n'a pu s'établir (FR-SOR-50, FR-SOR-64) :

```json
{
  "solgen_verification": {"passed": false, "levels": {}, "summary": {}, "functions": {}, "warnings": ["<message>"]},
  "solgen_validation": {"status": "skipped", "errors": [], "warnings": ["<message>"]}
}
```

Une exception de la seule validation conserve le code généré et les autres clés. Une validation que le budget global n'a pas laissé lancer ne produit pas de `solgen_error` : son statut `skipped` et son avertissement `time budget exhausted before the Solidity validation` suffisent.

Objet `time_budget` (FR-SOR-65) :

| Clé | Type | Contenu |
|---|---|---|
| `seconds` | nombre décimal | budget, en secondes (par exemple `240.0`) |
| `exhausted` | booléen | vrai lorsque le budget s'est épuisé avant la fin du travail ou en a écourté une étape |
| `skipped` | liste de chaînes | identifiants des fonctions laissées de côté, au format des clés de `problems`, dans l'ordre où la décompilation les a atteintes |

Le payload combiné est la seule sortie qui expose l'état du budget ; les fonctions laissées de côté figurent aussi dans `problems`.

*Note contextuelle : les identifiants du repli et de la réception diffèrent d'une table à l'autre : `_fallback` et `_receive` dans l'AST, `solgen_confidence`, `solgen_functions` et `time_budget`, mais `fallback` et `receive` dans la table `functions` du rapport de vérification (sorties §4 et §6, FR-SOR-49 et FR-SOR-56).*

## 5. Reconstruction Solidity et vérification

### 5.1 Code Solidity

**IF-FMT-13** — texte source Solidity 0.8 : un contrat, précédé le cas échéant des interfaces des appels réécrits (flux IF-FLX-14 ; génération Solidity §2, FR-SOL-12). La traduction de chaque construction est spécifiée par la génération Solidity §3 et §4 ; seuls les éléments qu'un consommateur peut lire mécaniquement sont repris ici.

| Élément | Forme | Exigence |
|---|---|---|
| Première ligne | `// SPDX-License-Identifier: UNLICENSED` | FR-SOL-10 |
| Commentaire d'en-tête | `// Reconstructed from runtime bytecode by Scobelix (solgen v2).`, puis les lignes `original compiler`, `target compiler`, `idiom level`, `entry points`, `not decompiled` le cas échéant, et `verification` ou le résumé de la vérification ; légende des étiquettes | FR-SOL-11, FR-SOL-72 |
| Directives | `pragma solidity ^<V>;`, V au moins 0.8.2 ; `pragma abicoder v1;` lorsque le décodeur d'origine est jugé v1 | FR-SOL-10 |
| Contrat | ligne `/// @custom:scobelix reconstructed tier=<niveau demandé>`, puis `contract <nom> {` ; nom `Decompiled` par défaut | FR-SOL-12, FR-SOL-05 |
| Point d'entrée nommé | fonction externe portant le nom et les types de la signature retenue | FR-SOL-13 |
| Point d'entrée routé | fonction privée `_fn_<sélecteur>`, appelée par la fonction de repli après un test de `msg.sig` | FR-SOL-16, FR-SOL-17 |
| Point d'entrée replié en accesseur | déclaration `<type> public <nom>` ou `<type> public constant <nom> = <valeur>;`, sans fonction ni étiquettes ; signalé par le champ `folded` de `solgen_functions` (IF-FMT-12) | FR-SOL-43 |
| Étiquettes par point d'entrée écrit | `/// @notice selector 0x<sélecteur> (<signature>)`, puis `/// @custom:scobelix tier=<niveau> verdict=<verdict>` suivi des listes facultatives `passes=`, `off=`, `flags=`, `guards=` | FR-SOL-19 |
| Construction non traduite, fonction en échec | `revert("scobelix: unsupported construct");` précédé d'un commentaire `// scobelix: not translated (…)` | FR-SOL-06, FR-SOL-21 |

Avec `--solidity` sans `--combined-json`, la commande imprime ce texte, qui se termine déjà par un saut de ligne, suivi d'un saut de ligne supplémentaire ; rien n'est imprimé lorsque la génération échoue (FR-SOR-52).

Valeurs énumérées portées par le texte et par les tables : niveau d'une fonction `exact`, `idiomatic` ou `partial` (FR-SOL-59) ; confiance `high`, `medium`, `low` ou `none` (FR-SOL-62) ; verdict `unverified` ou l'un de ceux de IF-FMT-14 ; indicateurs et gardes de FR-SOL-60.

*Note contextuelle : sans version demandée, la version visée dépend des compilateurs installés sur la machine et de l'autorisation de téléchargement : pour une même entrée, le texte peut différer d'un environnement à l'autre (génération Solidity §2, FR-SOL-09, FR-SOL-64). Le statut `valid` de la validation atteste seulement que le code compile, jamais qu'il se comporte comme le bytecode d'origine (FR-SOL-58).*

### 5.2 Rapport de vérification

**IF-FMT-14** — objet JSON comparant un code Solidity au bytecode runtime d'origine (flux IF-FLX-15 ; sorties §6). Les clés apparaissent dans l'ordre du tableau (FR-SOR-55).

| Clé | Type | Contenu |
|---|---|---|
| `passed` | booléen | vrai lorsque tous les niveaux exécutés ont réussi et qu'au moins un a réussi ; `L4` n'est pas pris en compte dans le rapport produit par la génération |
| `levels` | objet | par niveau `L0` à `L4` : un objet portant au moins `status` et `reason` |
| `summary` | objet | nombre de fonctions par verdict, verdicts absents omis |
| `functions` | objet | par fonction : détail ci-dessous |
| `sequences` | objet | séquences d'appels exécutées |
| `original` | objet | `size` et `metadata` du bytecode d'origine |
| `candidate` | objet | contrat, compilateur et réglages du code compilé |
| `backend` | objet | `bulk`, `confirm` et liste `available` des machines EVM disponibles (IF-FLX-10) |
| `warnings` | liste de chaînes | avertissements du vérificateur |
| `elapsed` | nombre | durée, en secondes |
| `search` | objet | présente seulement dans le rapport produit par la génération : ce que la boucle de vérification a fait (FR-SOR-50, FR-SOL-73) |

| Niveau | Objet de la comparaison |
|---|---|
| `L0` | le texte compile |
| `L1` | même interface externe : sélecteurs, mutabilité, événements, erreurs |
| `L2` | même disposition du stockage |
| `L3` | comportement équivalent, observé par exécution différentielle fonction par fonction |
| `L4` | bytecode identique, métadonnées et immuables mis à part |

Le `status` d'un niveau vaut `pass`, `fail`, `inconclusive`, `skipped` ou `error` ; un niveau non demandé est `skipped` avec la raison `not requested` (FR-SOR-55). `L3` est `fail` lorsqu'au moins une fonction diverge sans explication par l'environnement, et `inconclusive` lorsque les seules différences tiennent à l'environnement ou que le budget de temps a manqué pour certaines fonctions (FR-SOR-57). Un bytecode identique (`L4`) est un bonus, dont l'absence n'est pas un échec (FR-SOL-70).

Entrée de `functions`, identifiée par `0x` suivi du sélecteur, `fallback` ou `receive` (FR-SOR-56) :

| Champ | Contenu |
|---|---|
| `key`, `signature`, `selector` | identifiant, signature et sélecteur de la fonction |
| `origin` | provenance de l'entrée |
| `abi` | statut d'interface : `MATCH`, `MISSING`, `EXTRA`, `ROUTED` ou `null` |
| `verdict`, `reason` | verdict ci-dessous et sa raison |
| `calls`, `original_success` | appels comparés ; appels acceptés par l'original |
| `divergences`, `sequence_divergences`, `env_divergences`, `gas_divergences` | décomptes des différences, par nature |
| `kinds` | natures des différences observées |
| `coverage`, `checked_bytes` | couverture obtenue ; octets contrôlés |
| `payable` | acceptation de valeur de chaque côté |
| `counterexample` | contre-exemple ci-dessous, ou `null` |
| `elapsed` | durée, en secondes |

| Verdict | Signification |
|---|---|
| `EQUIVALENT` | aucune différence, sur des appels dont certains ont été acceptés par l'original |
| `EQUIVALENT_REVERTS_ONLY` | aucune différence, mais l'original a rejeté tous les appels essayés |
| `DIVERGENT` | au moins une différence |
| `MISSING` | sélecteur de l'original absent du code comparé |
| `EXTRA` | sélecteur inconnu de l'original |
| `ROUTED` | fonction servie par la fonction de repli du code comparé, non exécutée |
| `INCONCLUSIVE` | différence que l'environnement peut expliquer ; raison commençant par `env:` (FR-SOR-57) |
| `SKIPPED` | comportement non vérifié |

Contre-exemple d'une fonction (FR-SOR-58) ; les données binaires y sont écrites en hexadécimal tronqué à 1 024 octets, et les listes bornées :

| Champ | Contenu |
|---|---|
| `kinds` | natures des différences |
| `label` | `per_call`, `sequence` ou `dirty_storage` |
| `backend` | machine EVM qui a montré la différence |
| `call` | `sender`, `via`, `value`, `calldata`, `mutation`, `reentry` |
| `prestate` | `storage`, `balances`, `mocks`, `block`, `stub_code_at_hardcoded_addresses` |
| `original`, `candidate` | pour chaque côté : `success`, `error`, `output`, `logs`, `storage_changes` et, le cas échéant, `calls`, `created`, `contract` |
| `sequence` | présente lorsque la différence n'apparaît qu'après une suite d'appels |

La clé `search` décrit la boucle de vérification : statut de chaque niveau, nombre de fonctions par verdict et par niveau de réécriture, nombre d'exécutions et maximum, textes compilés, durée et limite de temps, épuisement du budget et sa cause (`time`, `rounds`), exécution finale du texte entier ou non, points d'entrée réparés, divergents, non vérifiés, réécritures retirées par point d'entrée et pour tout le contrat, variables exclues, retraits L0, détail de L2 et de L4 (FR-SOL-73). Lorsqu'aucun rapport n'a pu être établi, le payload combiné publie l'objet de repli de IF-FMT-12, qui ne porte que `passed`, `levels`, `summary`, `functions` et `warnings`.

*Note contextuelle : la vérification observe le comportement sur les appels essayés, elle ne le prouve pas ; `EQUIVALENT_REVERTS_ONLY` ne couvre que les chemins de rejet (génération Solidity §7). Sans machine EVM ou sans compilateur, la génération avec vérification produit son code sans erreur, les fonctions étant écrites sous leur forme exacte et non vérifiées (intégration §2.2, FR-INT-12).*

### 5.3 Résumé de vérification et statut de validation

**IF-FMT-15** — lignes de commentaire écrites sur la sortie d'erreur par la commande avec `--solidity` sans `--combined-json` (flux IF-FLX-16 ; sorties §5, FR-SOR-53, FR-SOR-54).

| Ligne | Présence | Exigence |
|---|---|---|
| `# verification: L0=<statut>  L1=<statut>  L2=<statut>  L3=<statut>  L4=<statut>` | avec `--verify`, lorsqu'un rapport a été établi | FR-SOR-53 |
| `# verification: unavailable` | avec `--verify`, lorsqu'aucun rapport n'a pu être établi | FR-SOR-53 |
| `#   <ligne>` pour chaque autre ligne de synthèse de l'en-tête du code : `verdicts: …`, `tiers: …`, `loop: …` et, selon le cas, `L0:`, `L2:`, `backed off:`, `L4:`, la ligne de budget et la ligne `NOT EQUIVALENT: …` lorsque des points d'entrée diffèrent | avec `--verify`, lorsqu'un rapport a été établi | FR-SOR-53, FR-SOL-72 |
| `#   time: <secondes> s`, à une décimale | avec `--verify`, lorsqu'un rapport a été établi | FR-SOR-53 |
| `#   <avertissement>` pour chaque avertissement du générateur qui commence par `verification` | avec `--verify` | FR-SOR-53 |
| `# solc validation: <statut>` | avec `--validate-solidity`, après le résumé de vérification éventuel | FR-SOR-54 |
| `#   compiles with --via-ir --optimize only: the default pipeline of solc reports 'Stack too deep'` | code accepté par le seul pipeline IR du compilateur | FR-SOR-54 |
| `#   time budget exhausted before the Solidity validation` | validation que le budget de temps global n'a pas laissé lancer | FR-SOR-54 |
| `#   <erreur>` pour chaque erreur de compilation | code refusé par le compilateur | FR-SOR-54 |

Les avertissements du compilateur ne sont pas imprimés. Ces lignes ne sont jamais écrites sur la sortie standard, qui ne porte que le code généré.

## 6. Journaux, fichiers et paquet

### 6.1 Journalisation

**IF-FMT-16** — lignes de texte écrites sur la sortie d'erreur par la commande (flux IF-FLX-17 ; sorties §7). L'interface Python ne configure pas la journalisation : ses messages passent par la hiérarchie de journalisation standard de l'interpréteur (FR-ARCH-72).

Format d'une ligne, au niveau choisi par `-v` (FR-SOR-59) :

```
<AAAA-MM-JJ HH:MM:SS,mmm> <hôte> <composant>[<processus>] <NIVEAU> <message>
```

| Message | Niveau | Moment | Exigence |
|---|---|---|---|
| `Fetching code for <adresse>...` | INFO | mode adresse, avant IF-FLX-04 | FR-SOR-60 |
| `Running light execution to find functions.` | INFO | découverte des fonctions | FR-SOR-60 |
| `Decompiling <nom>...` | INFO | début de chaque fonction | FR-SOR-60 |
| ` -> Interpreting EVM on function...` puis ` -> Cleaning up AST, identifying loops...` | INFO | chaque fonction | FR-SOR-60 |
| `Functions decompilation finished, now doing post-processing.` | INFO | fin des fonctions | FR-SOR-60 |
| `the standard input is read as a bytecode of 20 bytes; to decompile the address <adresse>, pass it as the argument` | WARNING | entrée standard qui a la forme d'une adresse (texte constaté dans le code) | FR-ARCH-49 |
| `Building the signature database <chemin> (once)...` puis `signature database <chemin> built in <durée>s` | INFO | première construction de la base | FR-SIG-10 |
| `<nom>: not decompiled, the time budget (<budget> s) is exhausted` | WARNING | fonction laissée de côté par le budget global | FR-SOR-61 |
| `<nom>: simplification stopped at its time limit (…): the code is exact but not fully simplified` | WARNING | simplification arrêtée à sa limite de temps | FR-SOR-61, FR-DEC-77 |
| `signature database unavailable…` | WARNING | base de signatures indisponible | FR-SIG-17, FR-SIG-18 |
| `Problem with <nom>`, avec la trace de l'exception | ERROR | échec d'une fonction | FR-SOR-61 |
| `<message>: the text and the AST are printed without it` | WARNING | génération Solidity sautée ou interrompue par le budget de temps global, avec `--combined-json` | FR-SOR-61, FR-SOR-64 |
| `the time budget cannot bound the Solidity generation outside the main thread` | WARNING | génération Solidity sous un budget de temps global, hors du fil d'exécution principal | FR-SOR-61 |
| `Solidity generation failed (<message>): the text and the AST are printed without it` | ERROR | exception de la génération, avec `--combined-json` | FR-SOR-64 |
| `Solidity validation failed (<message>): the source is printed unvalidated` | ERROR | exception de la validation, avec `--combined-json` | FR-SOR-64 |
| `Failed json serialization.` | ERROR | AST non sérialisable, remplacé par `{}` | FR-ARCH-43 |

Message d'entrée invalide, seule ligne écrite dans ce cas, sans trace d'exception (FR-SOR-62) :

```
scobelix: error: invalid bytecode: <raison>
```

La raison est l'une de celles de IF-FMT-02.

### 6.2 Fichiers écrits

**IF-FMT-17** — fichiers que le système écrit hors de ses sorties standard (flux IF-FLX-20 et, pour le fichier de signatures locales, IF-FLX-21 ; intégration §3, FR-INT-15 à FR-INT-18).

| Fichier | Emplacement | Nature | Exigence |
|---|---|---|---|
| Base de signatures, son verrou et ses fichiers temporaires | répertoire de cache utilisateur, ou emplacements de repli | IF-FMT-06 | FR-INT-13, FR-INT-14 |
| `solc-<version>` | `SCOBELIX_SOLC_DIR`, sinon répertoire `solc` du répertoire de cache utilisateur | binaire officiel du compilateur (IF-FMT-09) | FR-INT-10 |
| `Decompiled.sol` | répertoire temporaire propre à chaque validation, supprimé à la fin, y compris en cas d'échec | code Solidity (IF-FMT-13) | FR-INT-17, FR-SOL-53 |
| `scobelix.prof` | répertoire courant, sur demande (`--profile`) | statistiques du profileur standard de Python | FR-INT-16, FR-SOR-63 |
| Fichier de signatures locales | paquet installé, ou fichier de `SCOBELIX_SIGS_OUT` ; écrit par le seul outil de régénération | IF-FMT-05 | FR-INT-15, FR-SIG-44 |

La vérification compile en mémoire et n'écrit aucun fichier. Les fichiers d'anciennes versions de la base ne sont jamais supprimés (intégration §3).

### 6.3 Paquet Python

**IF-FMT-18** — paquet installable et étiquette de version (flux IF-FLX-22 et IF-FLX-24 ; intégration §4 et §5).

| Élément | Contenu | Exigence |
|---|---|---|
| Construction | moteur poetry-core, version 1.2.0 ou ultérieure ; version unique `X.Y.Z` déclarée dans le manifeste du projet | FR-INT-19 |
| Point d'entrée | script console `scobelix` | FR-INT-20, FR-ARCH-46 |
| Interpréteur | Python `>=3.9,<4` ; plateformes Windows non supportées | FR-ARCH-32, FR-ARCH-33 |
| Dépendances d'exécution | journalisation colorée, client HTTP, bibliothèque d'accès Ethereum figée à 6.0.0-beta.8, délais par signaux, répertoires utilisateur | FR-INT-20, FR-ARCH-34 |
| Option d'installation `verify` | machines EVM pyrevm 0.3.7 et py-evm 0.12.1b1 | FR-INT-20, FR-ARCH-37 |
| Données embarquées | les trois fichiers de signatures de IF-FMT-05 ; l'installation est fonctionnelle sans téléchargement complémentaire | FR-INT-21, FR-ARCH-38 |
| Compilateur Solidity | non déclaré comme dépendance : binaire externe facultatif (IF-FMT-08) | FR-ARCH-36 |
| Version publiée | commit `chore: bump version [skip ci]` et étiquette `v<nouvelle version>`, créés par le workflow de versionnage à chaque envoi sur la branche de travail, d'après la plus grande de la version du manifeste et de la plus récente étiquette `vX.Y.Z`, et envoyés au moyen du secret de dépôt `BUMP_VERSION_TOKEN` | FR-INT-28 à FR-INT-31 |

*Note contextuelle : l'environnement d'installation doit fournir un outillage de construction Python (setuptools) antérieur à la version 81 ; cette contrainte n'est pas déclarée par le paquet. Sans elle, le mode adresse et l'outil de régénération échouent, la décompilation d'un bytecode, la génération, la validation et la vérification restant possibles (intégration §4, FR-INT-23).*

## 7. Schémas JSON

Aucun schéma JSON n'est versionné dans ce dépôt : l'AST JSON (IF-FMT-11), le payload combiné (IF-FMT-12), le rapport de vérification (IF-FMT-14) et les fichiers de signatures (IF-FMT-05) ne sont décrits que par les tableaux ci-dessus et par les exigences citées.
