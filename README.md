# Libot.info – HUB

Hlavní rozcestník sady samostatných online nástrojů.

## Repozitář
- GitHub: https://github.com/Libot-utility/LiBot-Utility
- Produkční doména: https://libot.info
- Hlavní větev: main
- Nasazení: GitHub Pages (konfiguraci Pages a HTTPS je nutné po prvním commitu ověřit v nastavení repozitáře).

## Struktura
- `index.html` – veřejný rozcestník
- `tools.manifest.json` – strojově čitelný seznam deseti nástrojů\n- `tools/` – samostatné stránky nástrojů 01–10 (stav a omezení viz manifest)
- `CNAME` – vlastní doména pro GitHub Pages
- `privacy.html`, `terms.html` – právní dokumenty; před publikací doplnit skutečné údaje provozovatele a ověřit zpracování dat/cookies

## Zásady projektu
1. Každý nástroj bude samostatný repozitář a samostatná aplikace.
2. Každý výpočet musí mít zdokumentovanou metodiku a automatické testy.
3. Neuvádět neověřené výsledky, kurzy, daňové parametry ani úspory.
4. Citlivé vstupy (např. hesla a lokální PDF) se nesmějí bez výslovného důvodu odesílat na server.
5. AdSense a analytiku zapnout až po kontrole souhlasu s cookies, zásad ochrany soukromí a skutečného obsahu.

## Stav
HUB – základní první verze. Nasazení a HTTPS nejsou potvrzeny, dokud neproběhne kontrola GitHub Pages a domény.
