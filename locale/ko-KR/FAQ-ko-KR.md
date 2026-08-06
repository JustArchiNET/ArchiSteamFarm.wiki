# 자주 묻는 질문(FAQ)

저희 기본 FAQ에서는 일반적으로 가질 수 있는 표준적인 질문과 답변을 다룹니다. 덜 일반적인 문제에 대해서는 **[확장된 자주 묻는 질문(FAQ)](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Extended-FAQ-ko-KR)** 을 이용하시기 바랍니다.

# 목차

* [일반 사항](#general)
* [비슷한 도구와 비교](#comparison-with-similar-tools)
* [보안 / 개인 정보 보호 / VAC / 차단 / 서비스 약관](#security--privacy--vac--bans--tos)
* [기타](#misc)
* [이슈](#issues)

---

## 일반 사항

### ASF란 무엇인가요?
### 왜 프로그램이 제 계정에 파밍할 것이 없다고 하나요?
### 왜 ASF가 제 게임을 전부 감지하지 못하나요?
### 왜 제 계정이 제한(limited) 상태인가요?

ASF가 무엇인지 이해하기에 앞서, Steam 카드가 무엇이고 어떻게 얻는지부터 이해해야 하며, 이는 **[여기](https://steamcommunity.com/tradingcards/faq)** 공식 FAQ에 잘 설명되어 있습니다.

간단히 말해, Steam 카드는 특정 게임을 보유했을 때 받을 자격이 생기는 수집형 아이템으로, 배지 제작, Steam 마켓 판매, 또는 원하는 다른 용도로 사용할 수 있습니다.

핵심 사항을 여기서 다시 한번 언급합니다. 사람들이 일반적으로 이를 받아들이지 않고 없는 것처럼 취급하는 경우가 많기 때문입니다:

- **게임에서 카드를 받을 자격을 얻으려면 해당 게임을 본인의 Steam 계정에서 보유하고 있어야 합니다. 가족 공유(family sharing)는 소유가 아니며 인정되지 않습니다.**
- **게임이 [비공개(private)](https://help.steampowered.com/faqs/view/1150-C06F-4D62-4966)로 설정되어 있으면 안 됩니다. ASF는 파밍 중 그런 게임을 자동으로 건너뜁니다.**
- **게임을 무한정 파밍할 수는 없으며, 모든 게임에는 고정된 카드 드롭 개수가 있습니다. 카드를 모두 드롭받고 나면(보통 전체 세트의 절반 정도), 그 게임은 더 이상 파밍 대상이 아닙니다. 이미 받은 카드를 팔았든, 거래했든, 배지로 제작했든, 혹은 어떻게 됐는지 잊어버렸든 상관없이, 카드 드롭이 소진되면 그 게임은 종료된 것입니다.**
- **무료(F2P) 게임에서는 돈을 쓰지 않으면 카드를 드롭받을 수 없습니다. 이는 Team Fortress 2나 Dota 2처럼 완전히 무료(F2P)인 게임을 의미합니다. F2P 게임을 보유하고 있다고 해서 카드 드롭이 부여되지는 않습니다.**
- **보유한 게임이나 그 활성화 방식과 관계없이, [제한된(limited) 계정](https://help.steampowered.com/faqs/view/71D3-35C2-AD96-AA3A)에서는 카드를 드롭받을 수 없습니다.**
- **프로모션을 통해 무료로 얻은 유료 게임은, 스토어 페이지에 표시되는 내용과 관계없이 카드 드롭을 위해 파밍할 수 없습니다.**

보시다시피, Steam 카드는 구매한 게임을 플레이하거나, 돈을 쓴 F2P 게임을 플레이할 때 지급됩니다. 그런 게임을 충분히 오래 플레이하면 결국 해당 게임의 모든 카드가 인벤토리로 드롭되며, (나머지 절반의 세트를 얻은 후) 배지를 완성하거나, 카드를 판매하거나, 원하는 다른 무엇이든 할 수 있게 됩니다.

이제 Steam의 기본 개념을 설명했으니, ASF에 대해 설명할 수 있습니다. 프로그램 자체는 완전히 이해하기에는 상당히 복잡하므로, 모든 기술적 세부사항을 다루는 대신 아래에서 매우 단순화된 설명을 제공하겠습니다.

ASF는 제공받은 계정 정보를 사용하여, 자체 내장된 커스텀 Steam 클라이언트 구현을 통해 Steam 계정에 로그인합니다. 로그인에 성공하면, **[배지](https://steamcommunity.com/my/badges)** 페이지를 파싱하여 파밍 가능한 게임(카드 드롭이 `X`개 남은 게임)을 찾습니다. 모든 페이지를 분석하고 파밍 가능한 게임의 최종 목록을 구성한 뒤, ASF는 가장 효율적인 파밍 알고리즘을 선택하여 프로세스를 시작합니다. 이 과정은 선택한 **[카드 파밍 알고리즘](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**에 따라 달라지지만, 일반적으로는 대상 게임을 플레이하면서 주기적으로(그리고 아이템 드롭 시마다) 해당 게임이 이미 완전히 파밍되었는지 확인하는 방식입니다 - 완료되었다면, ASF는 동일한 절차로 다음 게임으로 넘어가며, 모든 게임이 완전히 파밍될 때까지 이를 반복합니다.

위 설명은 단순화된 것이며, ASF가 제공하는 수많은 추가 기능은 다루지 않는다는 점에 유의하세요. ASF의 모든 세부사항을 알고 싶다면 **[저희 위키](https://github.com/JustArchiNET/ArchiSteamFarm/wiki)**의 나머지 부분을 확인해보세요. 기술적인 세부사항을 다루지 않고, 누구나 이해할 수 있을 만큼 단순하게 설명하려고 노력했습니다 - 고급 사용자라면 더 깊이 파고들어 보시는 것을 권장합니다.

이제 프로그램으로서의 ASF는 몇 가지 마법 같은 기능을 제공합니다. 첫째, 게임 파일을 전혀 다운로드할 필요 없이 게임을 바로 "플레이"할 수 있습니다. 둘째, 일반 Steam 클라이언트와 완전히 독립적으로 작동합니다 - Steam 클라이언트가 실행 중일 필요도, 심지어 설치되어 있을 필요도 없습니다. 셋째, 자동화된 솔루션입니다 - 즉, ASF는 특별히 무엇을 하라고 지시할 필요 없이 뒤에서 모든 것을 자동으로 처리해주므로 번거로움과 시간을 절약해줍니다. 마지막으로, (예를 들어 Idle Master가 사용하는 방식인) 프로세스 에뮬레이션으로 Steam 네트워크를 속일 필요 없이, Steam 네트워크와 직접 통신할 수 있습니다. 또한 매우 빠르고 가벼워서, 큰 번거로움 없이 손쉽게 카드를 얻고 싶은 모든 사람에게 훌륭한 해결책입니다 - 다른 작업을 하는 동안 백그라운드에서 실행해두거나, 심지어 오프라인 모드로 게임을 플레이하는 동안에도 특히 유용합니다.

위 내용들은 모두 좋지만, ASF에는 Steam에 의해 강제되는 몇 가지 기술적 한계도 있습니다 - 보유하지 않은 게임은 파밍할 수 없고, 강제된 한도를 넘어서는 추가 드롭을 얻기 위해 게임을 무한정 파밍할 수도 없으며, 사용자가 직접 플레이 중인 동안에는 파밍할 수 없습니다. ASF의 작동 방식을 고려하면 이는 모두 "논리적으로 당연한" 내용이지만, ASF에는 초능력이 없으며 물리적으로 불가능한 일은 하지 않는다는 점을 짚어두고 싶습니다 - 이는 기본적으로 다른 사람에게 다른 PC에서 본인의 계정으로 로그인해서 대신 게임을 파밍해달라고 부탁하는 것과 동일합니다.

정리하자면 - ASF는 받을 자격이 있는 카드를 큰 번거로움 없이 드롭받을 수 있도록 도와주는 프로그램입니다. 이 외에도 여러 다른 기능을 제공하지만, 지금은 이 부분에 집중하겠습니다.

---

### 내 계정 비밀번호를 넣어야 하나요?

**예**. ASF는 Steam 네트워크와의 상호작용에 동일한 방식을 사용하기 때문에, 공식 Steam 클라이언트와 마찬가지로 계정 정보를 필요로 합니다. 다만 이것이 반드시 계정 정보를 ASF config에 저장해야 한다는 의미는 아닙니다. `SteamLogin`과 `SteamPassword`를 비워둔 채 ASF를 계속 사용하면서, 필요할 때마다 ASF를 실행할 때마다 해당 정보를 입력할 수도 있습니다 (그 외 여러 로그인 정보도 마찬가지이며, 자세한 내용은 설정 문서를 참고하세요). 이 방식으로는 정보가 어디에도 저장되지 않지만, 물론 이 경우 ASF는 사용자의 도움 없이 자동으로 시작될 수 없습니다. ASF는 **[보안](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Security)**을 강화할 수 있는 여러 다른 방법도 제공하므로, 고급 사용자라면 위키의 해당 부분을 자유롭게 읽어보시기 바랍니다. 고급 사용자가 아니고 계정 정보를 ASF config에 저장하고 싶지 않다면, 그렇게 하지 말고 ASF가 요청할 때마다 필요에 따라 직접 입력하면 됩니다.

ASF 도구는 개인적인 사용을 위한 것이며, 사용자의 계정 정보는 절대 본인 컴퓨터 밖으로 전송되지 않는다는 점을 유의하세요. 또한 그 정보를 누구와도 공유하지 않으므로, 많은 사람이 종종 잊는 매우 중요한 사항인 **[Steam 이용약관(ToS)](https://store.steampowered.com/subscriber_agreement)**을 준수하게 됩니다. 본인의 정보를 저희 서버나 어떤 제3자에게도 전송하지 않으며, 오직 Valve가 운영하는 Steam 서버로만 직접 전송됩니다. 저희는 사용자의 계정 정보를 알지 못하며, config에 저장했든 안 했든 이를 복구해드릴 수도 없습니다.

---

### 카드가 나올때까지 얼마나 오래 기다려야 하나요?

**걸리는 시간만큼 기다려야 합니다** - 정말입니다. 각 게임의 파밍 난이도는 개발사/퍼블리셔가 설정하며, 카드가 얼마나 빠르게 드롭되는지는 전적으로 그들에게 달려 있습니다. 대부분의 게임은 30분 플레이당 1개의 드롭을 지급하지만, 카드 하나가 드롭되기까지 몇 시간을 플레이해야 하는 게임도 있습니다. 이에 더해, **[성능(performance)](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)** 섹션에서 언급한 대로, 아직 충분히 플레이하지 않은 게임에서는 카드 드롭을 받지 못하도록 계정이 제한될 수도 있습니다. ASF가 특정 게임을 얼마나 오래 파밍해야 하는지 추측하려 하지 마세요 - 이는 사용자도, ASF도 결정할 수 있는 부분이 아닙니다. 이를 더 빠르게 만들기 위해 할 수 있는 것은 아무것도 없으며, 카드가 제때 드롭되지 않는 것과 관련된 "버그"도 존재하지 않습니다 - 카드 드롭 과정은 사용자도, ASF도 제어할 수 없습니다. 가장 좋은 경우, 평균 30분당 1개의 드롭을 받게 됩니다. 가장 나쁜 경우, ASF를 시작한 지 4시간이 지나도 카드를 하나도 받지 못할 수 있습니다. 이 두 상황 모두 정상적인 것이며, 저희 **[성능(performance)](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)** 섹션에서 다루고 있습니다.

---

### 농사가 너무 오래 걸립니다. 어떻게든 속도를 높일 수 있나요?

파밍 속도에 큰 영향을 미치는 유일한 요소는 봇 인스턴스에서 선택한 **[카드 파밍 알고리즘](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**입니다. 그 외의 모든 것은 영향이 미미하며 파밍을 더 빠르게 만들지 않습니다. 오히려 ASF 프로세스를 여러 번 실행하는 것과 같은 일부 행동은 **오히려 상황을 더 악화**시킬 수 있습니다. 파밍 과정의 매 순간까지 최대한 활용하고 싶다는 강한 욕구가 있다면, ASF는 `FarmingDelay`와 같은 핵심 파밍 변수를 미세 조정할 수 있게 해줍니다 - 이 모든 변수는 **[설정 문서](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**에 설명되어 있습니다. 다만 말씀드린 것처럼 그 효과는 미미하며, 해당 계정에 맞는 적절한 카드 파밍 알고리즘을 선택하는 것만이 파밍 속도에 크게 영향을 줄 수 있는 유일한 핵심 선택이고, 그 외의 것들은 순전히 부수적인 요소일 뿐입니다. 파밍 속도를 걱정하는 대신, 그냥 ASF를 실행하고 맡겨두세요 - 제가 생각해낼 수 있는 가장 효과적인 방식으로 작동하고 있음을 장담할 수 있습니다. 덜 신경 쓸수록 더 만족하실 겁니다.

---

### 하지만 ASF는 X 시간이 걸릴거라고 했는데요.

ASF는 드롭받아야 할 카드 수와 선택한 알고리즘을 기반으로 대략적인 예상치를 제공하지만, 이는 실제로 파밍에 소요될 시간과는 전혀 다르며, 실제 시간은 대체로 이보다 더 깁니다. ASF는 최상의 경우만을 가정하며 Steam 네트워크의 이상 현상, 인터넷 연결 끊김, Steam 서버 과부하 등을 고려하지 않기 때문입니다. 이는 ASF가 파밍하는 데 걸리는 시간에 대한 대략적인 지표(주로 최상의 경우 기준)로만 참고해야 하며, 실제 시간은 경우에 따라 상당히 다를 수 있습니다. 위에서 언급했듯이, 특정 게임이 얼마나 오래 파밍될지 추측하려 하지 마세요. 이는 사용자도, ASF도 결정할 수 있는 부분이 아닙니다.

---

### ASF가 제 안드로이드/스마트폰에서 작동할 수 있나요?

ASF는 작동하는 .NET 구현이 필요한 C# 프로그램입니다. 안드로이드는 .NET 6.0부터 유효한 플랫폼이 되었지만, **[ASP.NET 런타임이 안드로이드에서 사용 불가능하다는 점](https://github.com/dotnet/aspnetcore/issues/35077)** 때문에 현재 ASF를 안드로이드에서 구동하는 데 큰 걸림돌이 있습니다. 네이티브 옵션은 없지만, ARM 아키텍처용 GNU/Linux 빌드는 제대로 작동하므로, **[Linux Deploy](https://play.google.com/store/apps/details?id=ru.meefik.linuxdeploy)**와 같은 것을 사용해 Linux를 설치한 뒤 해당 Linux chroot 환경에서 평소처럼 ASF를 사용하는 것은 충분히 가능합니다.

ASF의 모든 요구사항이 충족되면(혹은 충족될 경우), 공식 안드로이드 빌드 출시를 검토할 예정입니다.

---

### ASF가 CS:GO나 Unturned 같은 Steam 게임의 아이템도 파밍할 수 있나요?

**아니요**, 이는 **[Steam 이용약관(ToS)](https://store.steampowered.com/subscriber_agreement)**에 위배되며, Valve는 최근 TF2 아이템 파밍에 대한 커뮤니티 차단 조치를 통해 이를 명확히 밝힌 바 있습니다. ASF는 Steam 카드 파밍 프로그램이지 게임 아이템 파머가 아닙니다 - 게임 아이템을 파밍하는 기능은 전혀 없으며, 주로 Steam 이용약관 위반이라는 이유로 향후에도 그런 기능을 추가할 계획이 전혀 없습니다. 이에 대해서는 문의하지 말아 주세요 - 기대할 수 있는 최선의 결과는 불만 가득한 사용자로부터의 신고와 그로 인한 문제뿐입니다. CS:GO 방송에서 드롭스를 파밍하는 것과 같이, 다른 모든 종류의 파밍에도 동일하게 적용됩니다. ASF는 오로지 Steam 트레이딩 카드에만 집중합니다.

---

### 어떤 게임을 파밍할지 직접 선택할 수 있나요?

**네**, 여러 가지 방법으로 가능합니다. 기본 파밍 대기열 순서를 변경하고 싶다면, `FarmingOrders` **[봇 설정 속성](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#bot-config)**을 사용하면 됩니다. 특정 게임을 자동 파밍 대상에서 수동으로 블랙리스트 처리하고 싶다면, `fb` **[명령어](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**로 제공되는 idle 블랙리스트를 사용할 수 있습니다. 모든 것을 파밍하되 일부 앱에 다른 것보다 우선순위를 주고 싶다면, `fq` **[명령어](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**로 제공되는 idle 우선순위 대기열을 사용하면 됩니다. 마지막으로, 원하는 특정 게임만 파밍하고 싶다면 봇의 **[`FarmingPreferences`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#farmingpreferences)**에서 `FarmPriorityQueueOnly`를 지정하고, 선택한 앱을 idle 우선순위 대기열에 추가하면 됩니다.

위에서 설명한 자동 카드 파밍 모듈을 관리하는 것 외에도, `play` **[명령어](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**로 ASF를 수동 파밍 모드로 전환하거나, `GamesPlayedWhileIdle` **[봇 설정 속성](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#bot-config)**과 같은 다른 여러 외부 설정을 사용할 수도 있습니다.

---

### 카드 드롭에는 관심이 없고, 대신 플레이 시간을 채우고 싶은데, 가능한가요?

네, ASF는 여러 가지 방법으로 이를 가능하게 해줍니다.

이를 위한 가장 좋은 방법은 **[`GamesPlayedWhileIdle`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#gamesplayedwhileidle)** 설정 속성을 활용하는 것입니다. 이 속성은 ASF가 파밍할 카드가 없을 때 지정한 appID를 플레이합니다. 다른 게임에서 카드 드롭이 있더라도 지정한 게임을 항상 플레이하고 싶다면, **[`FarmPriorityQueueOnly`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#farmingpreferences)**와 함께 사용하여 명시적으로 지정한 게임만 카드 드롭을 위해 파밍하도록 하거나, 또는 **[`FarmingPausedByDefault`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#farmingpreferences)**를 사용하여 직접 재개하기 전까지 카드 파밍 모듈이 일시 정지 상태로 유지되도록 할 수 있습니다.

**[`play`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands#commands-1)** 명령어를 사용하여 선택한 게임을 ASF가 플레이하도록 할 수도 있습니다. 다만, `play`는 지속적인 상태가 아니므로 일시적으로 플레이하고 싶은 게임에만 사용해야 한다는 점에 유의하세요. 예를 들어 Steam 네트워크 연결이 끊기면 ASF는 기본 상태로 되돌아갑니다. 따라서, 선택한 게임을 정말로 짧은 시간 동안만 실행한 후 일반적인 흐름으로 되돌아가고자 하는 경우가 아니라면 `GamesPlayedWhileIdle`을 사용하는 것을 권장합니다.

---

### 저는 Linux / macOS 사용자인데, 제 OS에서 지원되지 않는 게임도 ASF가 파밍해주나요? 32비트 OS에서 ASF를 실행하면 64비트 게임도 파밍되나요?

네, ASF는 실제 게임 파일을 다운로드하지도 않으므로, 플랫폼이나 기술적 요구사항과 관계없이 Steam 계정에 연결된 모든 라이선스에 대해 작동합니다. 특정 지역에 묶인 게임(지역 제한 게임)의 경우에도 해당 지역에 있지 않아도 작동할 가능성이 높지만, 이를 보장하지는 않습니다 (저희가 마지막으로 시도했을 때는 작동했습니다).

---

## 비슷한 도구와 비교

---

### ASF가 Idle Master와 비슷한 건가요?

두 프로그램의 유일한 공통점은 카드 드롭을 받기 위해 Steam 게임을 파밍한다는 일반적인 목적뿐입니다. 실제 파밍 방식, 프로그램 구조, 기능, 호환성, 사용된 알고리즘, 특히 소스 코드 자체를 포함한 그 외 모든 것은 완전히 다르며, 두 프로그램은 핵심 기반조차 서로 공통점이 전혀 없습니다 - IM은 .NET Framework에서 실행되고, ASF는 .NET (Core)에서 실행됩니다. ASF는 단순한 코드 수정으로는 해결할 수 없었던 IM의 문제들을 해결하기 위해 만들어졌습니다 - 이 때문에 ASF는 IM의 코드 한 줄, 심지어 일반적인 아이디어조차 사용하지 않고 처음부터 새로 작성되었습니다. 그 코드와 아이디어들은 애초에 근본적으로 결함이 있었기 때문입니다. IM과 ASF는 Windows와 Linux 같은 관계입니다 - 둘 다 운영체제이고 PC에 설치할 수 있지만, 비슷한 목적을 수행한다는 것 외에는 서로 거의 공통점이 없습니다.

이런 이유로 IM에 대한 기대치를 기준으로 ASF를 IM과 비교해서는 안 됩니다. You should treat ASF and IM as entirely independent programs with their own exclusive sets of features. Some of them indeed overlap and you can find a particular feature in both of them, but very rarely, as ASF is serving its purpose with entirely different approach compared to IM.

---

### Is it worth it to use ASF, if I'm currently using Idle Master and it works fine for me?

**예**. ASF is much more reliable and includes many built-in functions that are **crucial** regardless of the way how you farm, that IM simply doesn't offer.

ASF has proper logic for **unreleased games** - IM will attempt to farm games that have cards added already, even if they weren't released yet. Of course, it's not possible to farm those games until release date, so your farming process will be stuck. This will require you to either add it to the blacklist, wait for release, or skip manually. Neither of those solutions is good, and all of them require your attention - ASF automatically skips farming of unreleased games (temporarily), and returns back to them later when they are, completely avoiding the problem and dealing with it efficiently.

ASF also has proper logic of **series** videos. There are many videos on Steam that have cards, yet are announced with wrong `appID` on the badges page, such as **[Double Fine Adventure](https://store.steampowered.com/app/402590)** - IM will falsely farm wrong `appID`, which will yield no drops and process being stuck. Once again, you'll need to either blacklist it or skip manually, both requiring your attention. ASF automatically discovers proper `appID` for farming which does result in card drops.

In addition to that, ASF is **much more stable and reliable** when it comes to network problems and Steam quirks - it works most of the time and doesn't require your attention at all once configured, while IM often breaks for many people, requires extra fixes or simply doesn't work regardless. It's also fully dependent on your Steam client, which means that it can't work when your Steam client is experiencing any serious issues. ASF is working properly as long as it can connect to Steam network, and doesn't require Steam client running or even being installed.

Those are 3 **very important** points why you should consider using ASF, as they directly affect everybody farming Steam cards and there is no way to say "this doesn't consider me", since Steam maintenances and quirks are happening to everybody. There are dozen of extra less and more important reasons which you may learn about in the rest of the FAQ. So shortly speaking, **yes**, you should use ASF even when you don't need any extra ASF feature that is available when compared to IM.

In addition to that, IM is officially discontinued and can break completely in the future, without anybody bothering to fix it, considering existence of much more powerful solutions (not only ASF). IM already doesn't work for a lot of people, and that number is only going up, not down. You should avoid using obsolete software in the first place, not only IM but all other deprecated programs as well. No active maintainer means that nobody cares whether it works or not and **nobody is responsible for its functionality**, which is a crucial matter in terms of security. It's enough that there will be a critical bug causing actual problems to Steam infrastructure - with nobody fixing it, Steam can issue another ban wave in which you'll get hit without even being aware of this being an issue, as already happened to people using, guess what, obsolete version of ASF.

---

### What interesting features ASF offers that Idle Master does not?

It depends what you consider "interesting" for you. If you plan to farm more accounts than one then the answer is already obvious since ASF allows you to farm all of them with one superior solution, saving resources, hassle, and compatibility issues. However, if you're asking that question then most likely you don't have this particular need, so let's evaluate other benefits that apply to one single account used in ASF.

First and foremost, you have some built-in features mentioned **[above](#is-it-worth-it-to-use-asf-if-im-currently-using-idle-master-and-it-works-fine-for-me)** that are core for farming regardless of your end-goal, and very often that alone is already enough to consider using ASF. But you already know that, so let's move onto some more interesting features:

- **You can farm offline** (`OnlineStatus` in `Offline` setting). Farming offline makes it possible for you to skip your Steam in-game status entirely, which allows you to farm with ASF while showing "Online" on Steam at the same time, without your friends even noticing that ASF is playing a game on your behalf. This is superior feature, since it allows you to remain online in your Steam client, while not annoying your friends with constant game changes, or misleading them into thinking that you're playing a game while in reality you're not. This point alone makes it worthwhile to use ASF if you respect your own friends, but it's only the beginning. It's also nice to note that this feature has nothing to do with Steam privacy settings - if you launch the game yourself, then you'll properly show as in-game to your friends, making only ASF part invisible and not affecting your account at all.

- **You can skip refundable games** (`SkipRefundableGames` in bot's `FarmingPreferences` feature). ASF has proper built-in logic for refundable games and you can configure ASF to not farm refundable games automatically. This allows you to evaluate yourself if your newly-bought game from Steam store was worth your money, without ASF trying to drop cards from it as soon as possible. If you play it for 2+ hours, or 2 weeks pass since your purchase, then ASF will proceed with that game as it's not refundable anymore. Until then you have full control whether you enjoy it or not and you can easily refund it if needed, without having to manually blacklist that game or not use ASF for entire duration.

- **You can skip unplayed games** (`SkipUnplayedGames` in bot's `FarmingPreferences` feature). ASF has proper built-in logic for hours in games and you can configure ASF to not farm unplayed games automatically. This allows you to control yourself the games you play and farm, without having to manually blacklist all of them or skip using ASF entirely.

- **You can automatically mark new items as received** (`BotBehaviour` of `DismissInventoryNotifications` feature). Farming with ASF will result in your account receiving new card drops. You already know that this is going to happen, so let ASF clear that useless notification for you, ensuring that only important things will raise your attention. Of course, only if you want to.

- **You can customize preferred farming order with more available options** (`FarmingOrders` feature). Perhaps you want to farm your newly bought games first? Or your oldest ones? According to number of card drops? 이미 제작한 배지 레벨 순서로? 플레이 시간 순서로? 알파벳순으로? AppID 순서로? 아니면 완전 무작위로? 이는 전적으로 사용자가 결정할 문제입니다.

- **ASF는 세트 완성을 도와줄 수 있습니다** (`SteamTradeMatcher` 기능이 포함된 `TradingPreferences`). 조금 더 고급 설정을 활용하면, ASF를 **[STM](https://www.steamtradematcher.com)** 제안을 자동으로 수락하는 완전한 기능의 사용자 봇으로 만들 수 있으며, 사용자의 개입 없이도 매일 세트 매칭을 도와줍니다. ASF에는 자체 ASF 2FA 모듈까지 포함되어 있어, Steam 모바일 인증기를 가져와서 확인(confirmation) 수락 과정까지 전체를 완전히 자동화할 수 있습니다. 아니면, 직접 수동으로 수락하고 ASF는 그 거래를 준비만 해주기를 원하시나요? 이 역시 전적으로 사용자가 결정할 문제입니다.

- **ASF는 백그라운드에서 키를 대신 등록해줄 수 있습니다** (**[백그라운드 게임 등록기(background games redeemer)](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Background-games-redeemer)** 기능). 여러 번들에서 나온 수백 개의 키를 가지고 있지만, 여러 창을 계속 넘나들며 매번 Steam 이용약관에 동의하면서 직접 등록하기 귀찮으실 수 있습니다. 키 목록을 ASF에 복사해서 붙여넣고 알아서 처리하도록 맡기는 건 어떨까요? ASF는 백그라운드에서 해당 키들을 자동으로 등록하며, 각 등록 시도가 어떻게 진행되었는지 알려주는 적절한 출력을 제공합니다. 게다가, 수백 개의 키를 등록하다 보면 언젠가는 반드시 Steam으로부터 rate limit(속도 제한)에 걸리게 되는데, ASF는 이를 알고 있어 rate limit이 풀릴 때까지 인내심 있게 기다렸다가 중단된 지점부터 다시 이어서 처리합니다.

이런 식으로 **[ASF 위키](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home)** 전체를 통해 프로그램의 모든 기능을 하나하나 짚어드릴 수도 있지만, 어딘가에서는 선을 그어야겠지요. 이상이 ASF 사용자로서 누리실 수 있는 기능 목록입니다. 이 중 단 하나만으로도 다시는 돌아보지 않을 만한 확실한 이유가 될 수 있으며, 저희는 실제로 **많은** 기능을 소개해드렸고, 저희 위키의 나머지 부분에서 훨씬 더 많은 내용을 알아보실 수 있습니다. 아, 그리고 간단하게 설명하고자 ASF의 API를 통해 직접 명령어를 스크립트로 작성할 수 있는 기능이나 훌륭한 봇 관리 기능 같은 것은 자세히 다루지도 않았습니다.

---

### ASF가 Idle Master보다 빠른가요?

**예**, 비록 설명은 좀 복잡합니다만.

On each new process spawned and terminated on your system, steam client automatically sends a request containing all of your games that you're currently playing - this way steam network can calculate hours and make cards drop. However, steam network counts your time played in 1-second intervals, and sending new request resets the current status. In other words, if you did spawn/kill new process every 0.5 second, you'd never drop any card because every 0.5 second steam client would send a new request and steam network would never count even 1 second of play time. Moreover, because of how operating system works, it's actually quite common to see new processes being spawned/terminated without you even doing anything, so even if you're doing nothing on your PC - there are many processes still working in the background, spawning/terminating other processes all the time. Idle master is based on steam client, so this mechanism affects you if you're using it.

ASF is not based on steam client, it has its own steam client implementation. Thanks to that, what ASF is doing, is not spawning any process, but actually sending one, real request to steam network that we started playing a game. This is the same request that would be sent by steam client, but because we have actual control over the ASF steam client, we don't need to spawn new processes, and we're not mimicking steam client regarding send request on every process change, so the mechanism explained above doesn't affect us. Thanks to that, we never interrupt that 1 second interval on steam web side, and that enhances our farming speed.

---

### 그 차이가 인식할만한가요?

아니오. The interrupts that are happening with normal steam client and idle master have negligible effect on the card drops, so it's not any noticeable difference that would make ASF superior.

However, there **is** a difference, and you can clearly notice that, as depending on how busy your OS is, cards **will** drop faster, from a few seconds to even a few minutes, if you're extremely unlucky. Although I wouldn't consider using ASF only because it drops cards faster, as both ASF and Idle Master are affected by how steam web works, ASF just interacts with steam web more effectively, while Idle Master can't control what steam client is actually doing (so it's not Idle Master's fault, but steam client's itself).

---

### Can ASF farm multiple games at once?

**예**, ASF는 선택된 **[카드 농사 알고리즘](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-ko-KR)** 에 기초해서 해당 기능을 언제 사용할지를 더 잘 압니다. Card drops rate when farming multiple games is close to zero, this is why ASF is using multiple games farming exclusively for hours in order to overcome `HoursUntilCardDrops` faster, for up to `32` games at once. This is also why you should focus on configuration part of the ASF, and let algorithms decide what is the best way to achieve the goal - what you think is right, is not necessarily right in reality, farming multiple games at once will not provide you with any card drops.

---

### ASF가 게임을 빠르게 넘길 수 있나요?

**아니오**, ASF는 **[Steam glitches](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-ko-KR#steam-glitches)** 의 사용을 지원하지도, 권장하지도 않습니다..

---

### Can ASF automatically play each game for X hours before cards are added?

**아니오**, 스팀 카드 시스템의 전체적 변화점은 가짜 통계와 유령 플레이어와 싸우도록 되어있는 것입니다. ASF는 필요한 것보다 더 기여하지는 않을 것이며, 그러한 기능을 추가하는 것은 계획되어있지 않고 일어나지 않을 것입니다. If your game receives card drops in usual way, ASF will farm them as soon as possible.

---

### ASF가 농사짓는 동안 게임을 플레이할 수 있나요?

**아니오**. ASF, unlike some other tools that integrate with your Steam client, has its independent implementation of that client included, and Steam network allows only **one Steam client at a time** to play a game. You can however disconnect ASF any time you like by starting a game (and clicking "OK" when asked if Steam network should disconnect other client) - ASF will then patiently wait till you're done playing, and resume the process afterwards. Alternatively, you can still play in offline mode anytime you like, if that is satisfying for you.

Keep in mind that cards drop rate when playing multiple games is close to zero anyway, therefore there are no direct benefits from being able to do that with some other tools, while there are strong benefits of no interfering with other games launched with ASF, which is crucial e.g. VAC-wise.

---

## 보안 / 개인 정보 보호 / VAC / 차단 / 서비스 약관

---

### ASF를 사용하면 VAC 차단을 받나요?

No, it's not possible because ASF (unlike some other tools, such as Idle Master, SGI or SAM) does not interfere in any way with steam client nor its processes. It's physically impossible to get VAC ban for using ASF, even during playing on secured servers while ASF is running - this is because **ASF doesn't even require Steam Client being installed at all** in order to work properly. ASF is one of the only few farming programs that can currently guarantee being VAC-free.

---

### Can using ASF prevent me from playing on VAC-secured servers, as stated **[here](https://help.steampowered.com/faqs/view/22C0-03D0-AE4B-04E8)**?

ASF does not require Steam client being running or even installed at all. According to this concept, it should **not** cause any VAC-related issues, because ASF guarantees lack of interfering with Steam client and all its processes - this is the main point when talking about VAC-free guarantee that ASF offers.

According to users and best of my knowledge, this is the case right now, as nobody reported any issues like stated in the link above while using ASF. We couldn't reproduce the issue above with ASF as well, while clearly reproducing it with Idle Master.

However, keep in mind that Valve could still add ASF to the blacklist at some point, but it's a complete nonsense as even if they do that, you could still play VAC-secured games from your PC, and use ASF at the same time e.g. on your server, so I'm pretty sure that they know very well that ASF should not be a suspect VAC-wise, and they won't make our lifes harder by blacklisting ASF for no reason. Still, in the worst case you'll be unable to play, like stated above, because VAC-free guarantee of ASF is still here regardless if Steam blacklists ASF binary, or not (and you can still launch ASF on any other machine without Steam client being installed at all). Right now there is no need to do any of that, and let's hope it stays like this.

---

### 안전한가요?

If you ask if ASF is safe as a software, which means that it won't cause any damage to your computer, won't steal your private data, install viruses or any other stuff like that - it is safe. ASF is free of malware, data stealing, cryptocurrency miners and any (and all) other doubtful behaviour that can be considered malicious or unwanted by the user. In addition to that we have a dedicated **[remote communication](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** section which covers our privacy policy and ASF behaviour that goes beyond what you configured the program to do yourself.

Our code is open-source, and distributed binaries are always compiled from **[publicly available sources](https://en.wikipedia.org/wiki/Open-source_software)** by **[automated and trusted continuous integration systems](https://en.wikipedia.org/wiki/Build_automation)**, and not even developers themselves. Each build is reproducible by following our build script and will result in exactly the same, **[deterministic](https://en.wikipedia.org/wiki/Deterministic_system)** IL (binary) code. If you for whatever reason don't trust our builds, you can always compile and use ASF from source, including all libraries that ASF is using (such as SteamKit2), which are open-source too.

In the end however, it's always a matter of trust to the developer(s) of your application, so you should decide yourself if you consider ASF safe or not, potentially supporting your decision with technical arguments specified above. Do not blindly believe something only because we said so - check yourself, as that's the only way to make sure.

---

### Can I get banned for this?

In order to answer that question, we should take a closer look at **[Steam ToS](https://store.steampowered.com/subscriber_agreement)**. Steam doesn't prohibit using of multiple accounts, in fact, **[it allows it](https://help.steampowered.com/faqs/view/7EFD-3CAE-64D3-1C31#share)** implying that you can use same mobile authenticator on more than one account. What it however doesn't allow is sharing accounts with other people, but we're not doing that here.

The only real point that considers ASF is the following:
> You may not use Cheats, automation software (bots), mods, hacks, or any other unauthorized third-party software, to modify or automate any Subscription Marketplace process.

The question is what in fact is Subscription Marketplace process. As we can read:

> An example of a Subscription Marketplace is the Steam Community Market

We're not modifying or automating subscription marketplace process, if by subscription marketplace we understand steam community market or steam store. However...

> Valve may cancel your Account or any particular Subscription(s) at any time in the event that (a) Valve ceases providing such Subscriptions to similarly situated Subscribers generally, or (b) you breach any terms of this Agreement (including any Subscription Terms or Rules of Use).

Therefore, as with every Steam software, ASF is not authorized by Valve and I cannot guarantee that you won't be suspended if Valve suddenly decides that they're banning accounts using ASF now. This is extremely unlikely considering the fact that ASF is being used on more than a few million of Steam accounts, since its first release that happened over 10 years ago - but still a possibility, regardless of actual probability.

Especially because:
> In regard to all Subscriptions, Content and Services that are not authored by Valve, Valve does not screen such third-party content available on Steam or through other sources. Valve assumes no responsibility or liability for such third party content. Some third-party application software is capable of being used by businesses for business purposes - however, you may only acquire such software via Steam for private personal use.

However, Valve clearly acknowledges "Steam idlers" existing, as stated **[here](https://help.steampowered.com/faqs/view/22C0-03D0-AE4B-04E8)**, so if you asked me, I'm pretty sure that if they weren't fine with them, they'd already do something instead of pointing out that they could cause problems VAC-wise. The key word here is **Steam** idlers, for example ASF, and not **game** idlers.

Please note that above is only our interpretation of **[Steam ToS](https://store.steampowered.com/subscriber_agreement)** and various points - ASF is licensed under Apache 2.0 License, which clearly states:

```
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
```

You're using this software at your own risk. It's extremely unlikely that you can get banned for that, but if you do, you can blame only yourself for that.

---

### Did anybody get banned for it?

**Yes**, we had at least a few incidents so far that resulted in some kind of Steam suspension. Whether ASF itself was the root cause or not is entirely different story that we'll probably never get to know.

First case involved a guy with over 1000+ bots getting trade banned (together with all bots), most likely due to excessive usage of `loot ASF` executed on all bots at once, or other suspicious one-side amount of trades in a very short time.

> Hello XXX, Thank you for contacting Steam Support. It looks like this account was used to manage a network of bot accounts. Botting is a violation of the Steam Subscriber Agreement.

Please, use some common sense and don't assume that you can do such crazy things only because ASF allows you to do that. Doing `loot ASF` on over 1k of bots can be easily considered a **[DDoS](https://en.wikipedia.org/wiki/DDoS)** attack, and personally I'm not shocked that somebody got banned for such a thing. Keep minimum of fair use in regards to Steam service, and **most likely** you'll be fine.

Second case involved a guy with 170+ bots getting banned during Steam's 2017 Winter Sale.

> Your account was blocked for violation of the agreement of the subscriber Steam. Judging by the exchanges and other factors, this account was used to illegally collect collectible cards on Steam, as well as related and not only commercial activities. The account has been permanently blocked and Steam Support can not provide additional support on this issue.

This case is once again very hard to analyze, because of vague response from Steam support that barely offers any details. Based on my personal thoughts, this user probably exchanged Steam cards for some kind of money (level up bot?) or in some other way tried to cash out on Steam. In case you were unaware, this is also illegal according to **[Steam ToS](https://store.steampowered.com/subscriber_agreement)**. We're not in position to tell you what you can do with the trading cards obtained through ASF - but the user in question definitely didn't just craft badges with them.

Third case involved user with 120+ bots being banned for breach of **[Steam online conduct](https://store.steampowered.com/online_conduct?l=english)**.

> Hello XXX, Thank you for contacting Steam Support. This and other accounts were used for flooding our network infrastructure, which is a violation of Steam online conduct. The account has been permanently blocked and Steam Support can not provide additional support on this issue.

This case is a bit easier to analyze because of extra details provided by the user. Apparently the user was using **a very outdated ASF version** that included a bug causing ASF to send excessive number of requests to Steam servers. The bug itself did not exist at first but was activated due to Steam breaking change that was fixed in future version. **ASF is supported only in [latest stable version](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest) released on GitHub**.

You can't assume that some outdated ASF version will work the same as it used to work forever, especially because Steam is constantly changing regardless whether you like it or not. If such thing happens globally, it's quickly being patched up and released to all users as a bugfix. Valve won't suddenly ban over a million of ASF users due to our or their mistake, for obvious reasons. However, if you intentionally resign from using up-to-date ASF, then by definition you're in a very small minority of users that are **exposed to incidents like these** due to **no support**, as there is nobody watching over your outdated version of ASF, nobody fixing it and nobody ensuring that you won't get outright banned by just launching it. **Please use up-to-date software**, not only ASF, but all other applications as well.

The most recent case happened around June of 2021, according to the user:

> Using your program, I have been making booster packages with 28 accounts for 3 years and with 128 accounts for the last 6 months. I was online with maximum 15 accounts simultaneously to make booster packs and send them to the main account. Last month, I increased the number of online accounts simultaneously to 20, and 1 week after that, all of my accounts were banned. This email is not to blame you, on the contrary, I was always aware of the consequences. I wanted you to know what types of behavior result in a permanent ban.

It's hard to say whether increase in concurrent accounts online was the direct reason for the ban, I wouldn't count on that, instead I believe that the number of accounts alone was the main culprit, increased concurrency of online accounts probably just drew attention to the user in question, as he clearly had far more bots than our recommendation.

---

All of the incidents above have one thing in common - ASF is just a tool and it's **your** decision how you're going to make use of it. You do not get banned for using ASF directly, but for **how** you're using it. It can be a helper tool farming just one single account, or a massive farming network made from thousands of bots. In any case, I'm not offering legal advice, and you should decide yourself about your ASF usage in the first place. I'm not hiding any information that could help you, e.g. the fact that ASF got some people banned (and in what context), as I have no reason to - it's your choice what you want to do with that information.

If you ask me - use some common sense, avoid owning more bots than our recommendation, do not send hundreds of trades at the same time, always use up-to-date ASF version and you _should_ be fine. Every single incident of this nature for **some reason** always happened to people that have disregarded our recommendations, best practices and suggestions, believing that they know better than us e.g. how many bots they can run. Whether it's just a coincidence or some actual factor, that's up to you to decide. We're not offering any legal advice, only giving you our thoughts that you can find useful, or disregard them entirely and operate only on facts linked above.

---

### What privacy information ASF discloses?

You can find detailed explanation in **[remote communication](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** section. You should review it if you care about your privacy, e.g. if you're wondering why accounts being used in ASF are joining our Steam group. ASF doesn't collect any sensitive information, and doesn't share it with any third-parties.

---

## 기타

---

### I'm using unsupported OS such as 32-bit Windows, can I still use the latest version of ASF?

Yes, and that version is not unsupported in any way, just not officially built. Check out **[compatibility](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility)** section for generic variant. ASF doesn't have any strong dependency upon the OS, and it can work anywhere where you can get a working .NET runtime, which includes 32-bit Windows, even if there is no `win-x86` OS-specific package from us.

---

### ASF는 대단합니다! 기부를 할 수 있나요?

Yes, and we're very happy to hear that you're enjoying our project! You can find various donation possibilities under every **[release](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** and also **[on the main page](https://github.com/JustArchiNET/ArchiSteamFarm)**. It's nice to note that in addition to generic money donations we also accept Steam items, so nothing is stopping you from donating skins, keys or a small part of the cards that you've farmed with ASF if you'd like to. Thank you in advance for your generosity!

---

### I'm using Steam parental PIN to protect my account, do I need to input it somewhere?

Yes, you must set it in `SteamParentalCode` bot config property. This is mainly because ASF does access many protected parts of your Steam account and it's impossible for ASF to operate without it.

---

### I don't want ASF to farm any games by default, yet I want to use extra ASF features. Is this possible?

Yes, if you just want to start ASF with paused cards farming module, you can set `FarmingPausedByDefault` in `FarmingPreferences` bot config property in order to achieve that. This will allow you to `resume` it during runtime.

If you want to completely disable cards farming module and ensure that it'll never run without you explicitly telling it otherwise, then we recommend to set `FarmPriorityQueueOnly` in bot's `FarmingPreferences`, which instead of just pausing it, will disable the farming completely until you add the games to idle priority queue yourself.

With cards farming module paused/disabled, you can make use of extra ASF features, such as `GamesPlayedWhileIdle`.

---

### Can ASF minimize to tray?

ASF is a console app, there is no window to be minimized, because window is created for you by your OS. You can however use any third-party tool capable of doing so, such as **[RBTray](https://github.com/benbuck/rbtray)** for Windows, or **[screen](https://linux.die.net/man/1/screen)** for Linux/macOS. Those are only examples, there are many other apps with similar functionality.

---

### Does using ASF preserve eligibility for receiving booster packs?

**Yes**. ASF is using the same method to log in to Steam network as the official client, therefore it also preserves ability to receive booster packs for accounts that are being used in ASF. Moreover, preserving that ability doesn't even require logging in into Steam community, so you can safely use `OnlineStatus` in `Offline` setting if you'd like to.

---

### Is there any way to communicate with ASF?

Yes, through several different ways. Check out **[commands](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** section for more info.

---

### I'd like to help with ASF translation, what do I need to do?

Thank you for your interest! You can find all details in our **[localization](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Localization)** section.

---

### I have only one (main) account added to ASF, can I still issue commands through steam chat?

**Yes**, it's explained in **[commands](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands#notes)** section. You can do so through Steam group chat, although using **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** could be easier for you.

---

### ASF seems to be working, but I'm not receiving any card drops!

Cards farming rate differs from game to game, as you can read in **[performance](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**. It takes a while, usually **several hours per game**, and you shouldn't expect cards to drop in a few minutes since launching a program. If you can see that ASF actively checks cards status, and switches the game after current one is fully farmed, then everything works fine. It's possible that you've enabled an option such as `DismissInventoryNotifications` of `BotBehaviour` which automatically dismisses inventory notifications. Check out **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** for details.

---

### How to completely stop ASF process for my account?

Simply shutdown the ASF process, for example by clicking [X] on Windows. If instead you want to stop a particular bot of your choice but keep other ones running, then take a look at `Enabled` **[bot config property](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#bot-config)**, or `stop` **[command](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**. If you instead want to stop automatic farming process, yet keep ASF running for your account, then that's what `FarmingPausedByDefault` option of `FarmingPreferences` in **[bot config property](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#bot-config)** and `pause` **[command](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** is for.

---

### How many bots can I run with ASF?

ASF as a program doesn't have any hard upper limit of bot instances, so you can run as much as you have memory on your machine, however, you're still being limited by the Steam network and other Steam services. Currently you can run up to 100-200 bots with a single IP and a single ASF instance. It's possible to run more bots with more IPs and more ASF instances, by working around IP limitations. Keep in mind that if you're using that big amount of bots, you should control their number yourself, such as making sure that all of them in fact are logging in and working at the same time. ASF was not tweaked for that huge number of bots, and the general rule applies that **the more bots you have, the more issues you'll encounter**. Also notice that the limit above in general depends on many internal factors, it's approximation rather than a strict limit - you will most likely be able to run more/less bots than specified above.

ASF team suggests **owning** up to **10 Steam accounts in total**, and therefore also running up to **10 bots in total**. Anything above is not supported and done at your own risk, against our suggestion made here. This recommendation is based on internal Valve guidelines, as well as our own suggestions. Whether you're going to comply with this rule or not is your choice, ASF as a tool will not go against your own will, even if it'll result in your Steam accounts being suspended for doing so. Therefore, ASF will display you a warning if you'll go above what we recommend, but still allow you to run anything you want at your own risk and lack of our support.

---

### Can I run more ASF instances then?

You can run as many ASF instances on one machine as you like, assuming every instance has its own directory and its own configs, and account used in one instance is not used in another one. However, ask yourself why you want to do that. ASF is optimized to handle more than a hundred of accounts at the same time, and launching that hundred of bots in their own ASF instances degrades performance, takes more OS resources (such as CPU and memory), and causes a potential synchronization issues between standalone ASF instances, as ASF is forced to share its limiters with other instances.

Therefore, my **strong suggestion** is, always run maximum of one ASF instance per one IP/interface. If you have more IPs/interfaces, by all means you can run more ASF instances, with every instance using its own IP/interface or unique `WebProxy` setting. If you don't, launching more ASF instances is totally pointless, as you won't gain anything from launching more than 1 instance per a single IP/interface. Steam will not magically allow you to run more bots just because you've launched them in another ASF instance, and ASF doesn't limit you to begin with.

Of course, there are still valid use cases for multiple ASF instances on the same network interface, such as hosting ASF service for your friends with each friend having its own unique ASF instance in order to guarantee isolation between bots and even the ASF processes themselves, however, you're not circumventing any Steam limitations this way, that's entirely different purpose.

---

### 키를 등록할때 나오는 상태의 의미가 뭔가요?

상태는 등록 시도의 결과를 알려줍니다. 많은 가능한 상태가 있습니다. 아래는 가장 일반적인 것들입니다.

| 상태                      | 설명                                                                                                                                 |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| NoDetail                | 성공을 나타내는 "OK" 상태입니다. 키가 성공적으로 등록되었습니다.                                                                                             |
| Timeout                 | 스팀 네크워크가 주어진 시간동안 응답을 하지 않았습니다. 키가 등록되었는지 아닌지 알 수 없습니다. 다시 시도하시기 바랍니다.                                                             |
| BadActivationCode       | 제공된 키가 유효하지 않습니다. 스팀 네트워크에서 유효한 키로 인식되지 않습니다.                                                                                      |
| DuplicateActivationCode | 제공된 키가 이미 다른 어떤 계정에 등록되었거나, 개발자/배급자가 회수하였습니다.                                                                                      |
| AlreadyPurchased        | 이 키와 연결된 `packageID`를 이미 계정에 가지고 있습니다. 이 상태는 키가 `DuplicateActivationCode` 인지 아닌지를 알려주는 것은 아님을 유의하십시오. 유효한 키이며, 이번 시도에서 사용되지 않았습니다. |
| RestrictedCountry       | 지역 제한 키이며 계정이 등록가능한 유효한 지역에 해당하지 않습니다.                                                                                             |
| DoesNotOwnRequiredApp   | 다른 앱이 없어서 키를 등록할 수 없습니다. 주로 DLC를 등록하려고 하는데 본 게임이 없는 경우입니다.                                                                         |
| RateLimited             | 너무 많은 등록 시도를 해서 계정이 일시적으로 잠겼습니다. 한시간 뒤에 시도하십시오.                                                                                    |

---

### Are you affiliated with any cards farming/idling service?

**No**. ASF is not affiliated with any service and all such claims are false. Your Steam account is your property and you can use your account in whatever way you wish, but Valve clearly stated in **[official ToS](https://store.steampowered.com/subscriber_agreement)** that:

> You are responsible for the confidentiality of your login and password and for the security of your computer system. Valve is not responsible for the use of your password and Account or for all of the communication and activity on Steam that results from use of your login name and password by you, or by any person to whom you may have intentionally or by negligence disclosed your login and/or password in violation of this confidentiality provision.

ASF is licensed on liberal Apache 2.0 License, which allows other developers to further integrate ASF with their own projects and services legally. However, such third-party projects utilizing ASF are not guaranteed to be secure, reviewed, appropriate or legal according to **[Steam ToS](https://store.steampowered.com/subscriber_agreement)**. If you want to know our opinion, **we strongly encourage you to NOT share ANY of your account details with third-party services**. If such service turns out to be a **typical scam**, you'll be left alone with the problem, most likely without your Steam account and ASF won't take any responsibility for third-party services claiming to be safe and secure, because ASF team did not authorize neither reviewed any of those. In other words, **you're using them at your own risk, against our suggestion made above**.

In addition to that, official **[Steam ToS](https://store.steampowered.com/subscriber_agreement)** clearly states that:

> You may not reveal, share or otherwise allow others to use your password or Account except as otherwise specifically authorized by Valve.

It's your account and your choice. Just don't say that nobody warned you. ASF as a program meets all rules mentioned above, as you're not sharing your account details with anyone, and you're using the program for your own personal use, but any other "cards farming service" does require from you your account credentials, so it also violates the rule above (actually several of them). Like with **[Steam ToS](https://store.steampowered.com/subscriber_agreement)** evaluation, we're not offering any legal advice, and you should decide yourself if you want to use those services, or not - according to us **it directly violates [Steam ToS](https://store.steampowered.com/subscriber_agreement)** and may result in suspension if Valve finds out. Like pointed out above, **we strongly recommend to NOT use any of such services**.

---

## 이슈

---

### One of my games is being farmed for more than 10 hours now, but I still didn't get any cards from it!

The reason for that could be related to known issue of Steam, which happens when you have two licenses for the same game, one of which has card drops limited. This usually happens when you activate game for free during a mass giveaway on Steam, and then activate a key for the same game (but without limitations), e.g. from a paid bundle. If such situation happens, Steam reports on badge page that game still has cards to drop, but no matter how much you play the game - cards will never drop due to free license on your account. Since it's not an ASF issue, but a Steam one, we can't somehow circumvent it on ASF's side, and you need to solve it yourself.

There are two ways to solve the issue. Firstly, you can blacklist this game in ASF, either with `fbadd` **[command](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** or with `Blacklist` **[configuration property](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**. This will prevent ASF from trying to farm cards from this game, but will not solve the underlying issue which prevents you from obtaining card drops from the affected game. Secondly, you can use Steam support self-service tool to remove free license from your account, leaving only full license that includes the card drops. In order to do so, firstly visit your **[licenses and product key activations](https://store.steampowered.com/account/licenses)** page and locate both free and paid license for the affected game. Usually it's fairly easy - both have similar name, but free one has "limited free promotional package" or other "promo" in the license name, plus "complimentary" in "acquisition method" field. Sometimes it might be more tricky, for example if free package was in some bundle and has a different name. If you have found two licenses like that - then it's indeed the issue described here, and you can safely remove free license without losing the game.

In order to remove the free license from your account, visit **[Steam support page](https://help.steampowered.com/wizard/HelpWithGame)** and put the affected game name into the search field, the game should be available in "products" section, click on it. Alternatively, you can just use `https://help.steampowered.com/wizard/HelpWithGame?appid=<appID>` link and replace `<appID>` with appID of the game that causes troubles. Afterwards, click on "I want to permanently remove this game from my account" and then select the faulty free license that you've found above, usually the one with "limited free promotional package" in the name (or similar). After removal of the free license, ASF should be able to drop cards from the affected game without issues, you should restart the farming operation after the removal just to be sure that Steam picks up the right license this time.

---

### ASF doesn't detect game `X` as available for farming, yet I know it includes Steam trading cards!

There are two main reasons here. First and most obvious reason is the fact that you're referring to **Steam store** where given game is announced as card drops enabled game. This is **wrong** assumption, as it simply states that the game **has** card drops included, but not necessarily this function for that game is **enabled** right away. You can read more about this in **[official announcement](https://steamcommunity.com/games/593110/announcements/detail/1954971077935370845)**.

In short, card drops icon in Steam store doesn't mean anything, check your **[badge pages](https://steamcommunity.com/my/badges)** for confirmation whether a game has card drops enabled or not - this is also what ASF is doing. If your game doesn't appear on the list as a game with cards possible to drop, then this game is **not** possible to farm, regardless of reason.

Second issue is less obvious, and it's the situation when you can see that your game indeed is available with card drops on your badge page, yet it's not being farmed by ASF right away. Unless you're hitting some other bug, such as ASF being unable to check badge pages (described below), it's simply a cache effect and on ASF side Steam is still reporting outdated badges page. This issue should solve itself sooner or later, when cache gets invalidated. There is also no way to fix this on our side.

Of course, all of that assumes that you're running ASF with default untouched settings, since you could also add this game to farming blacklist, use selected `FarmingPreferences` such as `FarmPriorityQueueOnly` or `SkipRefundableGames`, and so on.

---

### Why playtime of games farmed through ASF doesn't increase?

It does, but **not in real-time**. Steam records your playtime in fixed intervals and schedules update for it, but you're not guaranteed to have it updated immediately the moment you quit the session, let alone during such. Just because the playtime isn't updated in real-time doesn't mean that it's not recorded, it's usually updated every 30 minutes or so.

---

### What is the difference between a warning and an error in the log?

ASF writes to its log a bunch of information on various logging levels. Our objective is to explain **precisely** what ASF is doing, including what Steam issues it has to deal with, or other problems to overcome. Most of the time not everything is relevant, this is why we have two major levels being used in ASF in terms of problems - a warning level, and error level.

General ASF rule is that warnings are **not** errors, therefore they should **not** be reported. A warning is an indicator to you that something potentially unwanted happen. Whether it was Steam not reacting, API throwing errors or your network connection being down - it's a warning, and it means we expected it to happen, so don't bother ASF development with it. Of course you're free to ask about them or get help by using our support, but you shouldn't assume that those are ASF errors worth reporting (unless we confirm otherwise).

Errors on the other hand indicate a situation that should not happen, therefore they're worth reporting as long as you made sure that it's not you who is causing them. If it's a common situation that we expect to happen, then it'll be converted to a warning instead. Otherwise, it's possibly a bug that should be corrected, not silently ignored, assuming it's not a result of your own technical issue. For example, putting invalid content in `ASF.json` file will throw an error, as ASF won't be able to parse it, but it was you who put it there, so you should not report that error to us (unless you confirmed that ASF is wrong and your structure is in fact absolutely correct).

In one TL;DR sentence - report errors, don't report warnings. You can still ask about warnings and receive help in our support sections.

---

### ASF doesn't start, the program window closes immediately!

In normal conditions, any ASF crash or exit will generate a `log.txt` in the program's directory for you to view, which can be used for finding the cause of that. In addition to that, a few last log files are also archived in `logs` directory, since the main `log.txt` file is overwritten with each ASF run.

However, if even .NET runtime isn't able to boot on your machine, then `log.txt` will not be generated. If that happens to you then you most likely forgot to install .NET prerequisites, as stated in **[setting up](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up#os-specific-setup)** guide. Other common problems include trying to launch wrong ASF variant for your OS, or in other way missing native .NET runtime dependencies. If the console window closes too soon for you to read the message, then open independent console and launch ASF binary from there. For example on Windows, open ASF directory, hold `Shift`, right click inside the folder and choose "*open command window here*" (or *powershell*), then type into the console `.\ArchiSteamFarm.exe` and confirm with enter. This way you'll get precise message why ASF is not starting properly.

If there's no output, and you're on Windows, the usual cause for that is not having all available Windows updates installed - ensure you're using up-to-date OS, as we don't support running ASF on Windows without meeting that condition either way.

---

### ASF is kicking my Steam Client session while I'm playing! / *This account is logged on another PC*

This shows up as a message in Steam overlay that the account is being used somewhere else while you're playing. This issue can have two different reasons.

One reason is caused by broken packages (games) that specifically don't hold a playing lock properly, yet expect that lock to be possesed by the client. An example of such package would be Skyrim SE. Your Steam client launches the game properly, but that game doesn't register itself as being used. Because of that, ASF sees that it's free to resume the process, which it does, and that kicks you out of Steam network, as Steam suddenly detects that the account is being used in another place.

Second reason could come up if you're playing on your PC while ASF is waiting (especially on another machine) and you lose your network connection. In this case, Steam network marks you as offline and releases playing lock (like above), which triggers ASF (e.g. on another machine) into resuming farming. When your PC comes back online, Steam can't acquire playing lock anymore (that is now held by ASF, also similar to above) and shows the same message.

Both causes on the ASF side are actually very hard to workaround, as ASF simply resumes farming once Steam network informs it that account is free to be used again. This is what is happening normally when you close the game, but with broken packages this can happen immediately, even if your game is still running. ASF has no way to know whether you got disconnected, stopped playing a game or that you're still playing a game that doesn't hold playing lock appropriately.

The only proper solution to this problem is manually pausing your bot with `pause` before you start playing, and resuming it with `resume` once you're done. Alternatively you can just ignore the problem and act the same as if you played with offline Steam client.

---

### `Disconnected from Steam!` - I can't establish connection with Steam servers.

ASF can only **try** to establish connection with Steam servers, and it can fail due to many reasons, including lack of internet connection, Steam being down, your firewall blocking connection, third-party tools, incorrectly configured routes or temporary failures. You can enable `Debug` mode to check out more verbose log stating exact failure reasons, although usually it's simply caused by your own actions, such as using "CS:GO MM Server Picker" that blacklists a lot of Steam IPs, making it very hard for you to actually reach Steam network.

ASF will do its best to establish connection, which includes not only asking about updated list of servers but also trying another IP when last one fails, so if it's truly a temporary problem with some specific server or route, ASF will connect sooner or later. However, if you're behind firewall or in some other way unable to reach Steam servers, then obviously you need to fix it yourself, with potential help of `Debug` mode.

It's also possible that your machine is not able to establish connection with Steam servers using default protocol in ASF. You can alter protocols that ASF is permitted to use by modifying `SteamProtocols` global configuration property. For example, if you have problems reaching Steam with `UDP` protocol (e.g. due to firewalls), perhaps you'll have more luck with `TCP` or `WebSocket`.

In a very unlikely situation of having incorrect servers being cached, for example because of moving ASF `config` folder from one machine to another machine located in entirely different country, deleting `ASF.db` in order to refresh Steam servers on the next launch may help. Very often it's not needed and doesn't have to be done, as that list is automatically refreshed on first launch, as well as when the connection is established - we're just mentioning it as a way to purge anything related to list of Steam servers cached by ASF.

---

### `Unable to login to Steam: TryAnotherCM/Invalid`, `ServiceUnavailable/Invalid`

As per above, but this time the server you've connected with is explicitly unavailable. Usually happens during Steam maintenance window, there is nothing you can do about this, ASF will automatically retry with a different server until one happens to accept its request. It should not last longer than an hour maximum.

---

### `Could not get badges information, will try again later!`

Usually it means that you're using Steam parental PIN to access your account, yet you forgot to put it in ASF config. You must put valid PIN in `SteamParentalCode` bot config property, otherwise ASF will not be able to access most of web content, therefore will not be able to work properly. Head over to **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** in order to learn more about `SteamParentalCode`.

Other reasons include temporary Steam problem, network issue or likewise. If issue won't solve itself after several hours and you're sure that you configured ASF appropriately, feel free to let us know about that.

---

### ASF is failing with `Request failed after 5 tries` errors!

Usually it means that you're using Steam parental PIN to access your account, yet you forgot to put it in ASF config. You must put valid PIN in `SteamParentalCode` bot config property, otherwise ASF will not be able to access most of web content, therefore will not be able to work properly. Head over to **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** in order to learn more about `SteamParentalCode`.

If parental PIN is not the reason, then this is a most common error, and you should get used to that, it simply means that ASF sent a request to Steam Network, and didn't get a valid response, 5 times in a row. Usually it means that Steam is either down or is having some difficulties or maintenance - ASF is aware of such issues and you should not worry about them, unless they're happening constantly for longer than several hours, and other users do not have such problems.

How to check if Steam is being down? **[Steam Status](https://steamstat.us)** is an excellent source of checking if Steam **should be** up, if you notice errors, especially related to Community or Web API, then Steam is having difficulties. You may want to leave ASF alone and let it do its job after a short while of downtime, or quit it and wait yourself.

That's however not always the case, as in some situations Steam issues may not be detected by Steam Status, for example such case happened when Valve broke HTTPS support for Steam Community 7th June 2016 - accessing **[SteamCommunity](https://steamcommunity.com)** through HTTPS was throwing an error. Therefore, do not blindly trust Steam Status either, it's best to check yourself if everything works as supposed to.

In addition to that, Steam includes various rate-limiting measures which will temporarily ban your IP if you make excessive number of requests at once. ASF is aware of that and offers you several different limiters in the config, which you should make use of. Default settings were tweaked based on **sane** amount of bots, if you're using so huge amount that even Steam is telling you to go away, then you either tweak them until it no longer tells you to, or you do as you're told. I assume second way is not an option to you, so go read on that topic and pay special attention to `WebLimiterDelay` which is a general limiter that applies to all web requests.

There is no "golden rule" that works for everybody, because blocks are heavily influenced by third-party factors, that's why you have to experiment yourself and find a value that works for you. You can also ignore what I say and use something like `10000` which is guaranteed to work correctly, but then don't complain how your ASF reacts to everything in 10 seconds and how badge parsing takes 5 minutes. In addition to that, it's entirely possible that no limiter will do anything because you have so huge amount of bots that you're hitting **[hard limit](#how-many-bots-can-i-run-with-asf)** that was mentioned above. Yes, it's entirely possible that you'll be able to log in without issues into Steam network (client), but Steam web (website) will refuse to listen to you if you have 100 sessions established at once. ASF requires both Steam network and Steam web to be cooperative, it takes just one down to make you issues you won't recover from.

If nothing helps and you have no clue what is broken, you can always enable `Debug` mode and see yourself in ASF log why exactly requests are failing. 예를 들면 다음과 같습니다:

```text
InternalRequest() HEAD https://steamcommunity.com/my/edit/settings
InternalRequest() Forbidden <- HEAD https://steamcommunity.com/my/edit/settings
```

See that `Forbidden` code? This means that you got temporarily banned for excessive amount of requests, because you didn't tweak `WebLimiterDelay` properly yet (assuming you get the same error code for all other requests as well). There could be other reasons listed there, such as `InternalServerError`, `ServiceUnavailable` and timeouts that indicate Steam maintenance/issues. You can always try to visit the link mentioned by ASF yourself and check if it works - if it doesn't, then you know why ASF can't access that either. If it does, and the same error doesn't go away after a day or two, it may be worth investigating and reporting.

Before doing that you should **make sure that the error is worth reporting in the first place**. If it's mentioned in this FAQ, such as trading-related issue, then that's out. If it's temporary issue that happened once or twice, especially when your network was unstable or Steam was down - that's out. However, if you were able to reproduce your issue several times in a row, across 2 days, restarted ASF as well as your machine in the process and made sure that there is no FAQ entry here to help resolve it, then this may be worth asking about.

---

### ASF seems to freeze and doesn't print anything on the console until I press a key!

You're most likely using Windows and your console has QuickEdit mode enabled. Refer to **[this](https://stackoverflow.com/questions/30418886/how-and-why-does-quickedit-mode-in-command-prompt-freeze-applications)** question on StackOverflow for technical explanation. You should disable QuickEdit mode by right clicking your ASF console window, opening properties, and unchecking appropriate checkbox.

---

### ASF can't accept or send trades!

Obvious thing first - new accounts start as limited. Until you unlock account by loading its wallet or spending $5 in the store, ASF can't accept neither send trades using this account. In this case, ASF will state that inventory seems empty, because every card that is in it is non-tradable.

Next, if you do not use **[ASF 2FA](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication)**, it's possible that ASF in fact accepted/sent trade, but you need to confirm it via your e-mail. Likewise, if you use classic 2FA, you need to confirm the trade via your authenticator. Confirmations are **mandatory** now, so if you don't want to accept them by yourself, consider importing your authenticator into ASF 2FA.

Also notice that you can trade only with your friends, and people with known trade link. If you're trying to initiate *Bot -> Master* trade, such as `loot`, then you need to either have your bot on your friendlist, or your `SteamTradeToken` declared in Bot's config. Make sure that the token is valid - otherwise, you won't be able to send a trade.

Lastly, remember that new devices have 7-days trade lock, so if you've just added your account to ASF, wait at least 7 days - everything should work after that period. That limitation includes **both** accepting **and** sending trades. It does not always trigger, and there are people who can send and accept trades instantly. Majority of the people are affected though, and the lock **will** happen, even if you can send and accept trades through your steam client on the same machine. Just wait patiently, there's nothing you can do to make it faster. Likewise, you may get similar lock for removing/changing various Steam security-related settings, such as 2FA, SteamGuard, password, e-mail and likewise. In general, check if you can send a trade from that account yourself, if yes, very likely it's classic 7-days lock from new device.

And finally, keep in mind that one account can have only 5 pending trades to another one, so ASF will fail to send trades if you have 5 (or more) pending ones from that one bot to accept already. This is rarely a problem, but it's also worth mentioning, especially if you set ASF to auto-send trades, yet you're not using ASF 2FA and forgot to actually confirm them.

If nothing helped, you can always enable `Debug` mode and check yourself why requests are failing. Please note that Steam talks nonsense most of the time, and provided reason may not make any logical sense, or can be even entirely incorrect - if you decide to interpret that reason, make sure you have decent knowledge about Steam and its quirks. It's also quite common to see that issue with no logical reason, and the only suggested solution in this case is to re-add account to ASF (and wait 7 days again). Sometimes this issue also fixes itself *magically*, the same way it breaks. However, usually it's just either 7-days trade lock, temporary steam problem, or both. It's best to give it a few days before manually checking what is wrong, unless you have some urge to debug the real cause (and usually you'll be forced to wait anyway, because error message won't make any sense, neither help you in the slightest).

In any case, ASF can only **try** to send a proper request to Steam in order to accept/send trade. Whether Steam accepts that request, or not, is out of the scope of ASF, and ASF will not magically make it work. There's no bug related to that feature, and there is also nothing to improve, because logic is happening outside of ASF. Therefore, do not ask for fixing stuff that is not broken, and also do not ask why ASF can't accept or send trades - **I don't know, and ASF doesn't know either**. Either deal with it, or fix yourself, if you know better.

---

### Why do I have to put 2FA/SteamGuard code on each login? / *Removed expired login key*

ASF uses login keys (if you kept `UseLoginKeys` enabled) for keeping credentials valid, the same mechanism that Steam uses - 2FA/SteamGuard token is required only once. However, due to Steam network issues and quirks, it's entirely possible that login key is not saved in the network, we've already seen such issues not only with ASF, but with regular steam client as well (a need to input login + password on each run, regardless of "remember me" option).

You could remove `BotName.db` and `BotName.bin` (if available) of affected account and try to link ASF to your account once again, but that likely won't do anything. Some users have reported that **[deauthorizing all devices](https://store.steampowered.com/twofactor/manage)** on Steam side should help, changing password will do the same. However, those are only workarounds that are not even guaranteed to work, the real ASF-based solution is to import your authenticator as **[ASF 2FA](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication)** - this way ASF can generate tokens automatically when they're needed, and you don't have to input them manually. Usually the issue magically solves itself after some time, so you can simply wait for that to happen. Of course you can also ask Valve for solution, because I can't force Steam network to accept our login keys.

As a side note, you can also turn off login keys with `UseLoginKeys` config property set to `false`, but this will not solve the problem, only skip the initial login key failure. ASF is already aware of the issue explained here and will try its best to not use login keys if it can guarantee itself all login credentials, so there is no need to tweak `UseLoginKeys` manually if you can provide all login details together with using ASF 2FA.

---

### I'm getting error: *Unable to login to Steam: `InvalidPassword` or `RateLimitExceeded`*

This error can mean a lot of things, some of them include:

- Invalid Login/Password combination (obviously)
- Expired login key used by ASF for logging in
- Too many failed login attempts in short period of time (anti-bruteforce)
- Too many login attempts in short period of time (rate-limiting)
- Requirement of captcha to log in (very likely to be caused by two reasons above)
- Any other reason Steam Network may have preventing you from logging in

In case of anti-bruteforce and rate-limiting, problem will disappear after some time, so just wait and don't attempt to log in in the meantime. If you hit that issue frequently, perhaps it's wise to increase `LoginLimiterDelay` config property of ASF. Excessive program restarts and other intentional/non-intentional login requests definitely won't help with that issue, so try to avoid it if possible.

In case of expired login key - ASF will remove old one and ask for new one on next login (which will require from you putting 2FA token if your account is 2FA-protected. If your account is using ASF 2FA, token will be generated and used automatically). This can naturally happen over time, but if you get this issue on each login, it's possible that Steam for some reason decided to ignore our login key save requests, as mentioned in the issue **[above](#why-do-i-have-to-put-2fasteamguard-code-on-each-login--removed-expired-login-key)**. You can of course disable `UseLoginKeys` entirely, but that won't solve the issue, only avoid a need of removing expired login keys each time. The real solution, as per the issue above, is to use ASF 2FA.

And lastly, if you used wrong login + password combination, obviously you need to correct this, or disable bot that is attempting to connect using those credentials. ASF can't guess on its own whether `InvalidPassword` means invalid credentials, or any of the reasons listed above, therefore it'll keep trying until it succeeds.

Keep in mind that ASF has its own built-in system to react accordingly to steam quirks, eventually it will connect and resume its job, therefore it's not required to do anything if the issue is temporary. Restarting ASF in order to magically fix problems will only make things worse (as new ASF won't know previous ASF state of not being able to log in, and try to connect instead of waiting), so avoid doing that unless you know what you're doing.

Finally, as with every Steam request - ASF can only **try** to log in, using your provided credentials. Whether that request will succeed or not is out of the scope and logic of ASF - there is no bug, and nothing can be fixed neither improved in this regard.

---

### I can't input login details that ASF is asking for
### `System.InvalidOperationException: Cannot read keys when either application does not have a console or when console input has been redirected`
### `System.IO.IOException: Input/output error`
### `RequestInput() input is invalid!`

If this error happened during ASF input (e.g. you can see `GetUserInput()` in the stacktrace) then it's caused by your environment which prohibits ASF from reading standard input of your console. That can occur due to a lot of reasons, but the most common one is you running ASF in the wrong environment (e.g. in `systemd`, `nohup` or `&` background instead of e.g. `screen` on Linux). If ASF can't access its standard input, then you'll see this error logged and ASF's inability to use your details during runtime.

Normally you should correct the above issue, i.e. allow ASF to access standard input so you can supply the details. However, if you **expect** this to happen, so you **intend** to run ASF in input-less environment, then you should explicitly tell ASF that it's the case, by setting **[`Headless`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#headless)** mode appropriately. This will tell ASF to never ask for user input under any circumstance, allowing you to run ASF in input-less environments safely. You can answer selected input prompts through other means in this mode, e.g. in ASF-ui.

---

### `System.Net.Http.WinHttpException: A security error occurred`

This error happens when ASF can't establish secure connection with given server, almost exclusively because of SSL certificate mistrust.

In almost all cases this error is caused by **wrong date/time on your machine**. Every SSL certificate has issued date and expiry date. If your date is invalid and out of those two bounds then the certificate can't be trusted due to a potential **[MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack)** attack and ASF refuses to make a connection.

Obvious solution is to set the date on your machine appropriately. It's highly recommended to use automatic date synchronization, such as native synchronization available on Windows, or `ntpd` on Linux.

If you made sure that the date on your machine is appropriate and the error doesn't want to go away, SSL certificates that your system trusts could be out-of-date or invalid. In this case you should ensure that your machine can establish secure connections, for example by checking if you can access `https://github.com` with any browser of your choice, or CLI tool such as `curl`. If you confirmed that this works properly, feel free to ask us for support.

---

### `System.Threading.Tasks.TaskCanceledException: A task was canceled`

This warning means that Steam did not answer to ASF request in given time. Usually it's caused by Steam networking hiccups and does not affect ASF in any way. In other cases it's the same as request failing after 5 tries. Reporting this issue makes no sense most of the time, as we can't force Steam to respond to our requests.

---

### `The type initializer for 'System.Security.Cryptography.CngKeyLite' threw an exception`

This problem is almost exclusively caused by disabled/stopped `CNG Key Isolation` Windows service, which provides core cryptography functionality for ASF, without which the program isn't able to run. You can fix this issue by launching `services.msc` and ensuring that `CNG Key Isolation` Windows service doesn't have disabled startup and is currently running.

---

### 내 백신 프로그램이 ASF를 악성프로그램으로 탐지했습니다! 이게 무슨 일인가요?

**Ensure that you downloaded ASF from trusted source**. The only official and trusted source is **[ASF releases](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** page on GitHub (and this is also the source for ASF auto-updates) - **any other source is untrusted by definition and can contain malware added by other people** - you should not trust any other download location, ensure that your ASF always comes from us.

If you confirmed that ASF is downloaded from trusted source, then very likely it's simply a false positive. This **happened in the past**, **is happening right now**, and **will happen in the future**. If you're worried about actual safety when using ASF, then I suggest scanning ASF with many different AVs for actual detection ratio, for example through **[VirusTotal](https://www.virustotal.com)** (or any other web service of your choice like this).

If the AV that you're using falsely detects ASF as a malware, then **it's a good idea to send this file sample back to developers of your AV, so they can analyze it and improve their detection engine**, as clearly it's not working as good as you think it does. There is no issue in ASF code, and there is also nothing to fix for us, since we're not distributing malware in the first place, therefore it doesn't make any sense to report those false-positives to us. We highly recommend to send ASF sample for further analysis like stated above, but if you don't want to bother with it, then you can always add ASF to some kind of AV exceptions, disable your AV or simply use another one. Sadly, we're used to AVs being stupid, as every once in a while some AV detects ASF as a virus, which usually lasts very short and is being patched up quickly by the devs, but like we pointed out above - **it happened**, **happens** and **will happen** all the time. ASF doesn't include any malicious code, you can review ASF code and even compile from source yourself. We're not hackers to obfuscate ASF code in order to hide from AV heuristics and false positives, so do not expect from us to fix what is not broken - there is no "virus" for us to fix.