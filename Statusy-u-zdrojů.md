Diagram možných stavů u zdrojů

![](https://user-images.githubusercontent.com/10117117/51543784-a8d80800-1e5e-11e9-96a7-ab34791a26d9.png)

Ekvivalent českých stavů v databázi

* Bez smlouvy - `expired`	
* Technická kontrola - `technical`	
* Vypovězená smlouva - `terminated`	
* Přijato Webarchivem - `vote_accepted`	
* V jednání - `communication`	
* Odmítnuto Webarchivem - `vote_declined	`
* Hodnocení - `voting`	 
* Archivován - `success`	
* Archivováno bez smlouvy - `forced`	
* Bez odezvy - `ignored`	
* Odmítnuto vydavatelem - `declined`	
* Čeká na přehodnocení - `reevaluation`	

Zdroje, které se sklízí:
- Archivován, Archivován bez smlouvy

Zdroje, které jsou veřejně přístupné:
- Archivován

Zdroje, které se katalogizují:
- Archivován

Pokud jsou zdroje označení jako mrtvé, pak jsou vyřazeny ze sklizní, ale status jim zůstává (např. mrtvé zdroje se statusem Archivován jsou nadále veřejně přístupné, ale již nejsou zahrnovány ke sklizním).
