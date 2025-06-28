# Třetí strana

Tento oddíl obsahuje různé doplňky třetích stran napsané výhradně (nebo hlavně) pro použití společně s ASF. Rozsah zahrnuje ASF pluginy přes jednoduché webové aplikace a interní knihovny pro integraci, až po plnohodnotné boty pro jiné platformy. Pokud byste chtěli něco přidat do seznamu, dejte nám vědět na Discordu nebo na naší Steam skupině.

Vezměte prosím na vědomí, že níže uvedené programy nejsou **** udržovány vývojáři ASF, a proto **neposkytujeme žádnou záruku za žádnou z nich**. zejména pokud jde o zabezpečení, bezpečnost nebo Steam ToS. Tento seznam je veden pouze pro reference. Vždy byste se měli ujistit, že nástroj třetích stran, který se chystáte používat, je pro vás bezpečný a legit dostatečný, jak používáte všechny na vlastní riziko.

---

## ASF pluginy

### **[CatPoweredPlugins](https://github.com/CatPoweredPlugins)** (**[Rudokhvist](https://github.com/Rudokhvist)**)

- **[ASFAchievementManager](https://github.com/CatPoweredPlugins/ASFAchievementManager)**, plugin for ASF that allows you to manage Steam achievements.
- **[BirthdayPlugin](https://github.com/CatPoweredPlugins/BirthdayPlugin)**, plugin for ASF to receive birthday congratulations.
- **[CaseInsensitiveASF](https://github.com/CatPoweredPlugins/CaseInsensitiveASF)**, plugin for ASF to make bot names case-insensitive.
- **[CommandAliasPlugin](https://github.com/CatPoweredPlugins/CommandAliasPlugin)**, plugin for ASF to setup custom command aliases for ASF commands.
- **[CommandlessRedeem](https://github.com/CatPoweredPlugins/CommandlessRedeem)**, plugin for ASF to re-implement key redeeming without a command.
- **[ItemDispenser](https://github.com/CatPoweredPlugins/ItemDispenser)**, plugin for ASF to automatically accept trade request for certain type(s) of items.
- **[SelectiveLootAndTransferPlugin](https://github.com/CatPoweredPlugins/SelectiveLootAndTransferPlugin)**, plugin for ASF providing advanced `transfer` command for transferring Steam items.

### **[Citrinate](https://github.com/Citrinate)**

- **[BoosterManager](https://github.com/Citrinate/BoosterManager)**, plugin for ASF providing an easy-to-use interface for turning gems into booster packs as well as various features for managing inventories and market listings.
- **[CS2Interface](https://github.com/Citrinate/CS2Interface)**, plugin for ASF that allows you to interact with Counter-Strike 2 using **[IPC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC)**.
- **[FreePackages](https://github.com/Citrinate/FreePackages)**, plugin for ASF that finds free packages on Steam and adds them to your account.

### **[Vita](https://github.com/ezhevita)**

- **[FriendAccepter](https://github.com/ezhevita/FriendAccepter)**, plugin pro ASF, automaticky přijímá všechny pozvánky přátel.
- **[GameRemover](https://github.com/ezhevita/GameRemover)**, plugin pro ASF implementaci příkazu pro odstranění Steam licencí pro vybrané instance botů.
- **[GetEmail](https://github.com/ezhevita/GetEmail)**, plugin pro ASF implementaci příkazu k načtení e-mailové adresy instancí daného bota přímo ze Steamu.
- **[ResetAPIKey](https://github.com/ezhevita/ResetAPIKey)**, plugin pro ASF implementaci příkazu pro resetování API klíče pro vybrané instance botů.

### Jiné

- **[ASFEnhance](https://github.com/chr233/ASFEnhance)**, plugin pro ASF vylepšení s různými novými funkcemi, zejména příkazy.
- **[ASFFreeGames](https://github.com/maxisoft/ASFFreeGames)**, plugin for ASF allowing one to automatically collect free steam games posted on reddit.

---

## Integrace

- **[ASFBot](https://github.com/dmcallejo/ASFBot)**, telegram bot napsaný v pythonu s integrací ASF.
- **[ASF STM uživatelé](https://greasyfork.org/en/scripts/404754-asf-stm)**, pro ty, kteří chtějí prostřednictvím webového prohlížeče posílat botům nabídky automatizovaného obchodu na našem **[seznamu aplikací STM](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin#publiclisting)** bez použití `MatchActively` funkce poskytované ASF.
- **[simple-asf-bot](https://github.com/deluxghost/simple-asf-bot)**, another (minimal) telegram bot written in python featuring ASF integration.

---

## Knihovny

- **[ASF-IPC](https://github.com/deluxghost/ASF_IPC)**, Python knihovna pro další integraci s ASF IPC rozhraním.

---

## Balíčky

- **[AUR repo #1](https://aur.archlinux.org/packages/asf)**, umožňuje snadno nainstalovat ASF na arch. linux.
- **[AUR repo #2](https://aur.archlinux.org/packages/archisteamfarm-bin)**, umožňuje snadno nainstalovat ASF na arch linux.
- **[Homebrew](https://formulae.brew.sh/formula/archi-steam-farm)**, umožňuje vám snadno nainstalovat ASF na macOS.
- **[Nix](https://search.nixos.org/packages?channel=unstable&show=ArchiSteamFarm&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)**, umožňuje snadno nainstalovat ASF na distro pomocí Nix.
- **[NixOS](https://search.nixos.org/options?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)**, umožňuje nakonfigurovat a nainstalovat ASF pomocí NixOS.
- **[Winget](https://github.com/microsoft/winget-pkgs/tree/master/manifests/j/JustArchiNET/ArchiSteamFarm)**, allowing you to easily install ASF on windows.

---

## Nástroje

- **[Extraktor kláves](https://umaim.github.io/SKE)**, umožňuje kopírovat klíče v různých formátech a vytvořit příkaz `redeem` pro ASF. Zkontrolujte **[GitHub repozitář](https://github.com/PixvIO/SKE)** pro více informací.
- **[ASF Mass Config Editor](https://github.com/genesix-eu/ASF_MCE)**, který umožňuje snadněji spravovat více konfigurací ASF.

---

## Chcete najít více?

We recommend **[ArchiSteamFarm](https://github.com/topics/archisteamfarm)** topic on GitHub for all projects that integrate with ASF. Keep in mind however that unrelated to ASF projects may also attempt to use the tag, usually for self-promotion, so it's always a good idea to double-check.