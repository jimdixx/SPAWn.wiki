# Instalace obecně

* Potřeba Node.js nainstalované
* Vytvořit adresář, do kterého se poté pomocí npm / npx vygenerují základní balíčky reactu
   * npm spravuje všechny balíčky a moduly pro Node.js
   * npx spouští balíčky npm. Příkaz npx může spustit libovolný npm balíček, aniž bychom tento balíček instalovali. npx je užitečný během jednorázového použití balíčku.
* V adresáři pro projekt:
* npx create-react-app@[verze, např. ^5.0.1] <nazev_projektu>
* public obsahuje veřejně přístupné soubory, tnz. .html soubory, obrázky apod.
* src slouží pro programování
* npm start v <nazev_projektu>, projekt poběží typicky na localhost:3000
* npm -i <nazev_komponenty>[@^verze] - to je pro instalaci potřebných balíčků. Stejně jako pip pro python.

# ReactJS knihovna

React je opensource knihovna vyvíjená společností Meta (facebook) a společně s VueJS a Angularem soupeří o srdce frontend vývojářů.

React následje deklarativní paradigma a komponentově orientovaný návrh. Deklarativní paradigma je v podstatě pouze obálka nad imperativně napsaným kódem, programátor volá pouze API Reactu.

Komponenty jsou snadno představitelné jako právě jeden HTML prvek. Komponenty můžeme skládat dohromady a tvořit pomocí nich komplexní stránky. Komponentový návrh umožňuje velice elegantně recyklovat kód a silně podporuje D.R.Y. standard.

Samotný React běží nad Nodejs serverem. Nodejs (TODO link na nodejs ofiko) je interprect javascriptu, který umožňuje interpretovat javascript přímo na počítači. Nativně javascriptu rozumí pouze webový prohlížeč.

React umožňuje použití Typescriptu (typová nadstavba javascriptu), který se následně kompiluje do čistého javascriptu. V projektu SPADe je používán Typescript kvůli robustnější codebase.
Zároveň vyvíjíme komponenty funkcionálně (komponenty definovány jako funkce, ne jako třídy). Tento přístup je v React ekosystému používanější a samotný kód je mnohem přehlednější.
(TODO rychlou typescript wiki napsat - deklarace vlastní typů, atp.)

React si interně vytváří Virtual DOM nad samotným DOMem, se kterým pracuje prohlížeč (respektive js). Tento virtuální DOM umožňuje Reactu jakoukoliv změnu v kódu přímo promítnout bez nutnosti restartovat Node server. Tohoto efektivního překreslení pouze nutných částí aplikace dosahuje pomocí diferencovacího algoritmu (porovnání virtualního domu starého s novým) (TODO viz -> odkaz někam do webu).

## Komponenta

Jak již bylo řečeno, komponenty jsou základní stavební kámen React aplikací. Komponenty by měly dodržovat single responsibility principle - pokud je komponenta moc složitá a dělá moc věcí, je k zamyšlení, zda se nedá rozlámat do více nezávislých komponent. Definitivně je nutné se vyvarovat návrhu "božských komponent", které dělají všechno.

Každá komponenta má svůj lifecycle. Je to podobné jako aktivitě v nativních android/ios aplikacích. Popis zde je pouze výtažek z oficiální dokumentace, pro více detailu ofiko dokumentace: (TODO viz -> reactjs).
Existují tři hlavní fáze:

* Mounting

> Množina metod, která se volá, když je komponenta "mountována", tedy její obsah je vepsán do DOMu. Od Reactu 16+ a nástupu funkcionálního paradigmatu jsou tyto funkce de facto nahrazeny hooky (useEffect), který je volán ve stejných momentech jako původní metody nad objekty. S vyjímkou metody render(), kterou musí každá komponenta obsahovat a vrací samotný JSX kód.

* Updating

> Stav, kdy je komponenta aktualizována (překreslena). Komponenta je aktualizována, pokud dojde ke změně v jejím state (stavu) nebo v jejích props (vlastnotech).

* Unmouting

> Stav, kdy je komponenta odebrána z DOMu. Obsahuje pouze jednu metodu, ta se zavolá před samotným odebráním. Ve funkcionálním paradigmatu se opět zavolá useEffect hook.

