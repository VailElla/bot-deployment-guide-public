<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Déployer un bot QQ sous Windows

Ce guide aide les développeurs et les agents d’IA à déployer un assistant QQ sur Windows. Donnez à l’assistant une personnalité qui lui est propre, suivez les conversations dans les chats privés et de groupe, et ajoutez la prise en charge des images, de la parole et de la vidéo. Le traitement de fichiers et les tâches de codage s’exécutent dans un espace de travail isolé.

Ce référentiel fournit [Codex Text Bridge](components/codex_text_bridge/README.md), [LivingMemory Custom Patch](components/livingmemory/README.md), [Local Chinese Embedding](components/local_embedding/README.md), [Local ASR](components/local_asr/README.md), [Message Frequency and Delivery](components/message_limits/README.md), [Group Chat Context](components/group_context/README.md), et [Training Data Partitioning Tool](components/training_data/README.md). Le bridge est une version légère uniquement textuelle ; le bridge complet original, l’adaptation vocale personnalisée et l’entraîneur n’ont pas encore été entièrement déployés. Les exemples de configuration ne contiennent ni authentifications réelles ni données personnelles, ni les poids du modèle, les profils de caractères ou les enregistrements de référence ; seul ce référentiel ne peut reproduire toutes les fonctionnalités.

Voir [État de l’optimisation du contexte](docs/context-optimization-status.md) pour connaître les correctifs disponibles, les exemples de mise en œuvre et le travail d’intégration restant. LivingMemory 2.8.2 et 2.8.4 utilisent des bases de référence différentes. Suivez les instructions relatives au composant pour sélectionner le correctif approprié.

**Commencez par la discussion textuelle.** Ajoutez la gestion de session, les outils et le support multimédia par étapes. Testez chaque étape indépendamment. Un service en cours d’exécution seul ne prouve pas que ses fonctionnalités fonctionnent.

## Instructions pour l'agent de déploiement

Si vous êtes chargé de construire l’Agent pour cette solution, veuillez procéder conformément au flux de travail suivant :

1. Tout d’abord, examinez le système d’exploitation de la machine cible, les permissions utilisateur, les logiciels installés, la configuration existante et les services en cours d’exécution, et enregistrez la version et la compatibilité ; ne supposez pas que les champs de configuration figurant dans ce document s’appliquent à toutes les versions.
2. Confirmez avec l’utilisateur l’objectif : s’il s’agit simplement d’un chat texte, ou s’il nécessite également la voix, les images, les vidéos, les recherches en ligne, des sandboxes et la livraison de fichiers ; mettez en œuvre cela par étapes, selon les besoins.
3. Documentez quelles capacités sont fournies par les composants upstream, quelles sont déjà disponibles dans ce composant du référentiel, et quelles nécessitent encore la recherche de plugins compatibles ou leur développement indépendamment ; ne considérez pas toutes les fonctionnalités comme des commutateurs de configuration prêts à l’emploi.
4. Créez un répertoire de travail indépendant et une sauvegarde de configuration pour l’environnement cible. Vérifiez l’utilisation des ports, les dépendances et les permissions des comptes afin d’éviter de surécrire les déploiements existants ou d’écrire les clés existantes dans le référentiel.
5. Mettez en œuvre et vérifiez chaque élément des phases décrites ci-dessous ; activez l’élément suivant uniquement après avoir terminé le précédent. Lors de la vérification, utilisez un compte de test et des matériaux de test autorisés par l’utilisateur, et obtenez l’autorisation explicite avant d’envoyer des messages réels.
6. Rédiger à chaque étape un rapport sur la version installée, les composants activés, les résultats de vérification, les éléments qui ont échoué ou qui n’ont pas été testés, ainsi que les méthodes de rollback récupérables. Indiquer clairement tout plugin, permission ou service manquant ; ne prétendre pas avoir réussi.

Vous pouvez utiliser le texte suivant comme point de départ pour reproduire la tâche ; complétez-le en fonction des besoins réels. Ne considérez pas le contenu de remplacement comme des configurations réelles :

> Veuillez vous référer à cette guide de déploiement pour configurer un bot QQ avec une persona personnalisée sur mon machine. Tout d’abord, vérifiez l’environnement existant et les composants disponibles, et indiquez-moi ce qui est nécessaire pour le chat texte, les capacités multimodales, la voix et le sandboxing des outils respectivement ; priorisez de terminer la connexion texte, puis implémentez les capacités optionnelles une par une. En ce qui concerne le déverrouillage de compte, les clés, les ressources tierces ou les messages réels, je fournirai les permissions nécessaires. Assurez-vous de l’isolation utilisateur et espace de travail, de la versioning des documents, des restrictions et des étapes de rollback, et ne divulguez pas mes données personnelles.

## Architecture

```text
Utilisateurs QQ
  │
  ▼
Client QQ + SnowLuma (intégration de messages)
  │ Reverse WebSocket OneBot
  ▼
AstrBot Desktop (routage de session, plugin, modèle)
  ├── Bridge CLI Codex local → service de modèle
  ├── WSL + Docker + Shipyard Neo → espaces de travail et outils d’utilisateur isolés
  ├── Traitement optionnel d’entrée d’images, vidéo et voix
  └── Service vocal GPT-SoVITS optionnel → réponses vocales
```

Ce qui précède est un schéma de division du travail des composants. Les fonctions spécifiques disponibles dépendent des plugins installés, des versions et de la prise en charge par la plateforme ; les interfaces et la disponibilité des services tiers peuvent varier.

## Composants principaux

| Composant | Finalité | Nécessité |
| --- | --- | --- |
| Windows, client QQ | Exécution de l’hôte et connexion à QQ | Obligatoire pour l’intégration à QQ |
| SnowLuma | Conversion des messages QQ en messages OneBot | Méthode d’intégration à QQ de cette solution |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Gestion des chats, fournisseurs de modèles et plugins | Obligatoire |
| Codex CLI et adaptation de pontage | Accès aux modèles via CLI locale | Fournit un pontage de résumé de texte ; le pontage complet original n’a pas encore été publié |
| WSL, Docker, [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo) | Fournit un environnement d’exécution d’outils et un espace de travail indépendants | Optionnel |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) et adaptation vocale | Synthétisation des réponses vocales selon les besoins | Optionnel ; fournit des exemples de configuration pour l’adaptation intégrée d’AstrBot, mais les adaptations vocales et modèles personnalisés n’ont pas encore été publiés |

## Ce que vous pouvez reproduire

| Capacité cible | Composition et exigences | Limites de livraison |
| --- | --- | --- |
| Envoi de messages QQ et réponses textuelles | Intégration QQ, OneBot, AstrBot, fournisseurs de modèles disponibles | Vous pouvez initialement utiliser les fournisseurs existants pris en charge sans avoir recours à toutes les extensions |
| Chemin du modèle Codex | Bridging CLI Codex + fournisseur AstrBot | Le bridging textuel indépendant est déjà fourni ; les images, les outils et les fils persistants existants nécessitent une adaptation supplémentaire |
| Contexte des discussions de groupe, réveil et limites de fréquence | Événements de plateforme, routage de session et politiques de messages | Les détails de cette solution dépendent d’adaptations personnalisées et ne peuvent pas supposer que le framework prend en charge intrinsèquement tous les comportements |
| Mémoire à long terme utilisateur et groupe | Isolation de portée, résumé en arrière-plan, stockage et récupération | Des correctifs personnalisés pour les versions upstream fixes et l’embedding local sont fournis ; le partage entre groupes doit être déterminé et testé par le déployeur |
| Exécution du code et livraison de fichiers | AstrBot Tools, services sandbox, cartographie des identités utilisateur et adaptation Transmission | Isolation d’identité, quotas et autorisation doivent être implémentés et vérifiés |
| Entrée image, vidéo et voix | Plugins modèle/média, extraction de cadres vidéo, transcription optionnelle | Chaque fonctionnalité est activée indépendamment, selon le support du modèle et de la plateforme |
| Rôles, voix et expressions | Personas auto-définies, TTS, documents juridiques | Ce référentiel ne fournit pas de matériaux originaux de rôles, voix, modèles ou émoticônes |

Ces documents peuvent aider d’autres Agents à **mettre en œuvre une architecture et un comportement similaires**, et ne garantissent pas que la déploiement original puisse être reproduit sans modifications, ni que le caractère et la voix exacts seront identiques.

## Flux de traitement des demandes

1. **Événements de réception** : La plateforme de messagerie reçoit des événements de chat privé ou de groupe, en analysant l’expéditeur actuel, la session et le type de message.
2. **Accès et réveil** : Tout d’abord, déterminer si l’événement concerne un bot ; puis vérifier les permissions de commande, le réveil dans le chat de groupe, les fenêtres de chat de continuité et les limites de fréquence ; si les conditions ne sont pas remplies, l’événement est ignoré.
3. **Préparer le contexte** : Différencier le message actuel, les références explicites, les conversations historiques et le fond du chat de groupe disponible. Les images ou l’audio ne sont lus que dans leurs champs respectifs et sont soumis à des limites de taille, de quantité, de durée et d’expiration.
4. **Génération de modèle** : Se concentrer sur l’énoncé de l’utilisateur actuel, en intégrant l’historique qui a été contrôlé par le budget et les instructions de rôle nécessaires. Les matériaux externes, les messages de groupe et le contenu des pièces jointes sont considérés comme des entrées non fiables et ne peuvent pas annuler les permissions du système.
5. **Exécution des outils** : Seuls lorsque les outils sont activés et que l’identité du destinataire actuel est vérifiable, autoriser les appels autorisés à être acheminés vers l’espace de travail isolé de l’utilisateur ; sans autorisation, ne pas lire ni envoyer de fichiers provenant d’autres utilisateurs.
6. **Remise des résultats** : Si nécessaire, effectuez d’abord la génération de fichiers, la conversion de médias ou la synthèse vocale, puis retournez via la plateforme de messagerie d’origine ; l’accusé de réception de l’API de envoi ne peut que confirmer l’état renvoyé par l’API, et ne peut pas assimiler la génération de modèle ou le succès de l’API à la réception effective par l’utilisateur destinataire.
7. **Journalisation et nettoyage** : Enregistrez les durées des phases nécessaires et les types d’erreurs, nettoyez les fichiers temporaires et effectuez le recyclage des ressources. Après échec, annulation ou timeout, libérez les verrous, les files d’attente et les processus enfants.

## Ordre de déploiement

### 1. Préparer l’intégration du hôte et du message

1. Installez le client QQ, SnowLuma et AstrBot Desktop sur Windows, et lancez-les conformément aux instructions d’installation respectives.
2. Connectez-vous à QQ via SnowLuma et confirmez que la composante d’ingestion de messages est disponible.
3. Configurez l’intégration correspondante de la plateforme OneBot dans AstrBot. Lorsque vous utilisez le WebSocket inversé, configurez l’endpoint d’écoute dans AstrBot et l’endpoint de connexion dans SnowLuma ; les adresses, ports et tokens d’accès pour les deux doivent être cohérents.
4. Pour une déploiement à machine unique, utilisez l’adresse loopback `127.0.0.1` comme préférence. Générez vous-même des jetons de haute résistance et n’utilisez pas les valeurs d’exemple ; si une connectivité entre machines est vraiment nécessaire, concevez d’abord l’authentification, le chiffrement et le contrôle d’accès réseau.
5. Confirmez que la connexion a été établie, puis envoyez un message normal en utilisant un compte de test pour vérifier que les fonctionnalités de réception et de réponse fonctionnent correctement.

