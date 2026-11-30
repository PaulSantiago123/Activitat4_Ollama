# Exercici 3: la temperatura depèn de la tasca

**Objectiu:** comprovar que no hi ha una temperatura «millor»: una tasca de precisió i una de creativitat necessiten valors diferents. També veureu que una temperatura baixa fa el model més consistent, però no el fa encertar més: si no sap fer una tasca, s'equivoca igualment.

**Predicció (abans de començar):** amb quina temperatura creieu que el model encertarà més una multiplicació? I amb quina proposarà noms més variats?

**La vostra predicció:**

**Script:** aquest exercici no necessita cap paràmetre nou: feu servir `lab.py` tal com el teniu.

1. Deseu els dos prompts en variables de PowerShell. El prompt A mesura la precisió (la resposta correcta és 337491) i el B, la creativitat:

   ```powershell
   $promptA = "Quant fa 487 × 693? Respon només amb el número."
   $promptB = "Dona'm 5 noms originals per a una cafeteria d'informàtics. Respon només amb els noms."
   ```

2. Executeu cada prompt **3 vegades** amb temperatura 0 i **3 vegades** amb temperatura 1.5, i completeu la taula:

   ```powershell
   python lab.py $promptA --vegades 3 --temperature 0
   python lab.py $promptA --vegades 3 --temperature 1.5
   python lab.py $promptB --vegades 3 --temperature 0
   python lab.py $promptB --vegades 3 --temperature 1.5
   ```

| Prompt | Temperatura 0 | Temperatura 1.5 |
| :- | :- | :- |
| A: 487 × 693 (quantes vegades ha encertat?) | 0 | 0 |
| B: noms de cafeteria (hi ha varietat? són repetits?) | No hi ha varietat; són gairebé idèntics. Repeteix els mateixos noms i en el mateix ordre a les 3 execucions (Byte Brew, Pixel & Pour, Algoritme Café, Code & Coffee i Binary Bean). | Hi ha més varietat, però es repeteixen alguns noms. Manté noms comuns com Binary Bean o Código Café, però introdueix opcions noves en cada execució (Stack Overflow Coffee, Codex Brew, Kernel Grind). |

## Preguntes

1. Amb quina temperatura funciona millor cada tasca? Per què?

   **Resposta:** Una temperatura 0 funciona millor en tasques que tenen una única resposta objectiva o definitiva, com ara càlculs matemàtics, extraccions de dades o preguntes factuals, perquè el model tria sempre els més probables i evita inventar variacions. En canvi, una temperatura alta (com 1,5) va molt millor per fer una pluja d'idees o tasques creatives, ja que introdueix aleatorietat i permet que el model explori paraules i combinacions menys habituals en lloc de repetir sempre les mateixes opcions.

2. Quina temperatura triaríeu per a un assistent de codi? I per un generador de noms de projectes o de startups tecnològiques?

   **Resposta:**

      - **Assistent de codi:** Triaria una temperatura baixa, entre 0 i 0,2. El codi requereix precisió, lògica estricta i resultats fiables; una temperatura alta faria que el model s'inventés funcions o cometés errors de sintaxi.

     - **Generador de noms de projectes o startups:** Triaria una temperatura alta, entre 0,9 i 1,2. En aquest cas es busca originalitat, varietat i associacions creatives de paraules, on no hi ha una única resposta correcta.

per a un generador d'idees per a un eslògan?
  
   3. Amb temperatura 0, el model ha donat sempre la mateixa resposta al prompt A? Era correcta? Que una resposta sigui consistent vol dir que sigui correcta? Com resoldríeu aquest problema en una aplicació real?

   **Resposta:** No, a la primera execució va respondre 337851, i les dues seguents 337,931. A més, cap de les tres eren correctes, ja que la resposta és 337.491. Això vol dir que la consistència no equival que sigui correcta, ja que si continuament calcula incorrectament, sovint repetirá el mateix error. Per solucionar, es pot demanarli pas a pas del problema abans de la resposta.
   



