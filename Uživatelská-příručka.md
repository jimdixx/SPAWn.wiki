_Aktuální k 22.5.2023_

* Po spuštění aplikace se otevře domovská stránka obsahující základní informace o projektu Software Process Anti-pattern Detector (SPADe).
* V horní části se pak nachází navigační lišta.
   * V levé části se nachází prokliky na ostatní části aplikace
   * v pravé části se pak nachází tlačítko pro přihlášení

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/home.png|alt=home]]

* Ostatní části aplikace jsou v tuto chvíli zpřístupněny pouze přihlášeným uživatelům (viz [Přihlášení](#Přihlášení))

# Přihlášení

* Pro přihlášení je nutné kliknout na tlačítko **Sign In** v pravé části navigační lišty
* Poté dojde k přesměrování na přihlašovací formulář vyžadující přihlašovací jméno a heslo
* V případě, že uživatel nemá vytvořený uživatelský účet, je nutné ho založit kliknutím na **Sign up** pod formulářem (viz [Registrace](#Registrace))

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/sign-in.png|alt=signin]]

* Pokud se přihlášení nepovedlo, například z důvodu neplatného uživatelského jména a hesla, je uživatel upozorněn a může přihlášení provést znovu

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/sign-in-failed.png|alt=signin-failed]]

* V případě úspěšného přihlášení je uživatel přesměrován na stránku potvrzující tuto skutečnost (bude v budoucnu odstraněna)
* V tuto chvíli jsou uživateli zpřístupněny ostatní části aplikace
* Zároveň došlo ke změně pravé části navigační lišty, která nyní obsahuje tlačítko pro odhlášení, jméno přihlášeného uživatele a rozevírací seznam dostupných konfigurací (viz [Konfigurace](#Konfigurace))

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/logged-in.png|alt=logged-in]]


# Registrace

* Pro registraci je nutné vyplnit standardní formulář vyžadující uživatelské jméno, email, heslo a znovu heslo pro potvrzení.

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/sign-up.png|alt=signup]]

# Detekce

* Na stánku pro spuštění detekce je možné se dostat stiskem **"Detect"** v navigační liště.
* Po výběru [konfigurace](#Výběr-konfigurace), [projektů a anti-vzorů](#Výběr-projektů-a-anti-vzorů) je možné detekci zahájit stisknutím tlačítka **"Detect"** v dolní části
* Následně dojde k přesměrování na stránku s výsledky detekce (viz [Zobrazení výsledků detekce](#Zobrazení-výsledků-detekce))

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/detect-button-detail.png|alt=detect-button-detail]]

## Výběr konfigurace

* Každá detekce je spuštěná s aktuálně vybranou konfigurací v pravé části navigační lišty. Tuto konfiguraci je možné měnit jednoduchým rozkliknutím seznamu a vybráním požadované konfigurace
* Je také možné vytvářet či upravovat dostupné konfigurace (viz [Zobrazení výsledků detekce](#Zobrazení-výsledků-detekce))

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/nav-right-detail.png|alt=nav-right-detail]]

## Výběr projektů a anti-vzorů

* Na stránce se nachází dva seznamy, jeden s dostupnými projekty a druhý s dostupnými anti-vzory
* Na této stránce je možné vybrat množinu projektů a anti-vzorů, které se budou detekce účastnit
   * K tomu je možné využít zaklikávacích polí u jednotlivých projektů a anti-vzorů
   * Další možností je využití pole **"Quick Select"** umožňující rychlý výběr všech dostupných položek

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/detect.png|alt=detect]]

## Zobrazení výsledků detekce

* Výsledky detekce jsou zobrazené v tabulce
* Pokud byl daný anti-vzor v daném projektu detekován, je na příslušném místě v tabulce zobrazeno červené kolečko s fajfkou
* V opačném případě je na příslušném místě v tabulce zobrazeno zelené kolečko s křížkem

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/results.png|alt=tesults]]

# Konfigurace

* Na stánku nastavení a vytváření konfigurací je možné se dostat stiskem **"Configuration"** v navigační liště.
> V současné verzi aplikace není stránka pro nastavení a vytváření konfigurací dostupná

# About

* Na stánku nastavení konfigurací je možné se dostat stiskem **"About"** v navigační liště.
* Tato stránka obsahuje metadata o aplikace, tedy její jednotlivé verze a autory těchto verzí

[[https://github.com/jimdixx/SPAWn/blob/master/wiki_img/about.png|alt=about]]