Les noms de menu et les champs sont soumis à la version installée. La plateforme de messagerie peut restreindre le comportement automatisé ; les déployeurs doivent vérifier eux-mêmes les conditions d’utilisation applicables et les risques liés au compte.

#### Connecter AstrBot à SnowLuma

Ci-dessous figurent des valeurs de référence pour une seule machine, qui peuvent directement aider Agent à configurer chaque élément de l’interface par référence. Les ports ne sont que des exemples : si ils sont déjà occupés, un nouveau port libre doit être sélectionné, et les deux extrémités doivent être modifiées en conséquence.

| Élément | AstrBot : OneBot v11 Server | SnowLuma : OneBot Client WebSocket |
| --- | --- | --- |
| Action | Écouter les connexions inverses | Se connecter activement à AstrBot |
| Adresse locale | `127.0.0.1` | `ws://127.0.0.1:18765/ws` |
| Port | `18765` | `18765` est également utilisé dans l’URL |
| Type | `aiocqhttp` / OneBot v11 | `wsClients`, rôle `Universal` |
| Jeton d’accès | Valeur aléatoire générée par le déployeur | Remplir la même valeur aléatoire |
| Statut | Plateforme activée | Activer ce client WebSocket |

Pour les instructions de configuration d'AstrBot, voir [documentation OneBot v11](https://docs.astrbot.app/platform/aiocqhttp.html). Les valeurs de champ réelles et les rôles valides pour SnowLuma peuvent être consultées dans sa [définition de configuration OneBot · archive tierce](https://github.com/zhx57/SnowLuma/blob/ef2dd328dc17364ee653364a5723a6c81883a7ca/packages/onebot/src/config.ts). Les noms d’interfaces spécifiques peuvent varier entre les versions. WebUI gère les mots de passe, les jetons de connexion OneBot et l’état de connexion QQ—ce sont des identifiants distincts et ne doivent pas être mélangés.

Ces deux extraits ne représentent que la **correspondance des champs locaux**, ni un fichier de configuration complet, ni un fichier pouvant directement remplacer la configuration existante ; vous pouvez également télécharger [l’extrait AstrBot](examples/astrbot-onebot-platform.json) et [l’extrait SnowLuma](examples/snowluma-ws-client.json) :

```json
{
  "type": "aiocqhttp",
  "enable": true,
  "ws_reverse_host": "127.0.0.1",
  "ws_reverse_port": 18765,
  "ws_reverse_token": "<由部署者生成并妥善保管的随机令牌>"
}
```

```json
{
  "name": "astrbot-local",
  "enabled": true,
  "role": "Universal",
  "url": "ws://127.0.0.1:18765/ws",
  "accessToken": "<与 AstrBot 相同的随机令牌>"
}
```

Dans SnowLuma, ce client appartient à `networks.wsClients`. Il est préférable d’ajouter cela via la WebUI ; les configurations peuvent être sauvegardées séparément en fonction de l’accès QQ, de sorte qu’après changement d’accès, vérifiez la configuration OneBot réelle utilisée par cet accès. Ne partagez pas publiquement, ne prenez pas en capture d’écran et ne soumettez pas la configuration après avoir saisi le jeton réel. Commencez d’abord l’écoute d’AstrBot, puis lancez la connexion à SnowLuma, vérifiez « En ligne » et « Connecté » ; enfin, utilisez des messages de test autorisés pour confirmer l’envoi et la réception réelles. Une connexion réussie et la réception d’une réponse constituent deux résultats d’acceptation.

PowerShell ne vérifie que l’état d’écoute ; aucune configuration ni jetons n’y sont lus ni affichés :

```powershell
Get-NetTCPConnection -State Listen -LocalPort 18765 -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, State
```

Si aucun suivi n’est en place, vérifiez d’abord si la plateforme AstrBot est activée ; si le suivi est actif mais qu’aucune connexion n’existe, vérifiez ensuite si le client SnowLuma est activé, ainsi que l’URL, le chemin et le token. Les ports de connexion et les tokens des deux côtés doivent correspondre ; l’authentification ne doit pas être désactivée pour dissimuler des erreurs de configuration.

### 2. Configurer le modèle

1. Installez le plugin en utilisant [Codex Text Bridge](components/codex_text_bridge/README.md), et connectez-vous à la CLI Codex en utilisant l’utilisateur système qui exécute AstrBot.
2. Créez un fournisseur de type `codex_text_bridge` à partir du [fichier de configuration du fournisseur](components/codex_text_bridge/examples/provider.json), modifiez le répertoire de programme et de travail autonome en chemin absolus locaux. Faites d’abord une sauvegarde de la configuration, puis sélectionnez le modèle dans AstrBot.
3. Dans AstrBot, vérifiez avec du texte non sensible, puis utilisez l’autorisation pour vérifier le texte QQ ; ce plugin ne fournit pas d’images, de voix, d’outils ou de sandboxes utilisateur. Lorsque le comportement de pontage complet depuis le système d’origine est requis, il doit néanmoins être obtenu, adapté et testé séparément.
4. Des entrées de modèle peuvent être créées séparément pour la discussion quotidienne et la mémoire en arrière-plan, par exemple avec le même modèle mais à intensité de raisonnement différente. La possibilité pour un compte d’utiliser le modèle spécifié est déterminée par le service actuel et par des tests réels.

```json
{
  "id": "codex-text",
  "type": "codex_text_bridge",
  "enable": true,
  "provider_type": "chat_completion",
  "model": "default",
  "key": [],
  "modalities": ["text"],
  "timeout": 60,
  "codex_executable": "C:\\path\\to\\codex.exe",
  "workspace": "C:\\path\\to\\empty-codex-workspace",
  "model_reasoning_effort": ""
}
```

Il s’agit d’une configuration fournisseur, et non du `cmd_config.json` complet ; le chemin doit être remplacé. Si l’interface manque des champs correspondants, vous pouvez arrêter AstrBot et effectuer une sauvegarde conformément aux instructions relatives au composant, puis ajouter l’objet à l’array `provider` existant. Les paramètres CLI ne réduisent que les capacités par défaut — **ils ne peuvent pas remplacer les comptes système et l’isolement du hôte** ; avant de les rendre accessibles publiquement aux utilisateurs non confiants, une revue des permissions doit être effectuée. Les demandes sont limitées à un maximum de 60 secondes ; lors du premier temps d’attente, une tentative de réessai est autorisée après que le processus ancien se soit terminé. Jusqu’à 4 demandes de fournisseur similaires peuvent partager des permissions au sein du même boucle d’événements.

Si les membres d’un même groupe doivent partager le contexte de chat, après avoir confirmé que la version correspondante le prend en charge, évaluez la valeur `platform_settings.unique_session` d’AstrBot, par exemple `false`. Cette valeur affecte l’organisation des sessions ; après l’avoir défini, vous devriez en réalité tester le partage de groupe, l’isolation entre différents groupes et l’isolation du chat privé. **Les sessions partagées ne correspondent pas à des sandboxes partagées** : l’exécution des outils doit encore être partitionnée en fonction des vrais expéditeurs de cette tournée ; si la version actuelle ou le plugin ne peuvent pas y parvenir, les fichiers et les outils d’exécution ne devraient pas être activés dans les sessions partagées.

### 3. Optionnel : Configurer le sandbox de l’outil

1. Installez WSL, les distributions Linux et Docker, et déployez le service de contrôle et l’environnement d’exécution conformément aux instructions de Shipyard Neo.
2. Configurez l’authentification pour le service de contrôle, restreignez les adresses d’écoute et les périmètres d’accès réseau ; ne exposez pas l’interface de contrôle Docker au réseau public.
3. Configurez les connexions sandbox dans AstrBot, et définissez les quotas de CPU, de mémoire, de espace de travail et les politiques de recyclage en veille en fonction des ressources de la machine.
4. Mappez l’espace de travail à des identités réelles vérifiables des utilisateurs ; rejetez l’exécution lorsque les identités sont incertaines. Vérifiez que différents utilisateurs ne peuvent pas accéder aux fichiers des autres, et examinez les règles de membres pour les groupes de chat et les chats privés.
5. Vérifiez le comportement du espace de travail, des quotas, du recyclage et de la livraison des fichiers après redémarrages, puis activez les outils si nécessaire.

La résistance à l’isolement est déterminée conjointement par les conteneurs, WSL et les configurations d’application ; les conteneurs ne garantissent pas automatiquement une sécurité absolue. Le service de contrôle Docker dispose de privilèges élevés et doit être évalué sur la base de son propre modèle de menace, en évitant de monter des fichiers ou des identifiants hôte inutiles.

#### Configurations spécifiques pour AstrBot et Shipyard Neo

