# 🇷🇴 Primii pași cu CAB AI

[Configurarea din Vanilla JS fără cheie API](Vanilla-RO)

Imaginează-ți două întrebări pe care le primește afacerea ta în fiecare zi. „Ce căști aveți sub 100 de lei?” și „Pot muta programarea la 11:30?”. În demonstrație poți urmări răspunsul până la produsul adăugat în coș sau ora schimbată în calendar.

![Magazin și programări în CAB AI](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/tour.gif)

## 1. Pornește exemplele pe calculator

1. Descarcă [arhiva SDK](https://github.com/CAB-IT-EXPERT/cabai-js/archive/refs/heads/main.zip) și extrage fișierele.
2. Instalează Node.js 24. Deschide terminalul în folderul în care vezi `package.json`. Nu este necesar să instalezi alte pachete.
3. Rulează comenzile pe rând. Prima verifică integritatea fișierelor, a doua testează exemplele, iar ultima deschide un server pe calculatorul tău.

~~~sh
node verify.cjs
npm test
npm start
~~~

Deschide în browser adresa afișată în terminal și lasă terminalul deschis. Poți reveni oricând la situația inițială cu **Reset**. Datele sunt fictive, iar întrebările sunt pregătite dinainte. Nu ai nevoie de cont, chei sau credit pentru aceste două demonstrații.

## 2. Pune un produs în coș

În **Shop**, apasă pe întrebarea despre căști. Dintre cele trei produse, unul depășește bugetul și altul lipsește din stoc. Alege **Add to cart**. În coș apare perechea albastră la 89,90 RON.

![Coșul după confirmare](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/cart.png)

Pe site-ul tău poți începe doar cu afișarea produselor. Când vrei să apară și opțiunea de cumpărare, conectează separat coșul magazinului și verifică dacă vizitatorul vede aceeași variantă, cantitate și sumă în magazin.

## 3. Mută o programare

În **Appointments**, verifică orele libere de marți. Selectează 10:00, apoi **Change time** și 11:30. Deschide din nou lista. Ora 10:00 se eliberează, iar 11:30 este rezervată. Exemplul arată cum se păstrează aceeași programare la schimbarea orei.

![Programarea mutată](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/moved.png)

## 4. Alege cum instalezi

| Unde lucrezi | De unde începi |
| --- | --- |
| Site cu HTML și JavaScript | În Studio, deschide **Instalare și cod**, copiază tot fragmentul și pune-l o singură dată în pagina comună. [Exemplu](https://github.com/CAB-IT-EXPERT/cabai-js/tree/main/examples/vanilla) |
| WordPress | Folosește un singur loc pentru instalare. Ai la dispoziție [pluginul simplu](https://github.com/CAB-IT-EXPERT/cabai-js/tree/main/examples/wordpress) sau fragmentul complet din Studio. |
| Shopify Beta | Testează [fragmentul Liquid](https://github.com/CAB-IT-EXPERT/cabai-js/tree/main/examples/shopify) pe o copie a temei. Verifică identificatorul pe două produse. |
| Server Node.js | Păstrează fișierul `cab-ai-client.cjs` pe server și configurează permisiuni minime. [Prima verificare](https://github.com/CAB-IT-EXPERT/cabai-js/tree/main/examples/node) |

## 5. Verifică accesul

Publică asistentul și autorizează domeniul site-ului. Verifică prin `window.CABAI.getPermissions()` ce funcții sunt disponibile. Drepturile actuale se aplică automat și paginilor deschise. Pentru publicare automată, pune blocul cabai-setup cu publish: true în head pe pagina principală HTTPS. Vezi [exemplul complet](Vanilla-RO).

Pentru starea unei comenzi, activează skill-ul din **Support**. Integrarea are nevoie de sesiune semnată și de verificarea clientului pe serverul magazinului. Încearcă mai întâi cu două conturi fictive. Fiecare trebuie să își poată vedea doar comenzile proprii.

[🗺️ Harta completă în română](https://github.com/CAB-IT-EXPERT/cabai-js/blob/main/README.ro.md#sdk-map) · [📖 Documentație](https://ai.cab-it.ro/ro/documentatie) · [🧩 Integrări](https://ai.cab-it.ro/ro/integrari) · [💬 Contact](https://ai.cab-it.ro/ro/contact)
