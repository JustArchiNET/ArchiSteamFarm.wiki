# STEAM PPLZ SHARIN

ASF supports Steam Family Sharing - the old as well as the new system. In order to understand how ASF works with that, you should firstly read how **[Steam Family Sharing works](https://store.steampowered.com/promotion/familysharing)**, which is available on Steam store. In addition to that, check **[the news](https://store.steampowered.com/news/app/593110/view/4149575031735702628)** for upcoming new Steam Family Sharing system, which ASF is also compatible with.

---

## ASF

SUPPORT 4 STEAM PPLZ SHARIN FEACHUR IN ASF IZ TRANZPARENT, WHICH MEANZ DAT IT DOESNT INTRODUCE ANY NEW BOT/PROCES CONFIG PROPERTIEZ - IT WERKZ OUT OV TEH BOX AS AN EXTRA BUILT-IN FUNCSHUNALITY.

ASF INCLUDEZ APPROPRIATE LOGIC IN ORDR 2 BE AWARE OV LIBRARY BEAN LOCKD BY PPLZ SHARIN USERS, THEREFORE IT WONT "KICK" THEM OUT OV PLAYIN SESHUN DUE 2 LAUNCHIN GAME. ASF WILL ACT EGSAKTLY TEH SAME AS WIF PRIMARY AKOWNT HOLDIN TEH LOCK, THEREFORE IF DAT LOCK IZ BEAN HELD EITHR BY UR STEAM CLIENT, OR BY WAN OV UR PPLZ SHARIN USERS, ASF WILL NOT ATTEMPT 2 FARM, INSTEAD, IT WILL WAIT 4 DA LOCK 2 BE RELEASD. This is mostly related to the old system - new system allows your family sharing users to play games other than those that ASF is currently farming.

In addition to above, after logging in, ASF will access your family sharing systems (old and new), from which it'll extract users (Steam IDs) allowed to use your library. Those users are given `FamilySharing` permission to use **[commands](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**, especially allowing them to use `pause~` command on bot account that is sharing games with them, which allows to pause automatic cards farming module in order to launch a game that can be shared - this also mostly applies to the old system, but might still be used with the new system in case ASF is currently farming game that your users want to play.

CONNECTIN BOTH FUNCSHUNALITIEZ DESCRIBD ABOOV ALLOWS UR FRENZ 2 `pause~` UR CARDZ FARMIN PROCES, START GAME, PULAY AS LONG AS THEY WISH, AN DEN AFTR THEYRE DUN PLAYIN, CARDZ FARMIN PROCES WILL BE AUTOMATICALLY RESUMD BY ASF. OV COURSE, ISSUIN `pause~` IZ NOT NEEDD IF ASF IZ CURRENTLY NOT FARMIN ANYTHIN ACTIVELY, CUZ UR FRENZ CAN LAUNCH TEH GAME RITE AWAY, AN LOGIC DESCRIBD ABOOV ENSUREZ DAT THEY WONT BE KICKD OUT OV TEH SESHUN.

---

## LIMITASHUNS

STEAM NETWORK LOVEZ 2 MISLEAD ASF BY BROADCASTIN FALSE STATUS UPDATEZ, WHICH CUD LEAD 2 ASF BELIEVIN IZ FINE 2 RESUME PROCES, AN IN RESULT KICK UR FREND 2 SOON. DIS AR TEH EGSAKTLY TEH SAME ISSUE AS TEH WAN ALREADY EXPLAIND BY US IN **[DIS FAQ ENTRY](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ-lol-US#asf-iz-kickin-mah-steam-client-seshun-while-im-playin--dis-akownt-iz-loggd-on-anothr-pc)**. WE RECOMMEND EGSAKTLY TEH SAME SOLUSHUNS, MAINLY PROMOTIN UR FRENZ 2 `Operator` PERMISHUN (OR ABOOV) AN TELLIN THEM 2 MAK USE OV `pause` AN `resume` COMMANDZ.