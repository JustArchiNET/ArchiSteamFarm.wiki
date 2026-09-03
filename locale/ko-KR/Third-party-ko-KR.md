# 서드 파티

이 항목에는 독점적 혹은 주로 ASF와 함께 사용하도록 작성된 여러 서드 파티 애드온이 있습니다. 통합을 위한 내부 라이브러리와 간단한 웹 어플리케이션 같은 ASF 플러그인부터 다른 플랫폼을 위한 완전한 기능을 가진 봇 까지 범위가 넓습니다. 목록에 뭔가 추가하고 싶다면 Discord나 Steam그룹으로 알려주시기 바랍니다.

아래의 프로그램들은 ASF 개발자들이 유지보수하지 **않으므로** 보안, 안전, 스팀 서비스약관 준수 측면에서 **어떠한 것도 보장하지 않음**을 유의하시기 바랍니다. 이 목록은 참조용으로만 유지됩니다. 사용하려는 서드파티(third-party) 유틸리티가 본인에게 충분히 안전하고 신뢰할 만한지 항상 직접 확인해야 하며, 이들 모두 본인의 책임 하에 사용하는 것임을 유의하세요.

---

## ASF 플러그인

### **[CatPoweredPlugins](https://github.com/CatPoweredPlugins)** (**[Rudokhvist](https://github.com/Rudokhvist)**)