Následující code snippet reprezentuje triviální komponentu - HTML tlačítko.

```
//samotny import knihovny
import React from "react";
//Komponenta reprezentujici tlacitko v HTML
const Button = (props:{ className:string, text:string, id:string})=>{

    //trida, kterou tlacitko dostane - pro chyceni CSS pravidel
    const className = props.className;
    //text, ktery v sobe tlacitko bude mit
    const text = props.text;
    // identifikator elementu
    const id = props.id;
    //samotne vraceni tlacitka v JSX syntaxi (babel provadi preklad)
    return (
    <button type={"submit"} className={className} id={id}>{text}</button>
    )
}

//Modulove orientovane - vyexportujeme celou funkci, aby komponentu bylo mozne pouzit
export default Button;
```

## Formulář

Formuláře v HTML implikují úmysl odeslání dat někam dále (typicky na nějaký server). K samotnému odeslání nejsou nutně vyžadovány, ale je to good practice.
Následující code snippet obsahuje trochu složitější konstrukci - samostatné stránky, která poskytuje textový input a tlačítko, které odešle obsah inputu na server.

```
//import reactu
import React from "react";
//import hooku z knihovny
import {useState, useEffect} from "react";
//nacteni funkce ze service, ktera vola endpoint serveru
//samotny fetch na server a komponenta oddelena - dobra konvence
import requestDocuments from "../../api/SearchAPI";
//import samotnych komponent
import SearchBar from "../../components/SearchBar";
import Button from "../../components/Button";
import List from "../../components/List";
//import vlastniho datoveho typu (rozhrani)
import {ArticleListItems} from "../../lib/global/datatypes";

const Search = () => {
    //vlastni funkce, ktera se zavola pri odeslani formulare
    //event.preventDefault() je dulezity, jinak dojde k redirectu tam, kam formular ukazuje
    //v tomto pripade neukazuje "nikam" - provede se refresh stranky, to urcite neni chtene chovani
    const fetchSearchResults = async (event:React.FormEvent) =>{
        event.preventDefault();
        const res = await requestDocuments(searchQuery);
        setDocuments(res);
        setLoaded(true);
    }
    //react hook
    useEffect(()=>{
        //V tomto pripade neni nutne tento hook pouzit, protoze odesilany formular vyvolava fetch na server
        //ale je zde mozne napsat nejakou logiku - napriklad vykreslit progress bar
        //mirne snizime vykon aplikace, ale radikalne zvysime UX
        console.log(retrievedDocuments);
    });
    //samotny stav komponent - perzistentni uloziste v ramci zivotniho cyklu komponenty
    //co tato syntaxe semanticky rika - vytvor promennou searchQuery a funkce setSearchQuery, ktera nastavi hodnotu teto
    //promenne
    // useState("") - defaultni hodnota promenne searchQuery je nic (undefined)
    //tato syntaxe neni typescriptova - je mozne ji pouzit, ale vhodnejsi je konstrukce nize
    const [searchQuery, setSearchQuery] = useState("");
    //Ekvivalent konstrukce vyse, pouze je zde zanesen vlastni datovy typ ArticleListItems
    //tim tedy deklarujeme, ze promenna retrievedDocuments je typu ArticleListItems
    const [retrievedDocuments, setDocuments] = useState<ArticleListItems|undefined>();
    const [loaded,setLoaded] = useState(false);

    //id inputu
    const containerId: string = "search-bar-form";
    //vykresli celou stranku tvorenou komponentami
        return(
        <div className={"container"}>
            <div id={"search-bar-container"}>
                <h1 className={"subtitle"}>Vyhledejte informaci</h1>
                //kdyz je odeslan formular, tak zavolam vlastni funkci - fetchSearchResults
                <form onSubmit={fetchSearchResults}>
                    //pouziti komponent pro vytvoreni obsahuje stranky
                    // a predavani vlastnosti komponenty (containerId, query, setQuery)
                    //dobre pravidlo v reactu - callbacky predavame shora dolu (tedy od rodice detem)
                    // a eventy bublaji zdola nahoru (tedy v potomky nastane udalost a potomek zavola predany callback)
                    <SearchBar containerId={containerId} query={searchQuery} setQuery={setSearchQuery}/>
                    <Button className={"button button-submit"} id={"submit_button"} text={"Vyhledat dokumenty"}/>
                </form>
                //podminene vykresleni komponenty - pokud mam nactena data, tak vykresli komponentu List
                //jinak ne
                {loaded && <List articles={retrievedDocuments?.articles}/>}
            </div>
        </div>
    )
}
export default Search;
```

