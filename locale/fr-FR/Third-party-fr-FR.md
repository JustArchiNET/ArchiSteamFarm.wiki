# Services tiers

Cette section comprend divers ajouts de tierces-parties écrits exclusivement (ou principalement) pour une utilisation avec ASF. Ils vont des plugins ASF, en passant par des applications Web simples et des bibliothèques internes pour l’intégration, jusqu'à des bots complets pour d’autres plates-formes. Si vous souhaitez ajouter un élément à la liste, faites-nous le savoir sur le discord ou sur notre groupe Steam.

Veuillez noter que les programmes ci-dessous sont **pas** maintenus par les développeurs ASF et donc **nous ne donnons aucune garantie à leur sujet**, en particulier en termes de sécurité, de sécurité ou de conformité Steam ToS. Cette liste est est à titre de référence uniquement. Vous devriez toujours vous assurer que l'utilitaire tiers que vous êtes sur le point d'utiliser est sûr et qu'il est suffisamment légitime pour vous, car vous les utilisez tous à vos propres risques.

---

## ASF plugins

### **[Citriner](https://github.com/Citrinate)**

- **[BoosterManager](https://github.com/Citrinate/BoosterManager)**, pour ASF fournissant une interface facile à utiliser pour transformer des gemmes en packs de booster ainsi que diverses fonctionnalités pour gérer les inventaires et les listes de marché.
- **[CS2Interface](https://github.com/Citrinate/CS2Interface)**, plugin pour ASF qui vous permet d'interagir avec Counter-Strike 2 en utilisant **[IPC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC)**.
- **[FreePackages](https://github.com/Citrinate/FreePackages)**, plugin pour ASF qui trouve des packages gratuits sur Steam et les ajoute à votre compte.

### **[Rudokhviste](https://github.com/Rudokhvist)**

- **[ASF Achievement-Manager](https://github.com/Rudokhvist/ASF-Achievement-Manager)**, plugin pour ASF qui vous permet de gérer les réalisations Steam.
- **[BirthdayPlugin](https://github.com/Rudokhvist/BirthdayPlugin)**, plugin pour que ASF reçoive des félicitations pour son anniversaire.
- **[BoosterCreator](https://github.com/Rudokhvist/BoosterCreator)**, plugin pour l'ajout de fonctionnalités ASF pour la création de packs de booster.
- **[Case-Insensitive-ASF](https://github.com/Rudokhvist/Case-Insensitive-ASF)**, plugin permettant à ASF de rendre les noms de bot insensibles à la casse.
- **[Commandless-Redeem](https://github.com/Rudokhvist/Commandless-Redeem)**, plugin pour qu'ASF réimplémente le rachat de clés sans commande.
- **[ItemDispenser](https://github.com/Rudokhvist/ItemDispenser)**, plugin pour qu'ASF accepte automatiquement la demande d'échange pour certains types d'éléments.
- **[Selective-Loot-and-Transfer-Plugin](https://github.com/Rudokhvist/Selective-Loot-and-Transfer-Plugin)**, plugin pour ASF fournissant la commande `transfert` avancée pour le transfert d'éléments Steam.

### **[Vita](https://github.com/ezhevita)**

- **[FriendAccepter](https://github.com/ezhevita/FriendAccepter)**, plugin for ASF to automatically accept all friend invites.
- **[GameRemover](https://github.com/ezhevita/GameRemover)**, plugin for ASF implementing a command to remove Steam licenses for selected bot instances.
- **[GetEmail](https://github.com/ezhevita/GetEmail)**, plugin for ASF implementing a command to fetch e-mail address of given bot instances directly from Steam.
- **[ResetAPIKey](https://github.com/ezhevita/ResetAPIKey)**, plugin for ASF implementing a command to reset API key for selected bot instances.
- **[SteamKitProxyInjection](https://github.com/ezhevita/SteamKitProxyInjection)**, plugin for ASF allowing proxifying WebSocket connections.

### Autres

- **[ASFEnhance](https://github.com/chr233/ASFEnhance)**, plugin pour ASF l'améliorant avec de nouvelles fonctionnalités, en particulier des commandes.
- **[ASFFreeGames](https://github.com/maxisoft/ASFFreeGames)**, plugin for ASF allowing one to automatically collect free steam games posted on reddit.

---

## Integrations

- **[ASFBot](https://github.com/dmcallejo/ASFBot)**, bot télégramme écrit en python avec l’intégration de ASF.
- **[Script utilisateur ASF STM](https://greasyfork.org/en/scripts/404754-asf-stm)**, pour ceux qui veulent envoyer des offres d'échange automatisées aux bots sur notre liste **[ASF STM](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin#publiclisting)** via le navigateur Web, sans utiliser la fonction `MatchActively` fournie par ASF.
- **[télégramme-asf](https://github.com/deluxghost/telegram-asf)**, un autre bot de télégramme (minime), écrit en python avec l’intégration de ASF.

---

## Bibliothèques

- **[ASF-IPC](https://github.com/deluxghost/ASF_IPC)**, bibliothèque python pour une meilleure intégration avec l'interface IPC d’ASF.

---

## Packaging

- **[>AUR repo #1](https://aur.archlinux.org/packages/asf)**, vous permet d’installer facilement ASF sur Arch Linux.
- **[>AUR repo #2](https://aur.archlinux.org/packages/archisteamfarm-bin)**, vous permet d’installer facilement ASF sur Arch Linux.
- **[Homebrew](https://formulae.brew.sh/formula/archi-steam-farm)**, vous permettant d'installer facilement ASF sur macOS.
- **[Nix](https://search.nixos.org/packages?channel=unstable&show=ArchiSteamFarm&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)**, vous permettant d'installer facilement ASF sur les distributions avec Nix.
- **[NixOS](https://search.nixos.org/options?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)**, vous permettant de configurer et d'installer ASF avec NixOS.
- **[Winget](https://github.com/microsoft/winget-pkgs/tree/master/manifests/j/JustArchiNET/ArchiSteamFarm)**, allowing you to easily install ASF on windows.

---

## Outils

- **[Keys extractor](https://umaim.github.io/SKE)**, permet de copier-coller les clés dans divers formats et créer la commande de `redeem` pour ASF. Vérifiez sur le **[GitHub repo](https://github.com/PixvIO/SKE)** pour plus de détails.
- **[ASF Mass Config Editor](https://github.com/genesix-eu/ASF_MCE)**, permet de gérer plusieurs configs ASF plus facilement.

---

## Vous voulez en savoir plus ?

We recommend **[ArchiSteamFarm](https://github.com/topics/archisteamfarm)** topic on GitHub for all projects that integrate with ASF.