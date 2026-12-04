# Registre des décisions — API (mibeko-dashboard)

> Statut : à jour au 29 octobre 2026 · **Fait autorité sur** : les décisions en vigueur qui ne changent que le code de ce dépôt. Les décisions qui touchent plusieurs dépôts, le produit ou la méthode sont dans le registre transverse (`docs/decisions.md` du monorepo, dépôt `mibeko-docs`), qui donne aussi le gabarit et les règles (D-001).

Identifiants `API-NNN`, jamais réutilisés ; une nouvelle décision s'ajoute à la fin de sa section. Les décisions reprises le 28/09/2026 ne portent « Écarté » et « On rouvre si » que si l'original les donnait ; texte d'origine : `docs/_archive/2026-09-28-journal-decisions-2026-07-a-09.md` (dépôt `mibeko-docs`).

## Outillage

### API-001 · 2026-09-25 · `CLAUDE.md` se réduit à `@AGENTS.md` ; `AGENTS.md` est la seule copie des consignes
**Statut** : en vigueur

**Contexte** : depuis sa version 2.10, Laravel Boost écrit les consignes des agents dans `AGENTS.md`. Deux copies tenues à la main auraient divergé dès le premier `boost:update`.
**Décision** : le fichier de référence est celui qu'on écrit ; dans ce dépôt, c'est Boost. `CLAUDE.md` importe `AGENTS.md`, car Claude Code lit d'abord le `CLAUDE.md` racine du monorepo.
**Écarté** : épingler Boost sur `CLAUDE.md` (Codex, déclaré dans `boost.json`, continuerait d'écrire `AGENTS.md`).

### API-002 · 2026-09-25 · `laravel/ai` reste en 0.9.1
**Statut** : en vigueur

**Contexte** : la 1.0 (23/09) franchit trois versions à ruptures : participants polymorphes, `steps` à la place de `tool_calls`/`tool_results`, reprise des messages de production. Deux régressions silencieuses ont été repérées.
**Décision** : on ne monte que lorsqu'un besoin le justifie, par un chantier dédié testé sur une copie du dump de production.
**On rouvre si** : l'erreur « Réponse IA incomplète (fin : tool_calls) » devient fréquente. Mesure du 25/09 : 0 sur 19 tours depuis le 12/09. À refaire à quelques centaines de tours. Mesure du 28/10 : 2 sur environ 100 tours du 28/09 au 28/10, sur une même question large ; traité sans montée de version par API-021.

### API-019 · 2026-10-02 · L'alerte de file mail signale un échec une seule fois ; un blocage, à chaque passage
**Statut** : en vigueur · **Réf.** : dashboard#224, dashboard#185

**Contexte** : `mibeko:surveiller-file-mail` relisait tout `failed_jobs` toutes les 15 minutes. Trois échecs du 22/09 (550 Sender mismatch) ont produit environ 700 alertes à partir du retour du SMTP, le 24/09. Elle était muette avant, car elle part par le même SMTP.
**Décision** : un échec est un événement. Il n'alerte que s'il a moins de 24 h et n'a pas déjà été signalé (plus grand `failed_jobs.id` notifié, gardé en cache, avancé seulement après un envoi réussi). Un blocage (`jobs` en attente depuis plus de 10 minutes) est un état : il alerte à chaque passage tant que le worker est arrêté. La console `/admin/sante` garde la mesure complète, sans fenêtre.
**Écarté** : purger `failed_jobs` (`DELETE` physique interdit en production, et ces lignes sont la trace de l'incident) ; une fenêtre seule (jusqu'à 96 alertes par échec sur 24 h) ; une mémoire seule (un `cache:clear` rejouerait tout l'historique).
**On rouvre si** : un échec déjà signalé doit être rappelé après un premier silence (par exemple à J+1), ou si la console doit suivre la même fenêtre que l'alerte.

## Assistant IA et mesure

### API-003 · 2026-09-04 · L'Assistant a un contrat explicite de non-réponse
**Statut** : en vigueur · **Réf.** : dashboard#15, #80

**Décision** : « le corpus est muet » (`aucun_extrait`), « mon filtre ne désigne rien » (`filtre_sans_correspondance`) et « déjà fournis » sont des états distincts ; un seul autorise à annoncer une absence de texte. Le backend dit la non-réponse au client (SSE `no_result`, `meta.no_result`) plutôt que de la laisser deviner. Le schéma de l'outil énumère les codes de type réels.
**Contexte** : l'Assistant annonçait « je n'ai pas trouvé » puis répondait de mémoire, ou déclarait absent un texte publié parce qu'il avait inventé un code de type.

### API-004 · 2026-08-09 · Le RAG de `GET /v1/search` ne se déclenche que sur `rag=1` explicite
**Statut** : en vigueur · **Réf.** : dashboard#14, D-033

**Décision** : fini le déclenchement implicite (quatre mots ou un point d'interrogation). Le RAG est plafonné par le limiteur `ai_assistant` existant, 5 par minute et par IP pour un anonyme. Un dépassement dégrade en silence vers la recherche seule (200), sans 429.
**Écarté** : un limiteur dédié, ou réserver le RAG aux comptes.

### API-005 · 2026-09-03 · `ai_usage_logs` ne journalise que les trois routes orientées usager
**Statut** : en vigueur · **Réf.** : dashboard#61

**Décision** : sont journalisés `assistant/chat`, `library/explain` et `library/synthesis`, mais pas l'outillage éditeur qui partage le même limiteur. Le coût d'un appel reste `null`, jamais inventé, pour un couple fournisseur/modèle sans tarif dans `config('ai.pricing')`.

### API-006 · 2026-09-12 · Mesure d'activation : deux événements seulement, aucune donnée juridique ni coordonnée
**Statut** : en vigueur · **Réf.** : dashboard#137

**Décision** : l'activation est une réponse de l'Assistant réussie, suivie de l'ouverture d'une source de cette réponse précise. Seuls `search_useful` et `source_opened_after_answer` vivent dans `product_activation_events` : aucune colonne texte, charge utile limitée à 5 clés, et une source ouverte vérifiée au serveur. L'agrégat durable (`product_activation_cohort_stats`) n'a pas d'`user_id` et se calcule avant la purge du détail (180 jours).
**Conséquences** : l'application mobile n'écrit pas encore ces événements. Les taux par surface restent une approximation par nom de jeton.

### API-007 · 2026-09-12 · Profil partagé : cadre d'usage en codes stables, métier en texte libre, intérêts = thèmes de vie
**Statut** : en vigueur · **Réf.** : dashboard#135

**Décision** : `usage_context` vaut `personal`, `studies`, `professional` ou `other`, en codes non traduits, recopiés côté clients. `job_title` reste libre, pour ne pas deviner un métier. Les intérêts réutilisent les thèmes (`User::tags()`, `GET library/themes`). `mobile_profiles.user_id` est unique et s'écrit par upsert atomique. Donner un numéro de téléphone ne vaut jamais consentement.

### API-008 · 2026-09-23 · Le journal des recherches mesure la demande, 90 jours au plus
**Statut** : en vigueur · **Réf.** : dashboard#111, #177

**Décision** : `search_logs` est conservé 90 jours (`mibeko:purge-search-logs`) et écrit par une file. On n'y compte ni les recherches arrivées par un lien pré-rédigé (`origine=lien`, en-tête `X-Mibeko-Search-Origin`), ni les pages au-delà de la première, ni le gabarit JSON-LD. L'usager est résolu par `$request->user('sanctum')`, sur des routes qui restent publiques. Une demande de texte manquant réutilise `curation_flags` (`type_probleme='texte_manquant'`).
**Contexte** : le 23/09, 80 % des lignes venaient de liens écrits par le site lui-même, et aucune n'avait d'`user_id`.
**On rouvre si** : il faut compter l'autocomplétion (`library/suggest`), une question laissée ouverte.

### API-020 · 2026-10-02 · La recherche publique allume le filet sémantique pour une question en phrase
**Statut** : en vigueur · **Réf.** : dashboard#233, dashboard#50

**Contexte** : le filet sémantique de `library/search` ne courait qu'au 2e passage (moins de 10 résultats lexicaux), donc jamais pour une question. Son terme (0,25 × similarité) ajoutait presque la même constante à toutes les lignes : similarités de 0,68 à 0,81. Mesure du 02/10 (`mibeko:mesurer-recherche`, 13 questions) : 7 cas sur 11 mesurables sur la copie de la production, 10 sur 13 sur la production en lecture seule ; « âge minimum pour se marier » hors des 50 premiers, la question électorale au 7e rang. Le fondateur accepte une réponse plus lente si elle est plus fiable (02/10).
**Décision** : sans `semantic`, le filet court dès le 1er passage pour une question en phrase (au moins 4 mots de 3 lettres ou plus) triée par pertinence ; jamais pour une référence « article N » (assistant compris), un titre court, un mot-clé ou un tri par date. Il pèse par le rang du voisin : 0,5 pour le premier, presque rien pour le 40e. L'embedding est borné à 3 s, un échec suspend le filet 60 s, et le site entier a droit à 60 recherches sémantiques par minute. `semantic=1` ou `0` force le choix.
**Écarté** : remplacer `ts_rank` de la requête ET par la part des mots présents (4 cas sur 10 au lieu de 7 : ce terme vaut 1 dès que deux mots sont proches, et c'est un signal) ou l'y ajouter (5 sur 10) ; baisser le poids du titre (aucun gain une fois le filet allumé, régression à 0,5). Non tenté : un dictionnaire « marier → mariage », la question passant déjà avec le filet.
**Conséquences** : 10 sur 11 sur la copie (le divorce attend dashboard#198), 13 sur 13 sur la production. Coût mesuré sur la copie : +240 ms de médiane sur le moteur, plus l'appel d'embedding d'une question nouvelle (médiane 258 ms, jusqu'à 2,4 s). Les limites Mistral sont par modèle : 360 embeddings par minute, à part des 15 appels de chat (clé de développement, à confirmer sur celle de production) ; la production a culminé à 30 recherches en phrase par minute sur 30 jours. L'autocomplétion du site appelle la même route à chaque frappe.
**On rouvre si** : la médiane de `library/search` en production dépasse 2 s, le journal montre des « Filet sémantique de la recherche suspendu » répétés, le plafond est atteint, ou une recherche courte (« se marier ») bute sur un écart de vocabulaire.

### API-021 · 2026-10-29 · La dernière étape de l'assistant interdit les outils, par un gateway Mistral maison
**Statut** : en vigueur · **Réf.** : dashboard#257, API-002

**Contexte** : le 27/10 et le 28/10, « Comment constituer une SARL selon l'Acte uniforme OHADA ? » s'est terminée par « Réponse interrompue » : le modèle avait cherché 13 puis 10 fois sans écrire. `MibekoIA` a `MaxSteps(6)`. Dans laravel/ai 0.9.1, la boucle n'exécute aucun outil à la dernière étape, et si le modèle en réclame encore un elle s'arrête sans texte (`fin : tool_calls`) ; seul le gateway Bedrock lit `StepContext::isFinalStep`. Mesure du 28/10 en lecture seule : 2 tours en `fin : tool_calls` sur environ 100 réponses du 28/09 au 28/10, tous deux sur cette question ; aucune erreur HTTP, aucune limite de débit, un seul modèle servi depuis le 05/09. Rejeu du 29/10 sur la copie locale de la production (dump du 20/09, vrai agent, vraie question) : l'Acte uniforme sur les sociétés commerciales n'y est pas publié, le modèle le cherche par son titre (`filtre_sans_correspondance`, deux fois) puis sans filtre, ne ramène que des actes sans rapport et continue. Le connecteur d'origine échoue en `tool_calls` dans 1 essai sur 2 (7 recherches) ; l'autre essai rédige une réponse qui cite des extraits sans rapport avec l'acte visé.
**Décision** : `FinalAnswerMistralGateway` envoie `tool_choice: none` à la requête de la dernière étape d'un parcours à plusieurs étapes, et ajoute aux instructions un rappel (« tu ne peux plus appeler d'outil… dis-le au lieu de répondre de mémoire »). Les outils restent déclarés, l'historique en contient les appels. L'étape 0 est exclue et un agent sans outils n'est pas touché. `FinalAnswerMistralProvider` le porte, branché à la place du pilote `mistral` par `AiManager::extend()` dans `AppServiceProvider`, sans modifier `vendor/`. Un texte qui n'est qu'un objet JSON (un appel d'outil écrit en texte, `AssistantChatService::isToolCallText`) reste une réponse incomplète : jamais conservé comme réponse, jamais mis en cache.
**Écarté** : monter laravel/ai en 1.0 pour son middleware par étape (chantier de plusieurs heures qui écrit en production par `migrate`, voir API-002) ; relever `MaxSteps` (repousse le défaut et coûte plus cher) ; rattraper l'échec dans le contrôleur par un second appel sans outils (deux appels, historique à rejouer) ; ne pas déclarer les outils à la dernière étape (essayé le 29/10 : le modèle les réclame quand même à partir de l'historique, `fin : tool_calls`) ; le rappel en dernier message utilisateur (essayé : une réponse de mémoire, puis un JSON). Un budget de recherches dans l'outil reste possible en complément : il ne force rien, le modèle peut l'ignorer.
**Conséquences** : sur la copie de la production, 2 essais sur 2 rendent une non-réponse honnête (« Les recherches n'ont pas permis de trouver d'extraits pertinents… » et une piste), là où le connecteur d'origine échoue. La limite connue : sur cinq essais artificiels (budget de 2 ou 3 étapes, base vide, donc peu d'historique d'échecs), le modèle forcé d'écrire a rendu quatre fois un JSON et une fois une réponse de mémoire ; le filet JSON existe pour cela, la réponse de mémoire reste possible. Le trou de corpus reste entier : sans l'Acte uniforme sur les sociétés commerciales, cette question n'a pas de réponse sourcée. Elle reste lente et chère : chaque étape réexpédie l'historique entier (dashboard#103). Les embeddings et la transcription passent par le même gateway, inchangés.
**On rouvre si** : laravel/ai passe en 1.0 (le middleware par étape rend ce gateway inutile, le retirer) ; Mistral refuse `tool_choice: none` avec des outils déclarés (erreurs HTTP 4xx à la dernière étape dans `ai_usage_logs`) ; une ligne « fin : tool_calls » ou « appel d'outil écrit en texte » réapparaît après le déploiement ; une réponse de la dernière étape cite des extraits sans rapport avec la question.

## Sécurité, comptes et facturation

### API-009 · 2026-08-16 · L'audit attribue les écritures de l'API ; l'historique sans auteur n'est pas reconstitué
**Statut** : en vigueur · **Réf.** : dashboard#47

**Décision** : le guard `sanctum` est dans `config/audit.php`, et le guard fantôme `api` est retiré. Les tests d'attribution utilisent un vrai jeton (`createToken()` et un en-tête `Authorization`), jamais `actingAs()`.
**Écarté** : reconstituer les auteurs passés par recoupement d'IP (attribution plausible, donc fausse pour un journal d'audit).

### API-010 · 2026-09-05 · L'export PDF est réservé au Pro par un jeton Bearer ou une URL signée
**Statut** : en vigueur · **Réf.** : dashboard#86

**Décision** : le middleware `EnsureExportEntitled` accepte soit un Bearer dont l'entitlement `export` est vrai, soit une URL signée de 120 secondes, émise à la demande pour un compte Pro. Le clic reste « ouvrir une URL » sur le web comme sur le mobile.
**Écarté** : passer au fetch authentifié avec blob des deux côtés (plus intrusif).

### API-011 · 2026-09-03 · Un compte naît `active` ; une adresse jamais vérifiée n'est jamais marquée vérifiée
**Statut** : en vigueur · **Réf.** : dashboard#11

**Décision** : l'inscription écrit `status = active`, et la colonne a ce défaut en base. `email_verified_at` n'est jamais rempli rétroactivement. Les rattrapages passent par l'API d'administration, auditée, pas par `pgsql_prod_rw`.
**Écarté** : `pending`, qui décrirait une restriction inexistante et laisserait ces comptes hors de tout filtre `active`.

### API-012 · 2026-09-11 · Facturation : l'accès, l'octroi et l'encaissement sont trois choses distinctes
**Statut** : en vigueur · **Réf.** : dashboard#109, #121, #122, D-028

**Décision** :
- un rôle Pro ne prouve pas un paiement ;
- ce qui a été réellement encaissé se dérive d'un grand livre en ajout seul (`plan_grant_movements`), jamais du montant saisi à la vente ;
- rembourser et couper l'accès sont deux gestes distincts ;
- le justificatif est un reçu de confirmation, jamais une facture (pas d'entité juridique) ;
- une révocation pose `revoked_at` sans réécrire `ends_at`.

## Corpus

### API-013 · 2026-08-02 · `review` → `published` est une transition valide
**Statut** : en vigueur

**Décision** : `validated` est une étape facultative. `draft → validated` et `draft → published` restent refusés.

### API-014 · 2026-08-29 · Renuméroter un article se fait en trois temps : retirer, garer, attribuer
**Statut** : en vigueur · **Réf.** : dashboard#72

**Décision** : l'index `uq_articles_document_numero` est partiel et non différable. On apparie donc sans écrire, on retire d'abord les articles abandonnés, on gare les numéros qui changent sur une valeur temporaire, puis on attribue. Un article restauré reçoit son numéro dans la même écriture. Trois tests verrouillent l'ordre.

### API-015 · 2026-08-16 · Un document dépublié ne se republie pas par une opération en masse
**Statut** : en vigueur · **Réf.** : dashboard#20

**Décision** : une dépublication est une exclusion durable des lots génériques (détectée dans l'audit). Le `PATCH` unitaire reste possible après correction.
**Contexte** : le 11/08, une campagne en masse a republié deux compilations privées dépubliées avec motif le 08/08.

### API-016 · 2026-09-19 · Les alias de slug visent le document, et l'API ne redirige pas
**Statut** : en vigueur · **Réf.** : dashboard#155, D-046

**Décision** : `document_slug_aliases` pointe vers le document, ce qui résout une chaîne d'alias en un saut. Un slug n'est jamais à la fois canonique d'un document et alias d'un autre, règle vérifiée à l'écriture. `GET /legal-documents/slug/{slug}` renvoie `canonical_slug`, et c'est le site qui redirige, puisque l'API sert aussi le mobile.

### API-017 · 2026-09-19 · La purge du CDN vide tout, une minute après le déclencheur
**Statut** : en vigueur, partiellement appliquée · **Réf.** : dashboard#161, D-011

**Décision** : `purge_everything`, car l'offre gratuite ne purge pas par préfixe. La purge passe par un job unique différé d'une minute, pour qu'une rafale ne fasse qu'un appel. Sans configuration Cloudflare, c'est un no-op silencieux, décidé par un seul service (`CloudflarePurger`).
**Conséquences** : la dépublication en masse et `mibeko:appliquer-numeros` ne déclenchent pas encore de purge.

### API-018 · 2026-08-07 · `POST /v1/auth/firebase` est supprimé
**Statut** : en vigueur

**Décision** : la route contournait la double authentification et n'avait aucun usage réel.
**On rouvre si** : une connexion sociale est voulue ; elle devra alors passer par le même contrôle 2FA que `login()`.

### API-023 · 2026-10-15 · Le contrôle referme les signalements dont le défaut a disparu, et l'exception d1/d2 suit le numéro
**Statut** : en vigueur à partir du déploiement de dashboard#253 · **Réf.** : dashboard#253, dashboard#23, dashboard#141

**Contexte** : `JeuDeDetecteurs` ne faisait qu'ajouter. Sur l'arrêté n° 3277, des flags bloquants posés le 16/09 sur des textes réécrits le 17/09 restaient ouverts, et des flags d1/d2 avaient été résolus d'un clic sans que les numéros `_doublon_1` changent (8 constatés le 15/10). Mesure du 15/10/2026, lecture seule (`pgsql_prod_ro`, 1 904 documents vivants) : 22 signalements `conformite` ouverts dont le défaut a disparu, soit 11 sur l'arrêté 3277 (10 d4, 1 d3) et 11 d10 sur 11 documents publiés dont le titre a été complété les 25 et 29/09. Aucun en brouillon. Le planificateur ne reprenait alors aucun document, tous ayant un run v3 postérieur à leur dernière modification.
**Décision** :
1. Le contrôle referme (`resolved`, `resolved_at`, `resolved_by` nul, `anchor.fermeture = defaut_disparu`) tout signalement `source = conformite` ouvert que son détecteur, exécuté sans erreur, ne retrouve plus à ce document et à cet article. Jamais en dry-run, jamais pour une autre source, jamais pour un détecteur en échec. Une fermeture du contrôle n'est pas une exception humaine : si le défaut revient, il est signalé de nouveau.
2. Les documents publiés sont inclus. Les 11 flags publiés sont faux, et les garder ouverts fausserait le registre #23. L'effet n'est pas immédiat : `mibeko:controler-documents` ne reprend que les documents modifiés après leur dernier run, la fermeture arrive donc document par document. Pour l'obtenir tout de suite, l'humain lance `mibeko:controler-documents --document=<id>` sur les 12 documents (Classe 2 pour les 11 publiés, `docs/infra/production.md` § 6) ; l'écart attendu est exact : 11 d10 de moins sur les publiés, 10 d4 et 1 d3 de moins sur l'arrêté 3277. `--dry-run` annonce ce nombre.
3. L'empreinte de D1 et de D2 porte le numéro d'article et le contenu. Une exception résolue sous l'ancienne empreinte (contenu seul) est honorée une fois, puis réestampillée (`anchor.empreinte` seulement), pour ne pas rouvrir d'un coup les 81 exceptions humaines existantes (6 d1, 75 d2, dont 66 d2 sur des publiés).
**Écarté** : exclure les publiés (11 faux bloquants resteraient, et un même défaut serait traité selon le statut) ; incrémenter `VERSION` (déclasserait tous les runs et ferait reprendre les 1 904 documents, sans nouveau défaut détecté) ; supprimer les lignes périmées (le `DELETE` physique est interdit, et la ligne refermée est la trace) ; abandonner les 81 empreintes héritées (66 bloquants rouverts sur des publiés) ; le numéro seul dans l'empreinte (un texte réécrit ne ferait plus revoir l'exception).
**Conséquences** : chaque fermeture ou réestampillage écrit une ligne d'audit (`audit.console`). Les résolutions d'un clic de l'arrêté 3277 restent des exceptions tant que le numéro est inchangé : le correctif empêche l'exception de survivre à un changement de numéro, il ne les rouvre pas. Les rouvrir est une opération de curation à part.
**On rouvre si** : D1 ne doit plus jamais être excusable (« doublon » n'est jamais un vrai numéro d'article) ; ou si un détecteur peut renvoyer vide à tort, par exemple pendant une réextraction, auquel cas la fermeture devra exiger un second passage.
