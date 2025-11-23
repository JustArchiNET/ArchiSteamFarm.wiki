# PLUGINS

ASF INCLUDEZ SUPPORT 4 CUSTOM PLUGINS DAT CAN BE LOADD DURIN RUNTIME. PLUGINS ALLOW U 2 CUSTOMIZE ASF BEHAVIOUR, 4 EXAMPLE BY ADDIN CUSTOM COMMANDZ, CUSTOM TRADIN LOGIC OR WHOLE INTEGRASHUN WIF THIRD-PARTY SERVICEZ AN APIS.

DIS PAEG DESCRIBEZ ASF PLUGINS FRUM USERS PERSPECTIV - EXPLANASHUN, USAGE AN LIKEWIZE. IF U WANTS 2 VIEW DEVELOPERS PERSPECTIV, MOOV **[HER](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development-lol-US)** INSTEAD.

---

## USAGE

ASF LOADZ PLUGINS FRUM `plugins` DIRECTORY LOCATD IN UR ASF FOLDR. IT BE RECOMMENDD PRACTICE (WHICH BECOMEZ MANDATORY WIF PLUGIN AUTO-UPDATEZ) 2 MAINTAIN DEDICATD DIRECTORY 4 EACH PLUGIN DAT U WANTS 2 USE, WHICH CAN BE BASD OFF ITZ NAYM, SUCH AS `MyPlugin`. DOIN SO WILL RESULT IN DA FINAL TREE STRUCCHUR OV `plugins/MyPlugin`. FINALLY, ALL BINARY FILEZ OV TEH PLUGIN SHUD BE PUT INSIDE DAT DEDICATD FOLDR, AN ASF WILL PROPERLY DISCOVR AN USE UR PLUGIN AFTR RESTART.

USUALLY PLUGIN DEVELOPERS WILL PUBLISH THEIR PLUGINS IN FORM OV `zip` FILE WIF BINARIEZ INSIDE, WHICH MEANZ DAT U SHUD UNPACK DAT ZIP FILE 2 ITZ OWN DEDICATD SUBDIRECTORY INSIDE `plugins` DIRECTORY.

IF TEH PLUGIN WUZ LOADD SUCCESFULLY, ULL C ITZ NAYM AN VERSHUN IN UR LOG. U SHUD CONSULT UR PLUGIN DEVELOPERS IN CASE OV QUESHUNS, ISSUEZ OR USAGE RELATD 2 TEH PLUGINS DAT UVE DECIDD 2 USE.

U CAN FIND SUM FEATURD PLUGINS IN R **[THIRD-PARTY](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Third-party-lol-us#asf-plugins)** SECSHUN.

**PLZ NOWT DAT ASF PLUGINS CUD BE MALISHUS**. U SHUD ALWAYS ENSURE DAT URE USIN PLUGINS MADE BY DEVELOPERS DAT U CAN TRUST, EVEN DOSE FRUM TEH THIRD-PARTY SECSHUN ABOOV. ASF DEVELOPERS CAN NO LONGR GUARANTEE U USUAL ASF BENEFITS (SUCH AS LACK OV MALWARE OR BEAN VAC-FREE) IF U DECIDE 2 USE ANY CUSTOM PLUGINS. U NED 2 UNDERSTAND DAT PLUGINS HAS FULL CONTROL OVAR ASF PROCES ONCE LOADD, DUE 2 DAT WERE ALSO UNABLE 2 SUPPORT SETUPS DAT UTILIZE CUSTOM PLUGINS, SINCE URE NO LONGR RUNNIN VANILLA ASF CODE.

---

## COMPATIBILITY

DEPENDIN ON PLUGINS COMPLEXITY, SCOPE AN LOT OV OTHR FACTORS, IZ ENTIRELY POSIBLE DAT ITLL REQUIRE FRUM U 2 USE **[GENERIC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up-lol-US#generic-setup)** ASF VARIANT, INSTEAD OV USUALLY RECOMMENDD  **[OS-SPECIFIC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up-lol-US#os-specific-setup)**. DIS AR TEH CUZ OS-SPECIFIC VARIANT COMEZ ONLY WIF CORE FUNCSHUNALITY REQUIRD 4 ASF ITSELF, AN UR PLUGIN CUD REQUIRE PARTS DAT FALL OUTSIDE OV MAIN ASF SCOPE, IN RESULT BEAN INCOMPATIBLE WIF TRIMMD OS-SPECIFIC BUILDZ.

IN GENERAL, WHEN USIN THIRD-PARTY PLUGINS, WE RECOMMEND USIN ASF GENERIC VARIANT 4 MAXIMUM COMPATIBILITY. HOWEVR, NOT ALL PLUGINS CUD REQUIRE IT - PLZ REFR 2 UR PLUGINS INFORMASHUN IN ORDR 2 FIND OUT WHETHR U NED 2 USE GENERIC ASF VARIANT OR NOT.

---


## AUTOMATIC UPDATEZ

ASF has built-in mechanism for plugins auto-updates. For that feature to work, first of all, your plugin of choice needs to **[support](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development#automatic-updates)** that mechanism. If you've loaded a plugin that supports auto-updates, ASF will state it in the log appropriately during plugin initialization, such as "plugin has been disabled from automatic updates" or "plugin has been registered and enabled for automatic updates".

By default, automatic updates for custom plugins are **disabled**, due to security reasons. You can configure automatic updates in the config by using **[`PluginsUpdateList`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#pluginsupdatelist)** and/or **[`PluginsUpdateMode`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#pluginsupdatemode)**, we recommend to read description of those config properties for more info. It's also nice to note that, like with ASF updates, you can decide to keep automatic updates disabled, and then update on as-needed, manual basis, by issuing `updateplugins` **[command](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**.

Both approaches allow you to update none, some, or all custom plugins that you've loaded into the process.