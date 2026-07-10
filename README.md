# 🚂 Gyulai Kisvonat

Snake-stílusú böngészős webjáték mobilra optimalizálva: a kígyó helyett a **gyulai kisvonat** kanyarog a pályán, a kaja helyett pedig **utasokat** kell felvenni. Minden felvett utassal egy vagonnal hosszabb lesz a vonat – és az utas be is ül a vagon ablakába!

## Játék

Nyisd meg az `index.html` fájlt bármely böngészőben – nincs szükség telepítésre vagy buildre.

## Irányítás

- 📱 **Mobilon:** húzd az ujjad a képernyőn (swipe) a kívánt irányba, vagy használd a képernyő alján lévő nyílgombokat
- ⌨️ **Gépen:** nyílbillentyűk vagy WASD

## Szabályok

- Vedd fel a pályán integető utasokat – minden utas +1 pont és +1 vagon
- Minél több az utas, annál gyorsabb a vonat
- Ha falnak vagy a saját vagonjaidnak ütközöl, kisiklik a vonat 💥
- A rekordod a böngésző elmenti (localStorage)

## Technika

Egyetlen önálló HTML-fájl: vanilla JavaScript + Canvas, külső függőségek nélkül. Reszponzív pályaméret, érintés- és billentyűvezérlés, WebAudio hangeffektek, rezgés-visszajelzés mobilon.
