# Pluginuri

ASF include suport pentru plugin-uri personalizate care pot fi încărcate în timpul rulării. Plugin-urile vă permit să personalizați comportamentul ASF, de exemplu prin adăugarea de comenzi personalizate, logică de tranzacționare personalizată sau integrare completă cu servicii terțe și API-uri.

Această pagină descrie plugin-urile ASF din perspectiva utilizatorilor - explicații, utilizare și similare. Dacă doriţi să vizualizaţi perspectiva dezvoltatorului, mutaţi **[aici](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development)**.

---

## Utilizare

ASF încarcă plugin-urile din directorul `plugin-uri` aflat în dosarul tău ASF. Este o practică recomandată (care devine obligatorie cu actualizări automate ale plugin-ului) pentru a menține un director dedicat pentru fiecare plugin pe care doriți să îl folosiți, care poate fi bazat pe numele său, cum ar fi `MyPlugin`. Acest lucru va duce la structura finală a arborelui de `plugins/MyPlugin`. În cele din urmă, toate fișierele binare ale plugin-ului ar trebui puse în interiorul acelui dosar dedicat, iar ASF va descoperi în mod corespunzător și va utiliza plugin-ul după repornire.

De obicei, dezvoltatorii de plugin-uri își vor publica plugin-urile sub forma unui fișier `zip` cu binare în interior, ceea ce înseamnă că ar trebui să dezarhivați fișierul zip în propriul subdirector dedicat în directorul `plugin-uri`.

Dacă plugin-ul a fost încărcat cu succes, îi veți vedea numele și versiunea în jurnalul dvs. Ar trebui să consultați dezvoltatorii de plugin-uri în caz de întrebări, probleme sau utilizare legate de plugin-urile pe care ați decis să le folosiți.

Poți găsi câteva plugin-uri recomandate în secțiunea **[terț](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Third-party#asf-plugins)**.

**Vă rugăm să reţineţi că plugin-urile ASF ar putea fi malițioase**. Ar trebui să vă asigurați întotdeauna că utilizați plugin-uri făcute de dezvoltatori de care puteți avea încredere, chiar și cele din secțiunea terță de mai sus. Dezvoltatorii ASF nu mai pot garanta beneficiile ASF obișnuite (cum ar fi lipsa de programe malware sau lipsa de VAC) dacă decideți să utilizați orice plugin-uri personalizate. Trebuie să înțelegeți că plugin-urile au control deplin asupra procesului ASF odată încărcat, Din cauza faptului că de asemenea nu putem sprijini configurările care folosesc plugin-uri personalizate, deoarece nu mai rulați codul ASF vanilie.

---

## Compatibilitate

În funcție de complexitatea plugin-ului, domeniul de aplicare și mulți alți factori, este complet posibil să ceară de la tine să folosești varianta **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up#generic-setup)** ASF, În locul recomandării de obicei **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up#os-specific-setup)**. Acest lucru se datorează faptului că varianta specifică OS-ului vine doar cu funcționalitatea de bază necesară pentru ASF în sine, iar plugin-ul dumneavoastră poate avea nevoie de părți care nu se încadrează în sfera principală ASF, fiind incompatibile cu construcțiile specifice OS.

În general, atunci când utilizezi plugin-uri terțe, recomandăm utilizarea variantei generice ASF pentru compatibilitate maximă. Cu toate acestea, nu toate plugin-urile pot necesita acest lucru - vă rugăm să consultaţi informaţiile plugin-ului dumneavoastră pentru a afla dacă trebuie să utilizaţi sau nu varianta generică ASF.