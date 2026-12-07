Under [[_ ISI - Inteligentné systémy v informatike]]

---

- hladame len cielovy stav, cesta k nemu nas nezaujima

## Graf ohraniceni
- constraint graph
- vrcholy su premenne
- hrany spajaju dvojice ktore spaja spolocne ohranicenie
- spravna definicia ohraniceni moze dramaticky znizit stavovy priestor

## Domeny
- diskretne konecne
	- to budeme my riesit
	- konecna mnozina konkretnych hodnot
- diskretne nekonecne
	- nekonecna mnozina konkretnych hodnot
- spojite domeny
	- obor hodnot su realne cisla
	- continuous hodnoty

## Pojmy
- priradenie - 
- konzistentnost - hrana X -> Y je konzistentna ak pre kazdu hodnotu X z domeny existuje aspon 1 hodnota Y taka ze (X, Y) vyhovuje ohraniceniu 
- uplne - kazda premenna ma priradenu hodnotu
- riesenie - 

## Backtracking
 - DFS + 2 vylepsenia
 - v kazdej hlbke pracujeme len s 1 premennou
 - na kazdej hlbke testujeme ci bolo porusene ohranicenie, vyberieme len tie premenne ktore ho neporusili

#### Vylepsenia
- snaha zistit ze vetva nemoze viest k rieseniu skor ako ju zacnem prechadzat
- filtracia - hodnoty ktore nikam nevedu odstranit hned ako sa to da (pozeranie dopredu)
- poradie - ktoru premennu zobrat ako dalsiu a v akom poradi skusat jej hodnoty
- strutura - vyuzitie tvaru grafu ohraniceni

## AC-3 algoritmus
- kontroluje konzistenciu hran