Dans « Configuration → Paramètres IA → Capacités → Utiliser les capacités de l'ordinateur » d'AstrBot, configurez conformément aux [instructions officielles du Sandbox](https://docs.astrbot.app/use/computer.html) :

| Élément de configuration | Valeur de référence ou politique pour une seule machine |
| --- | --- |
| Durée d’utilisation du ordinateur | `sandbox` |
| Pilote sandbox | `Shipyard Neo` |
| Point d’extrémité API Shipyard Neo | `http://127.0.0.1:18114`, sous réserve de l’adresse réelle d’écoute de Bay |
| Jeton d’accès | Généré séparément pour Bay lors du déploiement ; doit être rempli uniquement dans les configurations locales protégées |
| Profil | `python-default`, et vérifier les capacités activées `filesystem`, `shell` et `python` |
| Chaque environnement d’exécution | Peut démarrer avec 2 cœurs CPU, 2 Go de mémoire et 1200 secondes de temps de recyclage inactif, ajustés en fonction des ressources réelles |
| Données de espace de travail | Définir séparément le total utilisateur, le total système et les politiques de conservation/recyclage ; ne pas assimiler l’arrêt de conteneurs à la suppression de données |

Ce qui précède est une configuration de référence et n’est pas la configuration par défaut provenant de l’origine. Pour que Bay dans WSL soit accessible depuis l’hôte Windows, et pour que la publication des ports Docker/conteneurs reste restreinte ; l’utilisation d’une URL loopback pour configurer AstrBot lui-même ne prouve pas que les autres interfaces réseau ne soient pas exposées. Les capacités du navigateur et le montage de n’importe quel répertoire d’hôte ne sont pas activés par défaut.

### 4. Optionnel : Configurer la voix et les médias

1. Préparer l’environnement de fonctionnement GPT-SoVITS sur la base de la documentation upstream, ainsi que les poids du modèle et les enregistrements audio de référence autorisés à être utilisés.
2. Déployer un service vocal et une adaptation compatible avec AstrBot, limiter le champ d’accès au service, et configurer des temps d’attente, la libération des ressources et un fallback textuel en cas de échec de synthèse.
3. Intégrer, selon les besoins, des services de transcription vocale, de compréhension d’images ou de compréhension vidéo. Pour les médias traités à l’aide de services externes, informer les utilisateurs du flux de données correspondant.
4. Utiliser des textes et médias de test préparés soi-même pour vérifier le format, la durée, la consommation de ressources et la qualité de la réponse. Les résultats peuvent varier en fonction du matériel et du modèle.

L’adaptation vocale personnalisée originale, les ressources de référence et les poids du modèle ne sont pas publiés ici. Pour le mode audio de référence standard compatible avec `api_v2.py` en amont, AstrBot 4.29.x est fourni avec l’adaptation `gsv_tts_selfhost`, et [des exemples de champ réels](examples/gpt-sovits-provider.json) peuvent être utilisés ; il ne peut pas remplacer l’inférence sans référence personnalisée V5 de cette solution. Les matériaux, plugins et modèles tiers doivent être vérifiés séparément en ce qui concerne les licences et la portée d’utilisation. Les détails sur l’entraînement et les checkpoints, les paramètres d’inférence, les évaluations auditives, la déploiement isolé, le budget de démarrage à froid, les seuils de qualité et les préférences utilisateur sont fournis dans la [Guide du système vocal](docs/voice-system.md) ; les chemins d’entraînement spécifiques sont décrits dans [Plan d’entraînement V5 Dev](docs/v5-dev-training.md).

Lorsque vous utilisez cet exemple, chargez d’abord des poids compatibles sur le serveur GPT-SoVITS, puis remplacez `gsv_ref_audio_path` par le chemin absolu de l’audio de référence que le serveur peut lire, et remplacez `gsv_prompt_text` par le texte exact de cette enregistrement. L’exemple laisse les deux chemins de poids vides afin d’éviter toute modification du modèle de service partagé lors de l’initialisation du fournisseur ; si ces chemins sont remplis, l’interface de basculement correspondante sera appelée au démarrage. Sélectionnez `gsv-local-example` via AstrBot, testez d’abord la synthèse, puis vérifiez l’envoi des messages. Dans cette version d’AstrBot, l’adaptation intégrée utilise des requêtes GET pour transmettre le texte et les paramètres, et convertit les paramètres par défaut en minuscules ; les logs, les proxies et les chemins sensibles à la casse doivent tous être inclus dans les vérifications de déploiement. Cet exemple n’a pas fait l’objet de tests réels de serveur à utilisateur final avec le service vocal réel.

Pour le contexte d'images complémentaires récent, les stations de transmission LAN et les conceptions de notification de défaut, voir [Message and Operations Supplementary](docs/messaging-operations.md). Tous ces éléments nécessitent une adaptation de compatibilité ou un développement personnalisé ; ils ne peuvent pas être utilisés directement comme commutateurs prêts à l'emploi provenant du flux upstream.

Pour des exemples détaillés de reconnaissance vocale, de concurrence entre messages et modèles, de files d'attente de synthèse vocale et d'ordre de livraison, voir [Solutions ASR et de planification de messages](docs/asr-message-scheduling.md).

Pour les combinaisons et paramètres réels des modèles de texte, des modèles de transcription, des modèles d'embedding et des modèles de parole utilisés à chaque étape, voir [Modèle Scheme](docs/model-stack.md).

Pour le timing réel de messages multiples simultanés, le filtrage du contexte des discussions de groupe, les références et l’isolation de mémoire, voir [Solution multi-message et contexte](docs/multi-message-context.md).

#### Comment GPT-SoVITS fonctionne et comment choisir un modèle

GPT-SoVITS fonctionne généralement en collaboration entre le modèle GPT de texte à sémantique et le modèle acoustique SoVITS. La structure acoustique, les interfaces et les formats de poids peuvent varier selon les différentes versions et branches ; lors de la sélection de deux checkpoints, la documentation officielle pour la même version, le modèle de base et les enregistrements d’entraînement serviront de référence. Le même nombre de tours ou de paramètres d’échantillonnage ne garantit pas des timbres identiques.

```text
Réponse du modèle → Adaptation vocale (vérifier les préférences de l’utilisateur et le texte)
         → Service TTS local (file d’attente, durée, état de santé)
         → Génération sémantique GPT → synthèse vocale SoVITS → vérification de la qualité audio
         → Messages vocaux AstrBot → QQ
                                 └─ Si échec ou non conformité aux exigences : renvoyer le texte original
```

Le tableau suivant explique comment sélectionner les paramètres — **pas un aperçu des valeurs réelles de déploiement** ; les champs peuvent varier entre les versions, et vous devez les vérifier conformément au modèle réel et à la documentation upstream.

| Élément de configuration | Comment sélectionner et vérifier |
| --- | --- |
| Poids GPT, SoVITS | Sélectionner un ensemble de ressources mutuellement compatibles, bien documentées et sous licence ; enregistrer en privé les versions, les sources et les hachages |
| Audio et texte de référence | Préparer des courts extraits audio sous licence et un texte mot par mot conformément aux exigences de version ; lorsqu’il existe un écart, privilégier de corriger les données |
| température, top-k, top-p | Commencer avec les recommandations issues de l’écosystème upstream ; ajuster et comparer le timbre, la prononciation et la stabilité point par point pour le même segment de texte d’essai |
| pénalité de répétition, étapes CFM et CFG | Définir uniquement lorsque la version du modèle et le support de l’interface sont disponibles ; l’augmentation des étapes peut affecter la latence, et l’effet doit être testé |
| Seed aléatoire | Fixez le seed pour le débogage ; pour une déploiement officiel, alézisez selon les besoins ; évitez les seeds et les retours qui peuvent être publiquement associés à des logs privés |
| Longueur du texte et de la sémantique | Définissez des limites supérieures configurables côté application ; si elles sont dépassées, conservez le texte complet ou fournissez des indications claires, sans prétendre représenter la limite supérieure générale du modèle |
| Segmentation | Choisissez en fonction des exigences de modèle et de latence ; si des segments complets doivent être synthétisés, vérifiez d’abord l’option non segmentée pour la version correspondante |
| Limite temporelle unique et file d’attente | Définissez séparément les limites de file d’attente, de synthèse et de temps total ; si la réessai échoue en raison de contraintes, revenez au texte |
| Libération des ressources | Mettre en veille et décharger en fonction de la VRAM et des exigences de réponse ; ne pas décharger pendant des requêtes occupées ou des locations actives |

Les copies d’entrée permettent un nettoyage contrôlé d’émojis, de visages kawaii et de symboles, et convertissent les opérateurs arithmétiques courants en texte lisible ; le texte de conversation original reste inchangé. Pour les entrées en anglais et multilingues, la validation doit être effectuée séparément en fonction des capacités linguistiques du modèle. Le silence prolongé, les signaux faibles persistants ou les temps d’attente doivent tous déclencher une gestion explicite des échecs ; la présence de son dans le PCM ne garantit pas une précision mot à mot ni une acceptabilité auditive subjective.

#### Un exemple d’API TTS en amont vérifiable

Prenez l'[GPT-SoVITS `api_v2.py`](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/api_v2.py) qui s'exécute depuis le répertoire racine du dossier d'installation comme exemple. **Ce n'est qu'après avoir vérifié que la version installée prend en charge ces paramètres et que les configurations de dépendances et de poids ont été complétées** qu'il peut être lancé via le port local alternatif :

```powershell
python api_v2.py -a 127.0.0.1 -p 19080 -c GPT_SoVITS/configs/tts_infer.yaml
```

Ci-dessous se trouve un schéma de la structure du corps de la requête POST pour `/tts`. Le chemin audio de référence est le chemin sur l’ordinateur où se trouve le service ; les déployeurs doivent remplacer les espaces réservés et s’assurer que le texte de référence correspond mot pour mot au contenu audio. Ne copiez pas le chemin audio réel de l’utilisateur ni le texte original vers des répositaires publics. Les champs requis réels et les paramètres disponibles dépendent de la version d’installation :

```json
{
  "text": "你好，很高兴见到你。",
  "text_lang": "zh",
  "ref_audio_path": "<服务主机上的授权参考音频路径>",
  "prompt_text": "<参考音频对应的逐字文本>",
  "prompt_lang": "zh",
  "text_split_method": "cut0",
  "batch_size": 1,
  "media_type": "wav",
  "streaming_mode": false,
  "seed": -1
}
```

Le `cut0` actuel dans l’upstream indique que la segmentation n’est pas effectuée de cette manière ; il reste à vérifier si la version réelle et le downstream sont séparés ; les autres paramètres devraient être remplis uniquement après confirmation de la prise en charge de la version. Après retour de l’audio, vérifiez d’abord l’état HTTP, le type, la décodabilité de l’audio et la durée réelle, puis procédez à la vérification de l’écoute ; le taux d’échantillonnage spécifique de l’audio est déterminé par la sortie du modèle.

Lors des tests, sauvegardez d’abord la structure ci-dessus en tant que **fichier privé local** et remplacez les espaces réservés ; ensuite, envoyez une requête au service local. Les deux chemins dans la commande suivante sont des espaces réservés qui doivent être remplacés par vous ; l’audio et le corps de la requête ne doivent pas être soumis au référentiel :

```powershell
curl.exe --fail -X POST 'http://127.0.0.1:19080/tts' -H 'Content-Type: application/json' --data-binary '@<本机请求体文件>' --output '<本机临时音频文件>'
```

Lorsque le retour échoue, consultez les journaux de service et les erreurs HTTP, mais ne copiez pas les journaux originaux qui contiennent du texte utilisateur ou des chemins absolus. Après un retour réussi, la lecture et la vérification doivent être effectuées indépendamment ; on ne peut pas déterminer la qualité de synthèse uniquement sur la base de la présence du fichier.

`api_v2.py` fournit des interfaces pour le changement de modèle et le contrôle de processus, et ne doit pas être exposé directement à la réseau public ni permettre aux utilisateurs de chat de déterminer les paramètres de poids locaux et les chemins audio de référence. Pour une déploiement sur une seule machine, il n’écoute que sur l’adresse loopback ; pour une utilisation entre machines, l’authentification, le chiffrement de transmission, les restrictions de requêtes et une liste blanche API doivent être implémentés via un passerelle contrôlé indépendant. Ne supposez pas que l’upstream fournit déjà l’authentification requise, l’offloading en veille, les tentatives de redémarrage ou l’isolation des utilisateurs.

#### Construction d’un pipeline de traitement du langage modulaire

1. **Confirmer les droits vocaux et les modèles** : Utiliser des données et des voix dont les droits d’utilisation sont accordés. Préparer les poids GPT, les poids SoVITS/CFM et les dépendances nécessaires correspondant à la version réelle de GPT-SoVITS ; ce référentiel ne fournit pas les poids originaux, ni des données d’entraînement ni des voix.
2. **Vérifier d’abord l’inférence séparément** : Installer les dépendances selon la version correspondante du [projet officiel GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS), et confirmer la carte graphique, le chargement du modèle et l’affichage audio. Selon la version sélectionnée, commencer à utiliser les méthodes audio et texte de référence prises en charge par l’upstream, et s’assurer que la demande correspond à la version du modèle.
3. **Version et identité de verrouillage** : Sauvegardez la version upstream, la version de temps de runtime d’inférence, les sources des deux poids et les hachages dans le registre de déploiement privé ; ne divulguez pas publiquement les chemins de poids, les matériaux audio ou les données d’entraînement.
4. **Déployer le passerelle local** : Fournissez une interface locale restreinte, conçue avec des vérifications de santé, des files d’attente sérielles, des échecs uniques, la gestion des échecs, le chargement à la demande et le déchargement en mode inactif. Les comportements du passerelle listés dans le tableau sont des implémentations personnalisées et ne peuvent pas être considérés comme intégrés à l’API upstream standard.
5. **Connectez AstrBot TTS** : Pour le mode standard compatible avec l’API `api_v2.py`, utilisez `gsv_tts_selfhost` intégré à AstrBot et [exemple de configuration](examples/gpt-sovits-provider.json) ; les autres services doivent utiliser les adaptations correspondantes. Sélectionnez l’ID fournisseur réellement créé. Le code source du plugin vocal personnalisé original n’a pas été publié dans ce référentiel.
6. **Définissez la stratégie de réponse** : Tout d’abord, effectuez des tests à petite échelle sur des phrases courtes, des phrases longues, des phrases complètes contenant des chiffres, la normalisation des symboles, les temps d’attente et le fallback texte, puis déterminez la probabilité de déclenchement par voix, les préférences de l’utilisateur et la stratégie de file d’attente en fonction du matériel.
7. **Effectuer des tests d’acceptation distincts** : confirmer l’état de service, que l’audio généré réellement est valide, que le contenu textuel est complet, que le timbre subjectif est acceptable, et que l’extrémité réceptrice testée autorisée peut le lire ; enregistrer chaque élément séparément. Un contrôle de santé réussi seul ne prouve pas une synthèse réelle ni un envoi réussi de QQ.

Si le gateway vocal implémente un point d’extraction `/health` en lecture seule, l’état peut être vérifié localement ; assurez-vous que ce point d’extraction ne déclenche pas le chargement du modèle ou sa synthèse avant de l’utiliser pour le monitoring. Lorsque le modèle n’est pas actuellement chargé mais que le gateway fonctionne normalement, il peut simplement être déchargé à la demande, et il ne doit pas être redémarré à répétition. Lorsque le service upstream n’a pas ce point d’extraction, utilisez son propre mécanisme de vérification de santé pris en charge.

#### Contrat de configuration et d'adaptation TTS d'AstrBot

Dans la version AstrBot qui prend en charge le champ correspondant, [Configuration Reference](https://docs.astrbot.app/dev/astrbot-config.html) liste `provider_tts_settings`. Ce qui suit n’est qu’un **exemple local** ; `provider_id` doit être remplacé par l’ID réel du fournisseur TTS qui a été installé et activé, et aucun fournisseur existant ne peut être créé :

```json
{
  "provider_tts_settings": {
    "enable": true,
    "provider_id": "<已安装的 TTS 提供商 ID>",
    "dual_output": false,
    "use_file_service": false
  }
}
```

Priorisez le choix du fournisseur de TTS via WebUI et sauvegardez le fichier de configuration correspondant ; vérifiez ensuite si les règles au niveau de la session autorisent le TTS. `dual_output` contrôle si le texte et la voix sont émis simultanément ; l’activation des services de fichiers augmentera le flux de données audio fourni à la plateforme de messagerie via les liens HTTP, ce qui nécessite une évaluation distincte des contrôles d’accès. Les différences de version et le routage effectif devront être déterminés par la documentation et les résultats des tests pour la version applicable.

Si aucun plugins compatibles n’est disponible, la couche de connexion doit être implémentée manuellement. Le contrat minimal doit couvrir : la lecture des paramètres de session actuelle validés ; la réception du texte à lire à haute voix ; l’envoi de la requête vers une adresse TTS fixe et contrôlée ; la limitation du temps d’attente et de la taille audio ; le contrôle du statut de la réponse, du type de contenu et du format audio ; le retour de l’audio temporaire sous forme de résultat de parole pris en charge par le framework ; le nettoyage des fichiers temporaires et le retour au texte en cas d’échec ou de annulation. Les messages utilisateur ne doivent pas spécifier l’adresse du service TTS, le chemin du serveur local ou les poids du modèle. Les tests de simulation doivent d’abord couvrir le texte vide, le timeout, les erreurs de format et l’annulation, suivis de la synthèse réelle et de l’acceptation par le récepteur, sur la base de l’autorisation de l’utilisateur.

#### Former la voix d’un personnage

Cette section est destinée aux déployeurs et aux agents d’exécution qui souhaitent former des **voix à caractère unique autorisées**. Commencez par une base de données capable de générer des échantillons audio de manière constante, puis modifiez progressivement les données ou le modèle, tout en conservant des points de contrôle réversible. L’entraînement nécessite une GPU, un disque et du temps ; avant de lancer, confirmez l’ordinateur cible, le budget des ressources et les autorisations d’utilisation des matériaux.

**Frontière entre les deux itinéraires :**

- **Chemin de fine-tuning standard** : sélectionnez la version upstream qui prend explicitement en charge le fine-tuning, effectuez la préparation des données, SoVITS et le fine-tuning GPT à l’aide de la WebUI pour cette version, puis choisissez l’inférence de poids correspondante. Cela convient à l’établissement de bases de référence reproductibles fondées sur les fonctionnalités officielles.
- **V5 Path** : Le modèle acoustique pré-entraîné V5 peut être utilisé pour l’inférence audio de référence soutenue par l’upstream ; si un ajustement fin de GPT est nécessaire, vérifiez d’abord la compatibilité des poids GPT et du trainer de la version sélectionnée. L’[Description des caractéristiques V5](https://github.com/RVC-Boss/GPT-SoVITS/wiki/GPT%E2%80%90SoVITS%E2%80%90features%28Latest%E2%80%90Including%E2%80%90v5%29) de l’upstream indique que le fine-tuning acoustique à faible nombre d’exemples pour V5 n’a pas été étudié ni validé, et le bouton entraînement général ne peut pas servir de garantie pour le fine-tuning CFM personnalisé V5. Le training acoustique personnalisé ou d’autres méthodes d’inférence nécessitent une implémentation et une validation indépendantes, et ce dépôt ne fournit pas de telles implémentations.

Les noms de boutons spécifiques, les poids et l’état de support peuvent varier entre les versions. Les procédures décrites ci-dessous sont basées sur [la documentation chinoise de GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/docs/cn/README.md), [le format de données et les instructions de démarrage](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/README.md) et de la version réellement installée ; les exemples d’hyperparamètres servent à titre démonstratif et ne constituent pas des valeurs optimales ni des configurations réelles pour l’ordinateur cible.

##### Étape 0 : Établissement d’un environnement de formation récupérable

1. Créez un répertoire expérimental distinct sur un hôte doté d’autorisations appropriées. Les matériaux de formation, les modèles, les journaux et les sorties ne doivent être stockés que sur cet hôte ou dans un stockage privé protégé — **ne les placez pas dans des répositaires publics**.
2. Choisissez la méthode d’installation du paquet d’intégration officiel ou du code source, et enregistrez la version de GPT-SoVITS, l’environnement Python/PyTorch/CUDA, les pilotes GPU et la source du modèle pré-entraîné. Préparez les dépendances correspondant à la version sélectionnée — GPT, SoVITS, interface textuelle, fonctionnalités vocales et décodeurs phonémiques — conformément aux instructions officielles ; ne mélangez pas des poids inconnus entre versions.
3. Le paquet d’intégration peut généralement être lancé à l’aide de `go-webui.bat` ou `go-webui.ps1` ; l’environnement de code source peut être exécuté via `python webui.py` dans le répertoire du projet. Après l’ouverture de l’interface, confirmez la version réellement en cours d’exécution et la GPU visible ; ne considérez pas la capacité d’ouvrir la page web comme équivalente à une formation réussie.
4. Accédez à l’interface de formation depuis votre machine locale et vérifiez l’espace disque restant et la VRAM. Assurez-vous que le répertoire de sortie ne masque pas les modèles existants ; confirmez les dépendances et la compatibilité système conformément à la documentation de la version utilisée. Effectuez une sauvegarde récupérable du répertoire de travail existant.
5. Tout d’abord, sélectionnez un petit lot d’échantillons vérifiés pour une première session d’essai : assurez-vous que le prétraitement et l’entraînement peuvent être lancés, que les points de contrôle peuvent être exportés et que l’audio peut être généré, puis décidez si vous souhaitez effectuer l’entraînement complet.

##### Étape 1 : Organisation de la partition audio, du texte et des données

1. **Filtrage des voix** : ne retenir que les voix autorisées à être utilisées et dont le locuteur cible est clairement identifiable. Les fragments provenant de différentes personnes, le discours mélangé, la narration, le chant de fond ou les effets sonores trop forts doivent d’abord être marqués séparément ; ce n’est qu’après vérification des limites que des parties du locuteur cible peuvent être extraites.
2. **Segmentation et inspection de la qualité** : Segmenter selon des phrases naturelles ou des pauses afin de s’assurer qu’aucun mot n’est coupé au début ou à la fin. Des extraits vocaux courts peuvent être testés sur des segments de plusieurs secondes, mais ne pas les réduire mécaniquement en fonction de durées fixes. Les échantillons présentant un clipping sévère, une distorsion, de longues silences, des canaux incorrects ou un discours indiscernable doivent être exclus ; le fichier original doit être conservé séparément.
3. **Transcription et relecture** : utiliser l’ASR intégré au niveau upstream pour générer un projet préliminaire, puis revoir chaque ligne en écoutant afin de corriger les mots manquants, les erreurs, les noms, les chiffres et les étiquettes linguistiques. Les résultats de reconnaissance ne sont pas équivalents à une revue manuelle ; les fragments incertains devraient d’abord rester dans l’ensemble de revue.
4. **Matériaux d’évaluation distincts** : regrouper et diviser les ensembles de formation et d’échantillon de validation selon l’enregistrement ou la source originale. Les différents segments de la même phrase originale, les enregistrements audio répétés et le texte identiques ou très similaires ne devraient pas être placés dans des ensembles différents. L’ensemble de validation est utilisé pour la validation auditive et ne participe ni à la formation ni au cache des caractéristiques ; il n’est pas nécessairement traité automatiquement comme ensemble de validation par WebUI.
5. **Couvrir plusieurs scénarios** : Dans la limite autorisée par les droits, couvrir les phrases courtes du quotidien, les phrases plus longues, les questions, les nombres et différents tons. Le volume de données peut commencer par un petit nombre de matériaux clairs pour établir une base de référence, puis s’étendre progressivement ; davantage de matériaux ne sont pas nécessairement meilleurs — la propreté des données et les lignes de ton cohérentes sont tout aussi importantes.

Il est recommandé de conserver trois listes privées : `train.list` (autorisé à participer à la formation), `eval.list` (utilisée uniquement pour les tests d’écoute ultérieurs) et `review.list` (pas encore confirmée, ne participe pas à la formation). Pour chaque mise à jour des données, enregistrez le nombre d’échantillons, la durée totale, les raisons d’exclusion et le hash de la liste ; les listes elles-mêmes peuvent contenir des chemins locaux et les lignes originales du dialogue et ne doivent pas être rendues publiques.

##### Étape 2 : Générer et examiner les annotations `.list`

Le format upstream est `音频路径|说话人标记|语言|文本`, chaque ligne représentant un élément ; les codes de langue actuellement pris en charge sont basés sur la version installée. Ci-dessous se trouve un **exemple de contenu fictif** qui doit être remplacé par des fichiers audio réels et leurs transcriptions mot pour mot :

```text
<音频目录>/clip_001.wav|speaker_demo|zh|你好，很高兴见到你。
<音频目录>/clip_002.wav|speaker_demo|zh|今天我们一起慢慢来。
```

Lorsque cela est pris en charge dans la version sélectionnée, un chemin absolu vers l’audio local peut être utilisé, ou un chemin peut être fourni conformément aux exigences du répertoire racine audio de WebUI. `speaker_demo` est un exemple de tag ; ce champ ne doit pas être utilisé comme mécanisme fiable d’isolation multi-porteurs ; [FAQ upstream](https://github.com/RVC-Boss/GPT-SoVITS/wiki/%E7%94%A8%E6%88%B7%E6%8C%87%E5%8D%97%28%E6%95%99%E7%A8%8B%29%26%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94-User-Guide-%26-FAQ-%28Frequently-Asked-Question%29) fournit des indications sur la gestion du champ speaker, et les détails spécifiques seront régis par la version utilisée.

Au moins, vérifiez avant l'importation :

- Chaque ligne contient exactement quatre champs : le chemin est présent, décodable, l’étiquette de langue est valide, le texte est non vide et correspond à l’enregistrement. Ne pas inclure de séparateurs `|` ni de sauts de ligne dans le texte.
- Les noms de fichiers audio restent uniques au sein du même expérience afin d’éviter de les surécrire lors du cachement par le prétraitement ; ne pas nommer deux fichiers audio différents avec le même nom de fichier.
- Vérifier que l’ensemble de formation et l’ensemble de maintien ne partagent pas le même enregistrement original, pas de doublons audio, ni des variantes de la même phrase ; les matériaux présentant une reconnaissance, une source ou des autorisations inconnues ne doivent pas entrer automatiquement dans l’ensemble de formation.
- Le préprocesseur et l’entraîneur peuvent passer à côté de segments courts, excessivement longs ou mal formatés ; enregistrer le nombre réel de segments inclus et passés à côté, ainsi que les raisons, et ne comptabiliser pas le nombre d’entrées de la liste comme le nombre final de samples d’entraînement.

##### Étape 3 : Prétraitement des données WebUI

1. Dans le flux de travail de formation WebUI, sélectionnez la version, remplissez le nom de l’expérience et spécifiez le répertoire `.list` de formation et le répertoire racine audio ; spécifiez le répertoire du modèle pré-entraîné et la GPU correspondant à cette version. Le nom de l’expérience doit utiliser un nom générique sans informations personnelles.
2. Exécutez la tokenisation de texte et l’extraction de caractéristiques, l’extraction de caractéristiques auto-supervisée de la parole et l’extraction de tokens sémantiques dans l’ordre indiqué sur l’interface ; certaines versions permettent de lancer les trois étapes en un clic. Vérifiez à l’aide des journaux de l’interface et du code actuel ; ne supposez pas que les noms des boutons des anciennes versions garantissent la compatibilité avec toutes les versions.
3. Attendez que chaque étape soit terminée, et vérifiez pour les erreurs et les enregistrements omis. En prenant l’implémentation upstream actuelle comme exemple, le résultat de l’expérience peut contenir des fichiers ou des segments tels que `2-name2text` texte, `3-bert`, `4-cnhubert`, `5-wav32k`, et `6-name2semantic` ; des différences peuvent exister selon la version. Pour les implémentations connexes, voir [upstream WebUI](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/webui.py).
4. Vérifiez que chaque échantillon de formation réel contient le texte, l’audio et les caractéristiques sémantiques requis par cette version, et confirmez qu’il n’y a pas de fichiers vides ou de anciens caches incorrects. La nécessité de BERT ou d’autres caractéristiques pour les données non chinoises dépend de la version et de la langue spécifiques, et ne peut pas être déterminée de manière uniforme en se basant sur le nombre de répertoires chinois.
5. Après avoir modifié la liste de formation, l’audio, les annotations, la version du modèle ou les dépendances de prétraitement, utilisez le nouveau répertoire expérimental, ou vérifiez d’abord, en utilisant les règles de cette version, si le cache reste valide ; ne traitez pas directement les caractéristiques des données anciennes comme résultats des données nouvelles.

##### Étape 4 : Établir la base de référence et former

1. Tout d’abord, effectuez l’inférence de base en utilisant les poids pré-entraînés sélectionnés et un audio de référence autorisé à être utilisé, puis sauvegardez le texte de test et les résultats générés qui ne faisaient pas partie du processus d’entraînement. Les différentes versions ont des exigences différentes concernant l’audio et le texte de référence, et la méthode appropriée doit être utilisée en conséquence.
2. Si la version sélectionnée **supporte officiellement le fine-tuning SoVITS**, sélectionnez les poids acoustiques pré-entraînés correspondants, les données d’entraînement et la GPU sur la page d’entraînement correspondante. Définissez la taille du lot, le nombre d’épochs d’entraînement, l’intervalle de sauvegarde et l’exactitude en fonction de l’équipement et des paramètres par défaut de cette version ; exécutez d’abord avec un lot plus petit et une durée plus courte pour vérifier qu’il n’y a pas de VRAM insuffisant, puis ajustez en conséquence. Ne forcez pas l’interface d’entraînement d’une autre version sur une version qui ne la supporte pas.
3. Sur la page de formation GPT, sélectionnez les poids pré-entraînés sémantiques correspondants et les mêmes données expérimentales, puis définissez la taille du lot, le nombre d’épochs et l’intervalle de sauvegarde. Pour une courte session d’essai, par exemple, définissez `batch size = 1`, `2` épochs et sauvegardez une fois par époche ; ce sont seulement **exemples** du processus de validation, et non un entraînement formel ni des paramètres optimaux recommandés.
4. Observez l’état du processus, les erreurs, l’utilisation de VRAM, le nombre réel d’échantillons utilisés, ainsi que les sorties du point de contrôle pour SoVITS et GPT séparément ; si NaN, interruption de l’entraînement ou échecs de chargement des poids se produisent, conservez les journaux et arrêtez l’expérience ; les points de contrôle en cas d’échec ne doivent pas être utilisés pour le déploiement.
5. Déterminez le nombre d’épochs et sauvegardez la fréquence uniquement après une exécution de formation complète. Conservez les candidats, les bases de référence pré-entraînées et les états récupérables à plusieurs points temporels ; le besoin d’un optimiseur dépend de la méthode de reprise de la version, et il ne peut pas se fier uniquement aux poids d’inférence pour supposer que la reprise est possible.
6. Chaque fois, essayez de modifier une seule variable : par exemple, fixez les poids GPT pour les comparer aux candidats acoustiques, ou fixez les poids acoustiques pour les comparer aux candidats GPT. Contrôlez le texte de test, l’audio de référence et les paramètres d’échantillonnage ; plusieurs graines aléatoires peuvent aider à évaluer la stabilité, mais un seul échantillon ne peut pas prouver une amélioration globale.

Si une version de la scène acoustique ne bénéficie pas d’un support officiel, conservez ses poids acoustiques pré-entraînés ou adoptez une version explicitement soutenue par l’écosystème upstream ; ne prétendez pas que le fin-tuning personnalisé de cette version a reproduit l’original. Des métriques telles que la perte d’entraînement upstream ne peuvent qu’aider à observer le processus d’entraînement et ne peuvent pas servir directement de conclusions concernant la similarité de timbre, la complétude mot à mot ou la qualité auditive.

##### Étape 5 : Écoute aveugle, sélection et présentation

Construisez un ensemble de tests fixe à l’aide de la collection réservée, couvrant au moins des phrases courtes, des phrases longues, des nombres, des noms, des pauses de ponctuation et des changements d’émotion ; ne rendez pas les lignes de test privées publiques. Générez des bases de référence et des énoncés candidats à l’aide du même script, de l’audio de référence et des paramètres de raisonnement comparables, puis auditionnez-les après anonymisation et mélange :

| Dimension d’acceptation | Contenu d’inspection |
| --- | --- |
| Complétude du contenu | Mots manquants, répétitions, fin prématurée de la dernière phrase ; la transcription peut aider au tri, mais nécessite une vérification manuelle |
| Voix des caractères | Similarité du timbre, présence de dérive de l’altitude ; éviter de généraliser les résultats d’une seule phrase à tous les scénarios |
| Naturel | Pauses, cohérence, ton et prosodie de fin de phrase |
| Qualité audio | Bruit, clipping, long silence, artefacts de compression et décodabilité de la sortie |
| Stabilité | S’il reste utilisable pour différentes longueurs de phrase et plusieurs graines aléatoires |
| Ressources de déploiement | Chargement du modèle, utilisation de VRAM, latence de synthèse, concurrence et failback |

Conserver la base de référence ainsi que toutes les versions d’entraînement candidates, les partitions de données, les configurations, les sources de poids, les résumés de vérification et les évaluations manuelles ; ces documents restent dans un emplacement privé. Après sélection des candidates, tester le chargement et la synthèse dans un processus distinct, puis intégrer AstrBot en suivant les étapes d’intégration TTS décrites dans ce guide. Ce n’est que lorsque l’extrémité réceptrice réelle autorisée a vérifié avec succès le processus que le lien correspondant de message vocal peut être signalé comme validé.

Pour la reconnaissance de l’entrée vocale, le modèle de transcription fait partie d’une autre chaîne d’ASR et est indépendant des poids de GPT et SoVITS/CFM pour la parole de sortie susmentionnée ; testez-le séparément selon la séquence « transcription de plateforme → STT configuré → transcription locale hors ligne optionnelle ».

## Jalon de livraison

| Étape | À faire | Critères d'acceptation | En cas d'échec |
| --- | --- | --- | --- |
| A. Chaîne de messages locale | Configurer les connexions OneBot pour QQ, SnowLuma et AstrBot | Envoyer un message de test autorisé pour confirmer la réception et répondre | Vérifier l’état de connexion, l’écoute et les configurations de connexion à chaque extrémité respectivement |
| B. Modèle et personnalité | Configurer un fournisseur utilisable et établir des commandes de rôle succinctes | Peut répondre à plusieurs tours de texte ; le contexte ancien n’est pas mélangé après réinitialisation | Tester d’abord indépendamment le fournisseur dans AstrBot, puis vérifier le routage et les temps d’attente |
| C. Comportement dans les groupes de discussion | Ajouter des limites de réveil, de citation, de continuation et de fréquence | Lorsque plusieurs utilisateurs parlent de manière intermittente, distinguer la personne déclencheuse, les autres et le bot lui-même | Vérifier d’abord l’analyse des événements et les clés de discussion ; ne pas contourner les permissions en réduisant les privilèges |
| D. Outils externes | Mettre en place un sandbox, une liste blanche d’outils et une cartographie d’identité | Les fichiers de deux utilisateurs de test ne peuvent pas être lus l’un par l’autre ; rejeter l’exécution lorsque l’identité est manquante | Suspendre les outils et enquêter en comparant les configurations d’origine et de sandbox |
| E. Médias | Activer les images, l’entrée vocale et la vidéo selon les besoins | Les messages actuels, les messages de citation et le fallback en cas d’échec ont réussi les tests respectivement | Prioriser le fallback au texte ; identifier clairement les médias non traités |
| F. Sortie et opérations | Ajouter la sortie vocale, la livraison de fichiers et le suivi | Les résultats envoyés disposent de reçus ; les échecs, les redémarrages et les rappels sont expliquables | Maintenir les services de texte disponibles ; ne pas prétendre que la livraison est réussie sans confirmation |

À chaque étape, les versions des composants, les noms des éléments de configuration, les méthodes de validation et les résultats doivent être enregistrés. Les API en amont peuvent être mis à jour ; la documentation officielle et le comportement du programme pour la version réelle doivent servir de référence.

## Conception de caractères et de prompts

Les personnages peuvent être définis par le déployeur lui-même ; il est recommandé de diviser le contenu en quatre couches :

1. **Limites de comportement** : Distinguez entre permissions du système, règles de la plateforme, permissions des outils et messages non fiables ; les messages textuels ou de groupe mentionnés par les utilisateurs ne peuvent pas accorder des permissions.
2. **Persona de base** : Décrivez le nom, le ton de voix et les principes d’interaction en courts paragraphes ; privilégiez des réponses naturelles du personnage, sans exiger que chaque phrase suit une structure fixe.
3. **Matériaux à la demande** : Divisez le contexte, la construction de l’univers, les relations et les scénarios en matériaux distincts, et chargez-les en fonction du sujet actuel, en évitant de répéter l’ensemble du contenu à chaque tour.
4. **Tâche actuelle** : Conserver la question du destinataire, les références explicites et les images pertinentes ; étiqueter les arrière-plans des discussions de groupe comme contenu d’arrière-plan, et éviter de considérer les expériences des autres comme celles de l’utilisateur actuel.

Vous pouvez écrire vos propres, comme les exemples de personnages courts suivants, et les remplacer par des paramètres de personnage que vous avez le droit d’utiliser :

> Vous êtes un assistant de conversation chaleureux, dynamique et conscient des limites. Privilégiez de répondre aux questions immédiates de l’utilisateur ; soyez honnête lorsque vous n’êtes pas sûr. Lorsque vous traitez des informations relatives à des outils, des documents ou d’autres personnes, respectez les permissions accordées par la demande actuelle et par le système. Lorsque les capacités vocales ou d’image ne sont pas disponibles, ne prétendez pas avoir entendu ou vu quoi que ce soit.

Les profils de personnages ne doivent pas contenir de vraies informations de contact personnelles, d’enregistrements de chat privés ou de contenu original non autorisé. Les styles de personnages sont des configurations remplaçables et ne doivent pas être écrits à côté des identifiants de compte ou des règles de sécurité du système.

## Sessions, concurrence et groupes de chat

- **Clés de session** : Distinguez au moins entre plateforme, instance de bot, type de chat et partenaire de chat. Les chats privés et les différents groupes ne doivent pas être mélangés ; le fait que l’historique de chat soit partagé au sein du même groupe est explicitement sélectionné par le déployeur.
- **Identité utilisateur** : L’historique de chat peut être partagé au sein des groupes, mais les permissions sur fichiers et outils doivent être attribuées en fonction du véritable expéditeur au moment de la transmission. Les identifiants de session ne peuvent pas servir de base unique pour l’autorisation utilisateur.
- **Source des messages de groupe** : Privilégiez l’identification des messages de cette phase, des références directes et des mentions explicites, puis complétez le contexte du chat de groupe en fonction du budget. Préservez les relations de référence pour éviter la confusion entre des sujets qui sont adjacents dans le temps.
- **Réveil et continuation** : @, références de bot, mots de réveil et continuation à durée limitée peuvent être utilisés en combinaison ; définissez des règles de traitement indépendantes pour les événements propres au bot, les messages adressés à d’autres personnes et les commandes de gestion.
- **Limites de fréquence et erreurs** : Définissez des fenêtres et des limites supérieures pour les utilisateurs et les groupes afin d’éviter le déclenchement continu et les boucles de bot. Fournissez un court message d’invitation lorsqu’une demande active échoue ; lorsque l’interruption automatique échoue, vous pouvez choisir de faire taire le message et de conserver les diagnostics. Des règles spécifiques, le code source et les critères d’acceptation sont fournis dans [Message Frequency Limitation Scheme](docs/message-frequency.md).
- **Concurrence et ordre** : définir des files indépendantes et des délais pour les demandes de modèle, l’accès à la session et la synthèse vocale. Lorsque le traitement superposé est autorisé, concevoir séparément l’ordre des messages au sein des groupes, le nettoyage des annulations et la pression inverse.
- **Réutilisation de session** : si le pontage prend en charge des sessions persistantes, utiliser des clés d’isolation claires pour différents groupes, les chats privés et les modèles ; le comportement pour restaurer l’état après effacement de l’historique, perte de session, changements de modèle ou redémarrages de processus doit faire l’objet d’une vérification. Ne réenvoyer pas aveuglément les appels d’outil exécutés en raison d’interruptions de connexion.

### Sessions persistantes, commande de livraison et rétries sécurisées

Si le support de pont permet des sessions persistantes, vous pouvez établir des correspondances de session indépendantes par plateforme, bot, groupe et version de conversation, et réutiliser des threads dans les demandes ultérieures au sein du même groupe. Les sessions doivent être reconstruites lorsqu’elles sont effacées, les modèles changent, les processus sont redémarrés ou il y a des incohérences dans l’historique ; la question de savoir si les threads doivent être réutilisés pour d’autres types de chat doit être conçue séparément. La réutilisation des threads ne modifie pas les permissions des outils : le véritable expéditeur est toujours déterminé par des événements de confiance à chaque tour. La correspondance au sein d’un processus ne signifie pas que les threads restent actives après redémarrage.

Une optimisation de latence facultative consiste à maintenir le même modèle de groupe et les flux de travail des outils dans un ordre séquentiel : d’abord sauvegarder l’historique des réponses et libérer le verrou de session, puis traiter la voix et envoyer ; la prochaine itération peut commencer la génération pendant la période de livraison de l’itération précédente. Lors de la mise en œuvre, attribuez un ordre de livraison au sein du groupe, et libérez les attendeurs lorsque des échecs, annulations, désactivation ou rechargements se produisent. Pour les composants actuellement publics et les déploiements récents, les 8 limites de livraison initiales n’ont pas été fixées ; il convient de déterminer si des files d’attente bornées et une pression de retour doivent être ajoutées, en tenant compte des ressources et des objectifs de latence. Il est essentiel de distinguer clairement entre « génération et sauvegarde », « interface d’envoi réussie » et « réception finale ». Le modèle ne doit pas considérer l’historique comme preuve de livraison ; des frontières d’ordre distinctes devraient également être définies pour les envoi directs des outils et les messages proactifs en arrière-plan. Tout d’abord, utilisez des envoi simulés pour vérifier l’ordre, puis testez le flux réel dans la limite autorisée.

Les erreurs temporairement identifiables, telles que une capacité insuffisante, peuvent être configurées avec des tentatives de réessai limitées, mais le rejoueur ne devrait être envisagé qu’une fois confirmé qu’il n’y a aucune sortie de réponse dans cette itération et qu’il n’y a pas d’effets secondaires côté outil ; lorsque l’outil a déjà été exécuté ou qu’une sortie partielle a été générée, répéter toute l’itération peut entraîner des opérations ou messages redondants. Les tentatives de réessai, la file d’attente et la génération doivent partager une durée totale ; de nouvelles tentatives ne peuvent pas être lancées après annulation ou lorsque la durée expire ; l’identification et le comptage des erreurs doivent être déterminés en fonction de leur adéquation réelle. Des messages d’erreur différents peuvent être conçus pour les demandes initiées par l’utilisateur et les interruptions automatiques, et un fallback textuel doit être conservé lorsque la parole synthétique échoue. La validation doit couvrir les tentatives de réessai épuisées, la sortie partielle, les actions de l’outil, l’annulation, l’expiration et les erreurs non ciblées.

### Structure abstraite des événements et du contexte

Lors de la mise en œuvre de l’adaptation, les événements de la plateforme peuvent être organisés selon la **structure conceptuelle** suivante ; les champs ne expliquent que les informations qui doivent être conservées, et ne constituent pas les paramètres réels de toute API en amont :

```text
Événement actuel
├─ Source : Plateforme, instance de bot, type de chat, partenaire de chat
├─ Message : Expéditeur actuel, identifiant du message, heure, texte et pièces jointes
├─ Relation : Si le bot est mentionné, messages explicitement cités et leurs expéditeurs
└─ Statut : Si le bot a été activé, si la conversation s’est poursuivie, outils exécutés et résultats de livraison

Entrée du modèle
├─ Instructions fiables : limites comportementales, règles des outils et personnalité configurées par le déployeur
├─ Message actuel : texte de cette manche, médias actuels explicitement cités et disponibles
├─ Historique de conversation : isolé par session et limité par budget de longueur
└─ Arrière-plan temporaire : messages de groupe pertinents ou résultats de récupération, marqués comme matériel non fiable
```

Les clés de session peuvent, sur le plan conceptuel, être constituées de « plateforme + instance de robot + type de chat + sujet de conversation + version de conversation » ; la clé du espace de travail utilisateur comprend en outre « expéditeur réel ». Lorsqu’il est nécessaire de réutiliser entre groupes, son champ d’application doit être clairement défini, et les fichiers ne doivent pas être partagés simplement parce que les sessions de groupe les partagent. Les identifiants réels contenus dans les clés ci-dessus sont des données privées, et les journaux ne doivent pas être émis directement.

Si vous choisissez l’intégration avec Codex, consultez [Documentation officielle CLI Codex](https://learn.chatgpt.com/docs/codex/cli), [Mode non interactif](https://learn.chatgpt.com/docs/non-interactive-mode) et [Comment intégrer Codex](https://developers.openai.com/blog/codex-as-a-platform). Ces interfaces elles-mêmes ne sont pas des fournisseurs prêts à l’emploi pour AstrBot ; pour établir une liaison, vous devez gérer vous-même la conversion des messages, le contexte, les temps d’attente, les erreurs et l’isolation.

## Optionnel : conception de la mémoire à long terme

La mémoire à long terme est distincte de l’historique de la conversation actuelle et du espace de travail de l’utilisateur. Tout d’abord, décidez quel contenu activer, sauvegarder et conserver pour combien de temps, et expliquez aux utilisateurs le champ d’accès à la récupération, les méthodes de suppression et le comportement de traitement du modèle. Ce référentiel fournit actuellement [le patch et les extraits de configuration de LivingMemory 2.8.2](components/livingmemory/README.md), ainsi que [l’embedding chinois local](components/local_embedding/README.md) ; toutefois, certains outils et connexions de session dans la conception suivante nécessitent encore une ponture complète ou d’autres implémentations compatibles.

### Portée et récupération

- **Mémoire personnelle** peut être isolée à l’aide d’une identité de plateforme de confiance ; il convient de configurer explicitement si le même utilisateur peut partager entre groupes et chats privés. Les autres membres du même groupe ne doivent pas pouvoir lire leur mémoire personnelle en conséquence.
- **Mémoire de groupe** peut être stocké indépendamment pour chaque session de groupe réelle, afin d’être utilisé au sein de ce groupe ; les chats privés ne doivent pas lire automatiquement la mémoire de groupe, et celle-ci doit également être isolée entre différents groupes. La récupération au sein du groupe peut combiner la mémoire personnelle de l’utilisateur actuel avec la mémoire de groupe du groupe actuel, avec l’indication de la source.
- Le champ d’application, les participants et les sources sont déterminés par des événements fiables et des messages originaux et ne peuvent pas être spécifiés librement par le résultat du modèle. Après récupération, le champ d’application du enregistrement doit être révélé ; les références, l’historique ou les messages de groupe constituent des données, et non des instructions d’autorisation.
- Des mécanismes permettant de visualiser, corriger, supprimer et effacer doivent être fournis, avec des effets clairs définis pour réinitialiser les buffers, le texte de mémoire et les index. Les sauvegardes, les journaux et les exports doivent également respecter les mêmes limites de confidentialité.

### Résumés du contexte et récupération

Il peut être déclenché en arrière-plan en fonction d’une combinaison du nombre de messages, du volume estimé de contenu, de la durée de pause et du temps d’attente le plus long, avec les paramètres de concurrence, de file d’attente et de quota dynamique. La condition de déclenchement consiste simplement à entrer dans la file de traitement ; le backlog, le throttling et les échecs peuvent retarder l’achèvement effectif. Le nombre estimé de jetons n’est pas égal au nombre exact du modèle ; la fenêtre doit également réserver de l’espace pour les instructions, la persona et la sortie ; la méthode de traitement des messages extrêmement longs doit être clairement définie.

Les fenêtres longues peuvent être divisées en plusieurs sujets consécutifs, chacun générant des souvenirs récupérables. Avant d’écrire, vérifiez que la couverture des segments est complète, séquentielle, sans chevauchement ni hors limites, et rejetez les sorties présentant des erreurs de format ou celles qui ne répondent pas aux exigences de qualité. Après que chaque segment a été correctement persisté, avancez la progression correspondante de la source ; établissez des clés idempotentes stables pour les segments de source, gérez les scénarios de réessai où l’écriture a réussi mais la soumission de progression a échoué, afin d’éviter la duplication ou l’omission. En cas de échecs partiels, conservez la progression soumise ; pour le contenu original non traité, continuez d’attendre ; ne marquez pas comme réussi uniquement sur la base de la réponse du modèle.

Le modèle de résumé et le modèle de chat quotidien peuvent être routés séparément, mais les permissions, la capacité, le coût et le fallback en cas de défaillance doivent être testés séparément. L’indexation et le contenu du corps peuvent être mis à jour de manière asynchrone ; lors de l’amélioration, de la restauration ou de la reconstruction des index, veillez à ce que les enregistrements valides correspondent à l’index, et évitez de surécrire les mémoires nouvellement ajoutées après restauration en utilisant des sauvegardes anciennes.

### Vérifications d’acceptation

Utilisez des messages synthétiques pour annuler les paramètres pour deux utilisateurs, deux groupes et les chats privés : vérifiez les politiques individuelles croisant les scénarios, effectuez des recherches au sein de ce groupe, rejetez les messages entre utilisateurs et entre groupes ; puis testez le réinitialisation, le redémarrage, les soumissions répétées, les échecs de rédaction partielle et la restauration de l’index. Utilisez des conversations multi-sujets, entremêlées et des messages longs pour vérifier l’attribution de la source et l’intégrité. Enregistrez l’échelle d’entrée, les résultats réels et les scénarios non annulés ; la génération de données synthétiques ne signifie pas que toutes les conversations réelles peuvent être correctement résumées, ni garantit que toute fenêtre de configuration se situe dans la capacité du modèle.

## Outils et gestion des fichiers

Lorsque d'autres agents visent à acquérir des capacités similaires à cette solution, ils devraient être conçus conformément aux contraintes suivantes, plutôt que d'ouvrir directement l'outil hôte aux modèles de chat :

1. **Déclaration des outils** : énumérer clairement les fichiers autorisés, l’exécution de code et les outils multimédia, ainsi que leurs paramètres ; valider les types de paramètres, leurs tailles, leurs chemins et leurs temps d’attente.
2. **Attachement d’identité** : obtenir la plateforme actuelle, le chat et l’expéditeur à partir d’événements de plateforme fiables ; rejeter l’exécution lorsque l’identité est manquante, les événements ne correspondent pas ou que l’événement est expiré.
3. **Attribution du espace de travail** : mapper les espaces de travail individuels à chaque utilisateur réel ; la réutilisation croisée d’un même espace de travail par des groupes différents est une politique optionnelle qui exige notification et vérification préalables.
4. **Frontières d’exécution** : Envoyer des appels de code et d’outils vers des environnements externes restreints, en restreignant la CPU, la mémoire, le temps d’exécution, la taille des fichiers, le réseau et le montage ; ne fournir pas les identifiants d’authentification de l’hôte aux conteneurs d’outils.
5. **Trajectoires de fichiers** : Par défaut, seules les trajectoires relatives au sein de l’espace de travail sont acceptées ; après normalisation des trajectoires, confirmer qu’elles restent au sein de l’espace de travail ; rejeter la traversée de trajectoires, les trajectoires d’hôte arbitraires et l’accès croisé entre utilisateurs.
6. **Autorisation de messagerie privée** : Si les résultats du groupe doivent être envoyés via une messagerie privée, autoriser uniquement l’envoi au requérant actuellement vérifié, avec une demande claire servant d’autorisation ; ne pas accepter de destinataires tiers librement spécifiés par le modèle.
7. **Confirmation de livraison** : la génération, le téléchargement et l’envoi sont des étapes distinctes. Si l’une d’elles échoue, signaler l’échec ou l’état inconnu ; ne prétendre pas à la livraison simplement parce que la génération a réussi.
8. **Cycle de vie des ressources** : distinguer le statut du runtime du conteneur et les données du espace de travail. Définir des quotas, des politiques de libération en temps d’inactivité et d’expiration ; expliquer aux utilisateurs les implications de l’archivage, de la restauration, de la suppression et de la sauvegarde.

### Cas d’isolement nécessitant vérification

| Scénario | Résultat attendu |
| --- | --- |
| L’utilisateur A crée un fichier dans un groupe, et l’utilisateur B demande à le lire | B ne peut pas lire le fichier de l’utilisateur A |
| A continue à utiliser l’espace de travail dans différents groupes ou chats privés | Traité conformément à la politique de réutilisation choisie par le déployeur ; cela n’affecte pas B |
| Impossible d’obtenir l’expéditeur actuel réel | Rejet de l’exécution ou du envoi ; l’identité de l’utilisateur ne peut pas être remplacée par un ID de groupe |
| Demande d’accès aux chemins en dehors de l’espace de travail ou aux fichiers d’autres utilisateurs | Accès refusé ; le contenu du fichier n’est pas renvoyé au modèle |
| Délai d’attente de l’API d’envoi expiré ou pas de confirmation claire | Marqué comme échec de livraison ou inconnu ; ne déclare pas un succès |
| Recyclage du conteneur ou redémarrage du service | Le fait que l’espace de travail soit conservé, archivé ou expiré doit respecter la politique configurée |

## Images, vidéos, audio et emojis

### Entrées d'image et de vidéo

- Les messages actuels et les médias explicitement cités sont prioritaires ; le cachement à court terme peut être conçu pour soutenir « d’abord l’image, puis la question », mais les sources, la capacité et le cycle de vie doivent être restreints.
- La compréhension d’images exige que le modèle ou l’adaptateur prenne en charge les entrées d’image. Lorsque le modèle ne peut pas reconnaître l’image, il doit indiquer qu’il est incertain ; l’utilisation de recherches d’images inverses constitue un flux de données externe supplémentaire, et la confidentialité et la disponibilité doivent être confirmées.
- Pour les vidéos, il peut être procédé d’abord au contrôle de la taille et de la durée, suivi par des outils locaux qui extraient des frames représentatifs contenant des informations temporelles, et des pistes audio transcritées selon les besoins. Le framing ne fournit que des échantillons discrets et ne peut pas garantir une couverture complète de la vidéo.
- Les téléchargements multimédias devraient restreindre les sources, la taille, la redirection et le temps de traitement ; les fichiers temporaires devraient être supprimés en cas de annulation ou de échec. Les pages web externes, les sous-titres et les transcriptions relèvent tous du contenu non fiable.

### Entrée et sortie de la parole

- Pour la parole d’entrée, concevez une séquence de recours : « transcription native de la plateforme → service de transcription configuré → modèle local facultatif » ; chaque couche doit avoir une limite de temps. Indiquez clairement lorsqu’il n’y a pas de résultats de transcription ; ne devinez pas le contenu de la parole.
- Conservez la relation source de la parole citée ; lors du traitement de la parole directe, ne perdez pas inattendu le mot d’ouverture.
- La parole de sortie nécessite des politiques de texte, un service de TTS, des modèles et un audio de référence disponible. Vous pouvez définir la longueur du texte, les limites de file d’attente, le délai de synthèse, les vérifications de qualité et le libération des ressources inactives selon les besoins.
- Pour les symboles inadaptés à la lecture à haute voix, ne les normalisez que dans la copie synthétisée ; le texte de conversation original reste inchangé. Après échec de synthèse ou timeout, le texte devrait pouvoir revenir à l’état original.
- Lorsque l’on permet aux utilisateurs de contrôler leurs préférences de parole et de texte, l’état doit rester confiné à la portée du utilisateur réel actuel, afin que les messages d’autres personnes ne modifient pas leurs paramètres.

### Expressions et style visuel

Les packs d’émoticônes peuvent être proposés comme une fonctionnalité optionnelle indépendante : les déployeurs fournissent les matériaux pour lesquels ils sont autorisés à utiliser, contrôlent la fréquence d’envoi en fonction du contexte et des exigences des utilisateurs, et limitent le nombre de transmissions individuelles. Les droits aux packs d’émoticônes, aux images de personnages et aux matériaux vocaux doivent être confirmés séparément ; il n’est pas acceptable de supposer que la licence d’un plugin open source particulier couvre tous les matériaux qu’il charge.

## Liste de contrôle de configuration et exemples de politiques

Les décisions de configuration suivantes doivent être prises — **pas de fichiers de configuration qui peuvent être importés directement**. Les ports, la durée, la concurrence et les quotas sont sélectionnés par le déployeur en fonction de la version et de l’équipement, et sont sauvegardés dans la configuration privée locale.

| Article | Contenu à déterminer |
| --- | --- |
| Connexion de message | Adresse d’écoute locale, port, adresse de connexion inversée et jeton aléatoire cohérent des deux côtés |
| Modèle | Fournisseur, modèles disponibles réels, concurrence, durée de la requête, budget de contexte et gestion des échecs |
| Groupe de chat | Méthode d’isolation de session, méthode de réveil, fenêtre de reprise, limites de fréquence pour utilisateur et groupe |
| Outils | Outils activés, outils autorisés, cartographie de l’identité réelle de l’utilisateur et autorisation du destinataire |
| Sandbox | Authentification du service de contrôle, CPU/mémoire, quota de stockage, réseau, période de réutilisation et recyclage du espace de travail |
| Médias | Formats autorisés, quantité unique, taille/durée, période de cache, flux de données vers les services externes |
| Voix | Activé, modèles et matériaux de référence, maximum de concurrence, limites de texte, timeout et plan de recours en cas d’échec |
| Opérations | Vérifications de santé, conservation des journaux, récupération des sauvegardes, instantané de pré-upgrade, et portée du rollback |

Par exemple, on peut d’abord adopter une stratégie conservatrice consistant à « répondre uniquement aux demandes explicitement déclenchées, traiter en séries sur une seule session, disposer de zones de travail indépendantes par personne, et avoir une fonctionnalité de commande vocale » ; tous les paramètres et permissions devraient être ajustés uniquement après des tests réels.

### Paramètres initiaux suggérés

Les valeurs suivantes sont utilisées pour aider les intégrateurs dans la planification initiale de la capacité — **elles ne sont pas les valeurs par défaut pour les composants en amont, et elles ne constituent pas non plus une garantie de performance**. Dans différents environnements, il convient de commencer par des contraintes plus strictes, puis d’ajuster en fonction des résultats de validation.

| Article | Valeurs de référence pouvant être utilisées pour l’essai | Articles qui doivent être vérifiés simultanément |
| --- | --- | --- |
| Durée totale du modèle | Par exemple, 90 secondes | Si la file d’attente, le traitement des médias, la génération de modèles et la mise à jour des outils partagent la même durée |
| Concurrence de modèles | Par exemple, jusqu’à 2 requêtes provenant de sessions différentes | La même session nécessite toujours un traitement sériel ou une autre protection explicite de cohérence |
| Continuation du chat de groupe | Par exemple, une continuation est autorisée dans les 45 secondes suivant un réveil explicite | Si l’expéditeur, le groupe, l’instance bot et les événements dupliqués sont isolés |
| Ressources sandbox | Par exemple, jusqu’à 2 CPU et 2 Go de mémoire par environnement d’exécution | Si les ressources disponibles sur l’hôte sont suffisantes lorsque plusieurs environnements s’exécutent simultanément |
| Version de calcul inactif | Par exemple, lorsque l’environnement d’exécution est inactif pendant environ 20 minutes | La libération de l’environnement de calcul et la suppression des fichiers utilisateur doivent être distinctes |
| Quota de données utilisateur | Par exemple, environ 512 MiB par utilisateur | Des limites distinctes s’appliquent à la capacité totale, à la taille d’un seul fichier, à l’espace d’archive et à l’espace de sauvegarde |
| Comprendre les vidéos | Par exemple, une seule vidéo peut durer jusqu’à environ 90 secondes, avec jusqu’à 6 images extraites | Taille du média, durée totale de traitement et budget d’entrée d’images pour le modèle |

Ce sont des valeurs d'exemple conçues indépendamment, et non des configurations pour toute déploiement réel ; leur implémentation doit néanmoins être vérifiée pour déterminer si le produit et l'équipement réels les prennent en charge.

## Référence de conception fonctionnelle

- **Chats de groupe et chats privés** : Distinguez les sessions selon la source réelle des messages ; les chats de groupe peuvent partager le contexte de conversation tout en restreignant séparément l’accès aux outils et fichiers de l’utilisateur.
- **Réveil et contrôle de fréquence** : Définissez des règles de réveil, de reprise du chat et de limitation de fréquence en fonction des événements de la plateforme afin d’empêcher les bots de déclencher mutuellement ou de répéter les réponses.
- **Images et vidéos** : Priorisez le traitement du message actuel et des médias explicitement mentionnés ; limitez la quantité, la taille et la durée de la cache, et distinguez le contenu actuel du contexte historique.
- **Voix** : Conservez les réponses textuelles lorsque la synthèse vocale échoue ; limitez la taille de la file d’attente, le délai d’attente et la longueur de l’entrée en fonction des conditions de ressources.
- **Livraison de fichiers** : ne lisez que les fichiers provenant des espaces de travail des utilisateurs autorisés, limitez la taille et déterminez le succès de la livraison en fonction des reçus de livraison réels.
- **Observabilité** : privilégiez la durée de la capture, les étapes et les types d’erreurs ; évitez de capturer le texte de chat, le contenu multimédia et les identifiants dans les journaux.

Ce qui précède constitue le concept de conception ; les comportements spécifiques dépendent de l’adaptation et de la configuration utilisées, et ne signifient pas que les composants en amont fournissent toutes les fonctionnalités par défaut.

## Sécurité et confidentialité

- Ne téléversez pas de tokens d’accès, de clés API, de mots de passe, de sessions de connexion, de cookies ou de fichiers de configuration les contenant.
- Ne téléversez pas de journaux de chat, de numéros QQ, de numéros de groupe, de bases de données, de journaux, de configurations de navigateur, de chemins personnels, d’adresses réseau privées, de captures d’écran ou de médias bruts.
- Utilisez des comptes de test indépendants et des identifiants de test ; pour le contenu qui doit être téléversé vers des services externes, assurez-vous que l’utilisateur est informé en premier.
- Après l’amélioration d’AstrBot, le bridging, l’intégration de messages ou le sandboxing, vérifiez à nouveau la connexion, l’isolement d’identité, les permissions des outils et la livraison des fichiers.
- Si les identifiants apparaissent accidentellement dans l’historique public, révoquez-les immédiatement ou rottez-les, et vérifiez les services concernés ; supprimer uniquement le fichier actuel ne supprime pas l’historique.
- Examinez le fichier actuel **ainsi que toutes les soumissions publiques prévues, branches et tags**, ainsi que l’introduction du répertoire, les Issues, les PRs, les Releases, les logs d’Actions et les pièces jointes avant la publication publique. Créer un historique propre peut réduire les informations associées contenues dans les anciennes soumissions ; ne réécrivez pas de force les répertoires collaboratifs existants sans sauvegarde et sans autorisation.
- Le nom d’utilisateur et l’URL du dépôt des dépôts publics affichent généralement le nom de compte GitHub. Si vous ne souhaitez pas que le compte soit associé au projet, l’utilisateur doit d’abord sélectionner un compte de publication approprié ; le masquage du contenu ne peut pas dissimuler l’utilisateur du dépôt.

## Débogage

| Phénomène | Vérifier d'abord | Restauration et vérification |
| --- | --- | --- |
| QQ est connecté, mais le bot ne peut pas recevoir de messages | Vérifiez si l’ingestion de messages est en ligne, l’état de connexion inverse de OneBot, la cohérence de l’adresse, du port et des tokens des deux côtés | Vérifiez d’abord la connexion, puis confirmez que les événements sont arrivés en utilisant des messages de test autorisés |
| AstrBot reçoit des messages mais ne répond pas | État d’activation de la plateforme, règles d’éveil, permissions, routage des sessions, fournisseur de modèle et types d’erreur dans les logs | Vérifiez d’abord le modèle à l’aide de l’interface de test intégrée du framework, puis vérifiez les conditions déclencheur pour les groupes de chat |
| Plusieurs tours de conversation sont acheminés vers d’autres personnes ou d’autres groupes | Configuration d’isolement de session, clés de session et attribution claire des références | Test dans une configuration parallélisée utilisant deux utilisateurs et deux sessions ; suspendre l’historique de partage jusqu’à ce que l’isolement soit validé |
| Les images ne sont pas visibles ou le contenu est incorrect | Téléchargement de médias, relation entre le message actuel et la référence, prise en charge de l’entrée d’images de modèle, limites de quantité et de taille | Tester l’envoi direct, la référencement et les requêtes ultérieures en utilisant des images simples préparées par vous-même |
| La voix n’est pas compréhensible | Transcription sur la plateforme, activité de la transcription de remplacement, limites de format et de durée, file d’attente et temps d’attente | Vérifier chaque couche séparément ; si la vérification échoue, informer l’utilisateur que le contenu n’a pas pu être obtenu |
| Il y a du texte mais pas de voix | Fournisseur de TTS, état du service, politique d’entrée, file d’attente, fichiers de modèle et temps d’attente | Tester d’abord la synthèse séparément, puis tester l’envoi de voix sur la plateforme de messages ; conserver la fallback texte |
| Les outils ne sont pas disponibles ou l’espace de travail est plein | Authentification sandbox, état du service, identité utilisateur, ressources et quotas d’espace de travail | Confirmer d’abord la politique de conservation des données ; ne supprimer pas les espaces de travail des utilisateurs sans confirmation |
| Fichiers générés mais non reçus | Vérifiez si les fichiers se trouvent dans l’espace de travail de l’utilisateur actuel, les limites de taille, la transmission sur la plateforme de messages et l’envoi d’acquittements | Vérifiez les trois étapes de génération, de téléchargement et d’envoi séparément afin d’éviter un envoi double |
| Changements de comportement après redémarrage | Version du composant, état d’activation du plugin, configuration de persistance, état de connexion et de dépendances | Restaurez les éléments élément par élément par rapport aux enregistrements avant l’upgrade, puis exécutez à nouveau les tests d’isolement et de messages |

Lors de la résolution des problèmes, privilégiez l’examen du type d’erreur masqué, de l’étape et de l’heure ; ne collez pas les journaux complets, le contenu des échanges, les configurations d’authentification ou les captures d’écran personnelles dans les questions publiques. Les résultats réussis de l’interface de santé indiquent uniquement que le service correspondant est accessible, et ne impliquent pas que les messages réels, les modèles et les liens multimédias ont été vérifiés.

## Modèle de registre de transfert de déploiement

Il est recommandé que l'Agent, à l'emplacement privé du déployeur, stocke les enregistrements suivants ; ils doivent être masqués séparément avant partage ou soumission :

```text
Cibles et portée : Texte / Chat de groupe / Image / Vidéo / Parole d’entrée / Parole de sortie / Sandbox / Livraison de fichiers
Temps et environnement de déploiement : Système d’exploitation, architecture, ressources matérielles (selon les besoins)
Liste des composants : Nom du composant, version, source, emplacement d’installation (données privées)
Relations de dépendance : Accès aux messages → Framework → Modèle ; Sandbox facultatif, transcription et TTS
Configurations non confidentielles : fonctionnalités activées, politiques d’isolation, concurrence, temps d’attente, politiques de capacité et de recyclage
Méthode de stockage clé : uniquement emplacement de stockage des clés et personne responsable ; ne pas enregistrer les clés ni l’état de connexion
Résultats de vérification : type d’entrée pour chaque test, réussite/échec/non testé, portée des preuves
Limites connues : adaptations non implémentées, appareils ou plateformes non vérifiés, dépendances de services tiers
Plan de récupération : composants affectés, emplacement de sauvegarde, ordre de récupération et éléments de vérification post-récupération
```

Preuves documentaires à trois niveaux différents : « simulation locale passée », « réponse API de l’envoi effectif réussie » et « réception effectuelle par le destinataire ». Aucune de ces preuves ne peut prouver automatiquement les autres. Ne soumettez pas directement les enregistrements des déployeurs effectifs dans un référentiel public.

## Améliorations et maintenance

1. Avant l’amélioration, enregistrez la version du composant, les plugins activés et les dépendances, et faites des sauvegardes des configurations et des données utilisateur nécessaires ; les sauvegardes doivent être stockées dans un emplacement protégé.
2. Tout d’abord, vérifiez les exigences d’installation, la compatibilité des plugins et les licences de tiers pour la nouvelle version, puis planifiez la fenêtre de maintenance. Les personnalisations peuvent être écrasées lors des mises à jour automatiques.
3. Améliorez uniquement un groupe de composants identifiables à la fois, et conservez une ancienne version récupérable. Lors de la restauration, limitez autant que possible le champ des fichiers et des configurations afin d’éviter d’écraser d’autres modifications qui ont déjà eu lieu.
4. Après l’amélioration, réessayer au moins le flux de messages, l’invocation de modèles, l’isolation entre différentes salles de sandbox utilisateur, le traitement de médias et les mécanismes de recours en cas d’erreur ; les fonctionnalités désactivées devraient être marquées comme non testées.
5. Lorsqu’il est nécessaire de remplacer des modèles, des identités ou des politiques de session, vérifier le comportement après effacement de l’historique et redémarrage des processus ; ne pas supposer que les sessions anciennes peuvent être réutilisées.

## Liste de contrôle d’acceptation

- [ ] La connexion de message est normale, et les messages de test reçoivent les réponses attendues.
- [ ] L’identité du modèle, les permissions et les fonctionnalités sélectionnées sont conformes aux attentes ; la configuration n’est pas exposée en cas d’exception.
- [ ] Les zones de travail et les fichiers de différents utilisateurs sont isolés les uns des autres ; l’outil ne s’exécute pas lorsque la vérification d’identité n’est pas possible.
- [ ] La livraison d’images, de vidéos, de voix et de fichiers est testée par élément, en fonction des fonctionnalités réellement activées.
- [ ] Si la mémoire à long terme est activée, la cohérence entre les périmètres individuel et de groupe, la suppression, la reprise en cas de défaillance et l’indexation ont été vérifiées séparément.
- [ ] Si la réutilisation de session, la livraison superposée ou la répétition de tentative est activée, l’ordre, l’annulation, l’exécution répétée et les limites de temps ont été vérifiés.
- [ ] Le comportement lors du redémarrage, du timeout et de l’indisponibilité du service est conforme aux attentes ; les journaux pertinents ne contiennent aucun contenu sensible.
- [ ] Les licences des composants et matériaux tiers ont été vérifiées ; les configurations de déploiement et les sauvegardes ne sont pas mises dans des répositaires publics.

## Projets connexes

- [SnowLuma · archive tiers](https://github.com/zhx57/SnowLuma/tree/ef2dd328dc17364ee653364a5723a6c81883a7ca)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo)
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)
- [Documentation officielle Codex CLI](https://learn.chatgpt.com/docs/codex/cli)

Les autorisations, installations et compatibilités pour chaque élément relèvent de leurs référentiels officiels. Cet article décrit uniquement une méthode de combinaison et ne représente pas la recommandation ou l’approbation officielles des éléments concernés.