## Komunikace se serverem

React reprezentuje pouze View celé aplikace. Je tedy nutné pomocí něj komunikovat se serverem a získavat data, která má vlastně zobrazovat. 

Následující code snippet reprezentuje triviální service, která volá endpoint serveru. Oddělení komponenty od samotného volání endpointu je dobrá konvence a kód je z mého osobního hlediska více čitelný a lépe rozdělený.

```
//importujeme konfigurace serveru - kde na co posloucha
import apis from "../lib/global/apis";
//samotna funkce, kterou tato service vystrkuje ven - provolani endpointu, ktery vrati vsechny dokumenty obsahujici
//dotaz v promenne @param searchQuery
//funkce je asynchronni - neblokujici vykonavani kodu mezi jednotlivymi funkcemi
//asynchronni kod zajistuje vykonani jednoho bloku kodu a nasledne preda rizeni dal
//asynchronni funkce neni to stejne jako funkce spustena na novem vlakne
const requestDocuments = async (searchQuery:string) =>{
    //fetch na endpoint serveru, v hlavicce deklarujeme, ze posilame text a metodu (v tomto priade je to GET)
    //fetch take bezi asynchronne, nasladne navrati response serveru v json formatu
    //je nutne na tomto miste take reagovat na HTTP kod odpovedi - pokud dostaneme chybu, je vhodne na to reagovat
    return fetch(`${apis.searchAPI.url}?query=${searchQuery}`, {
        headers: {
            'Content-Type': 'text/html'
        },
        method: apis.searchAPI.method
    }).then(data => data.json())
}
//funkci vystrcime ven
export default requestDocuments;
``` 

## React Router

React router funguje obdobně jako jakýkoliv jiný router (softwarový, abstraktně i ten hardwarový) - pro konkrétní url přesměrovává requesty konkrétním komponentám.
Následující code snippet definuje jednoduchý router pro 3 koncové body Reactí aplikace a příslušné komponenty, které jsou mountovány při requestu na tento endpoint.

```
import React from "react" 
//naimportime samotny router - je nutne jej nainstalovat
import {BrowserRouter, Routes, Route} from "react-router-dom";
//naimpotime konfiguraci stranek, ktere mame vytvorene
import {pages} from "./pagesData";
//vlastni datovy typ pro itemy, kterym router rozumi
import {RouterType} from "../lib/global/datatypes";

const Router = () =>{
    //vytvorime jednotlive routes
    //title je nadpis, ktery bude element mit, napriklad "Nahrat soubor" 
    //path je samotne URL, ktere bude poslouchano a smerovana na konkretni element
    //element je samotna komponenta, ktera bude zavolana pri samotnem requestu
    const routes = pages.map(({ path, title, element }: RouterType) =>{
        return <Route key={title} path= {path} element={element}/>
    });
    return(
        //obalime jednotlive routes samotnym routerem
        <BrowserRouter>
            <Routes>
                {routes}
            </Routes>
        </BrowserRouter>
    )
}
export default Router;
```

Tento router sice zafunguje, pokud bude naimportován, ale neumožňuje uživateli navigaci konvenčním způsobem - tedy klikáním do nějakého menu. Je nutné tedy router ještě obalit nějakým vhodným HTML elementem, například unordered listem.
Následující code snippet vytváří menu pro uživatele.

```
import React from "react" 
import {pagesRefs} from "../pages/pagesData" 
import {RouterRefs} from "../lib/global/datatypes" 
import "../assets/MenuNavbar.css" 

//wrapper pro klienta, aby mohl routovat bez primeho psani do url
//navbar zabali router
const MenuNavbar = () => {
    let key: number = 0;
    const items = pagesRefs.map(({path,name}: RouterRefs)=>{
    return <li key={key++}><a href={path}> {name}</a> </li>
            });

    return(
        <div className={"navigation-menu"}>
            <ul id={"nav-menu"}>
                {items}
            </ul>
        </div>
    )
};

export default MenuNavbar;
```

