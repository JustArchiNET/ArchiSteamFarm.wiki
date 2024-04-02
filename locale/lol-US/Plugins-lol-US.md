# PLUGINS

ASF INCLUDEZ SUPPORT 4 CUSTOM PLUGINS DAT CAN BE LOADD DURIN RUNTIME. PLUGINS ALLOW U 2 CUSTOMIZE ASF BEHAVIOUR, 4 EXAMPLE BY ADDIN CUSTOM COMMANDZ, CUSTOM TRADIN LOGIC OR WHOLE INTEGRASHUN WIF THIRD-PARTY SERVICEZ AN APIS.

This page describes ASF plugins from users perspective - explanation, usage and likewise. If you want to view developer's perspective, move **[here](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development)** instead.

---

## USAGE

ASF LOADZ PLUGINS FRUM `plugins` DIRECTORY LOCATD IN UR ASF FOLDR. IT BE RECOMMENDD PRACTICE (WHICH BECOMEZ MANDATORY WIF PLUGIN AUTO-UPDATEZ) 2 MAINTAIN DEDICATD DIRECTORY 4 EACH PLUGIN DAT U WANTS 2 USE, WHICH CAN BE BASD OFF ITZ NAYM, SUCH AS `MyPlugin`. DOIN SO WILL RESULT IN DA FINAL TREE STRUCCHUR OV `plugins/MyPlugin`. FINALLY, ALL BINARY FILEZ OV TEH PLUGIN SHUD BE PUT INSIDE DAT DEDICATD FOLDR, AN ASF WILL PROPERLY DISCOVR AN USE UR PLUGIN AFTR RESTART.

USUALLY PLUGIN DEVELOPERS WILL PUBLISH THEIR PLUGINS IN FORM OV `zip` FILE WIF BINARIEZ INSIDE, WHICH MEANZ DAT U SHUD UNPACK DAT ZIP FILE 2 ITZ OWN DEDICATD SUBDIRECTORY INSIDE `plugins` DIRECTORY.

IF TEH PLUGIN WUZ LOADD SUCCESFULLY, ULL C ITZ NAYM AN VERSHUN IN UR LOG. U SHUD CONSULT UR PLUGIN DEVELOPERS IN CASE OV QUESHUNS, ISSUEZ OR USAGE RELATD 2 TEH PLUGINS DAT UVE DECIDD 2 USE.

U CAN FIND SUM FEATURD PLUGINS IN R **[THIRD-PARTY](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Third-party-lol-us#asf-plugins)** SECSHUN.

**PLZ NOWT DAT ASF PLUGINS CUD BE MALISHUS**. U SHUD ALWAYS ENSURE DAT URE USIN PLUGINS MADE BY DEVELOPERS DAT U CAN TRUST. ASF DEVELOPERS CAN NO LONGR GUARANTEE U USUAL ASF BENEFITS (SUCH AS LACK OV MALWARE OR BEAN VAC-FREE) IF U DECIDE 2 USE ANY CUSTOM PLUGINS. U NED 2 UNDERSTAND DAT PLUGINS HAS FULL CONTROL OVAR ASF PROCES ONCE LOADD, DUE 2 DAT WERE ALSO UNABLE 2 SUPPORT SETUPS DAT UTILIZE CUSTOM PLUGINS, SINCE URE NO LONGR RUNNIN VANILLA ASF CODE.

---

## COMPATIBILITY

Depending on plugin's complexity, scope and a lot of other factors, it's entirely possible that it'll require from you to use **[generic](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up#generic-setup)** ASF variant, instead of usually recommended **[OS-specific](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up#os-specific-setup)**. This is because OS-specific variant comes only with core functionality required for ASF itself, and your plugin may require parts that fall outside of main ASF scope, in result being incompatible with trimmed OS-specific builds.

In general, when using third-party plugins, we recommend using ASF generic variant for maximum compatibility. However, not all plugins may require it - please refer to your plugin's information in order to find out whether you need to use generic ASF variant or not.