- **[ASFAchievementManager](https://github.com/CatPoweredPlugins/ASFAchievementManager)**, Steam 업적(achievement)을 관리할 수 있게 해주는 ASF용 플러그인입니다.
- **[BirthdayPlugin](https://github.com/CatPoweredPlugins/BirthdayPlugin)**, 생일 축하 메시지를 받을 수 있는 ASF용 플러그인입니다.
- **[CaseInsensitiveASF](https://github.com/CatPoweredPlugins/CaseInsensitiveASF)**, 봇 이름의 대소문자를 구분하지 않도록 만들어주는 ASF용 플러그인입니다.
- **[CommandAliasPlugin](https://github.com/CatPoweredPlugins/CommandAliasPlugin)**, ASF 명령어에 대해 사용자 지정 별칭(alias)을 설정할 수 있는 ASF용 플러그인입니다.
- **[CommandlessRedeem](https://github.com/CatPoweredPlugins/CommandlessRedeem)**, 명령어 없이 키 redeem 기능을 재구현하는 ASF용 플러그인입니다.
- **[ItemDispenser](https://github.com/CatPoweredPlugins/ItemDispenser)**, 특정 종류의 아이템에 대한 거래 요청을 자동으로 수락하는 ASF용 플러그인입니다.
- **[SelectiveLootAndTransferPlugin](https://github.com/CatPoweredPlugins/SelectiveLootAndTransferPlugin)**, Steam 아이템 전송을 위한 고급 `transfer` 명령어를 제공하는 ASF용 플러그인입니다.

### **[Citrinate](https://github.com/Citrinate)**

- **[BoosterManager](https://github.com/Citrinate/BoosterManager)**, 보석(gem)을 부스터 팩으로 전환할 수 있는 사용하기 쉬운 인터페이스와 함께, 인벤토리 및 마켓 등록을 관리하는 다양한 기능을 제공하는 ASF용 플러그인입니다.
- **[CS2Interface](https://github.com/Citrinate/CS2Interface)**, **[IPC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC)** 를 사용하여 Counter-Strike 2와 상호작용할 수 있게 해주는 ASF용 플러그인입니다.
- **[FreePackages](https://github.com/Citrinate/FreePackages)**, Steam에서 무료 패키지를 찾아 계정에 추가해주는 ASF용 플러그인입니다.

### **[Vita](https://github.com/ezhevita)**

- **[FriendAccepter](https://github.com/ezhevita/FriendAccepter)**, 모든 친구 초대를 자동으로 수락하는 ASF용 플러그인입니다.
- **[GameRemover](https://github.com/ezhevita/GameRemover)**, 선택한 봇 인스턴스에서 Steam 라이선스를 제거하는 명령어를 구현한 ASF용 플러그인입니다.
- **[GetEmail](https://github.com/ezhevita/GetEmail)**, 지정된 봇 인스턴스의 이메일 주소를 Steam에서 직접 가져오는 명령어를 구현한 ASF용 플러그인입니다.
- **[ResetAPIKey](https://github.com/ezhevita/ResetAPIKey)**, 선택한 봇 인스턴스의 API 키를 재설정하는 명령어를 구현한 ASF용 플러그인입니다.

### 기타

- **[ASFEnhance](https://github.com/chr233/ASFEnhance)**, 다양한 새로운 기능, 특히 명령어들로 ASF를 강화하는 플러그인입니다.
- **[ASFFreeGames](https://github.com/maxisoft/ASFFreeGames)**, reddit에 게시된 무료 Steam 게임을 자동으로 수집할 수 있게 해주는 ASF용 플러그인입니다.

---

## 통합

- **[ASFBot](https://github.com/dmcallejo/ASFBot)**, ASF와 통합되는 python으로 작성한 텔레그램 봇입니다.
- **[ASF STM userscript](https://greasyfork.org/en/scripts/404754-asf-stm)**, ASF가 제공하는 `MatchActively` 기능을 사용하지 않고, 웹 브라우저를 통해 저희 **[ASF STM listing](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin-ko-kr#publiclisting)** 의 봇들에게 자동으로 거래 제안을 보내고 싶은 분들을 위한 것입니다.
- **[simple-asf-bot](https://github.com/deluxghost/simple-asf-bot)**, ASF 연동 기능을 갖춘 또 다른 (경량화된) python 기반 telegram 봇입니다.

---

## 라이브러리

- **[ASF-IPC](https://github.com/deluxghost/ASF_IPC)**, ASF의 IPC 인터페이스와 더욱 통합되는 python 라이브러리입니다.

---

## 패키징

- **[AUR repo #1](https://aur.archlinux.org/packages/asf)**, 아치 리눅스에서 ASF를 쉽게 설치할 수 있습니다.
- **[AUR repo #2](https://aur.archlinux.org/packages/archisteamfarm-bin)**, 아치 리눅스에서 ASF를 쉽게 설치할 수 있습니다.
- **[Homebrew](https://formulae.brew.sh/formula/archi-steam-farm)**, macOS에서 ASF를 손쉽게 설치할 수 있게 해줍니다.
- **[Nix](https://search.nixos.org/packages?channel=unstable&show=ArchiSteamFarm&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)**, Nix가 설치된 배포판(distro)에서 ASF를 손쉽게 설치할 수 있게 해줍니다.
- **[NixOS](https://search.nixos.org/options?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)**, NixOS로 ASF를 구성하고 설치할 수 있게 해줍니다.
- **[Scoop](https://scoop.sh/#/apps?q=ArchiSteamFarm)**, windows에서 ASF를 손쉽게 설치할 수 있게 해줍니다.
- **[Winget](https://github.com/microsoft/winget-pkgs/tree/master/manifests/j/JustArchiNET/ArchiSteamFarm)**, windows에서 ASF를 손쉽게 설치할 수 있게 해줍니다.

---

## 도구

- **[CS2Script](https://github.com/Citrinate/CS2Script)**, **[CS2Interface](https://github.com/Citrinate/CS2Interface)** 플러그인의 도움을 받아 Counter-Strike 2 보관함(storage unit)을 관리할 수 있게 해줍니다.
- **[키 추출기](https://umaim.github.io/SKE)**, 키를 복사-붙여넣기해서 다양한 형식으로 만들 수 있으며 ASF의 `redeem` 명령을 만들 수 있습니다. 자세한 내용은 **[GitHub repo](https://github.com/PixvIO/SKE)** 를 확인하시기 바랍니다.
- **[ASF 대량 환경설정 에디터](https://github.com/genesix-eu/ASF_MCE)**, 다량의 ASF 환경설정을 더 쉽게 관리할 수 있습니다.

---

## 더 찾아보고 싶은가요?

ASF와 연동되는 모든 프로젝트를 확인하려면 GitHub의 **[ArchiSteamFarm](https://github.com/topics/archisteamfarm)** 토픽(topic)을 참고하시길 권장합니다. 다만 ASF와 무관한 프로젝트도 주로 자기 홍보를 목적으로 해당 태그를 사용하려 할 수 있으므로, 항상 한 번 더 확인해보시는 것이 좋습니다.