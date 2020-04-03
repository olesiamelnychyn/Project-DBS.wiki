# Opis projektu 
 
Tato aplikácia podporuje prácu reštauračnej siete. Sieť sa skladá z rôznych pobočiek, ktoré sú rozmiestnene po celej USA. Aplikácia je zameraná na uľahčenie manažmentu celej siete, ako aj zefektívnenie jej spolupráci. Hlavnou funkciou je sprístupnenie k údajom databáze a pre lepšiu prácu je poskytnutý GUI.  

Zo štruktúry siete sme sa rozhodli o vytvorení týchto entít:  
* Restaurant: je to jedna z pobočiek 
* Employee: zamestnanec reštaurácie, on môže byt zamestnaný iba v jednej z pobočiek 
* Meal: je to klasické jedlo, ktoré ponúkame v našich reštauráciách. V rôznych reštauráciách môžu byt ponúkane rôzne jedlo. 
* Check: tato entita predstavuje zhrnutie objednávok podľa každého jedla za jeden deň v jednej reštaurácie (napríklad koľko bolo objednávok šalátu “Caesar” 23.04.2019 v reštaurácie 1). Je to nazvane Check, lebo SQL nepovoľuje využívať “order” ako meno tabuľky. 
* Produkt: z toho pozostávajú jedla (napríklad: mlieko, vajce atď.). 
* Supplier: je to náš partner, ktorý dodáva produkty do našich reštaurácie. Rôzne dodávateľa poskytujú rôzne jedlo. 
* Reservation: je to rezervácia, ktorá ma dopredu určené menu a skupinu ľudí, ktoré na nej pracujú. Tak isto ma aj dátum a čas. 

S týchto entít a ich súvislosti nasledujú aj scenáre(budú implementovane v uvedenom poradí): 
- Sprava zamestnancov 
- Sprava produktov 
- Sprava jedla 
- Sprava rezervácii 
- Sprava pobočiek sieti 

Súborom na spustenie aplikácií je GUI.py. 