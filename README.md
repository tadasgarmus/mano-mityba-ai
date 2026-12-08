# Mano Mityba AI

Nemokama, lietuviška PWA mitybos dienoraščiui, dviem atskiriems profiliams, savaitės valgiaraščiui ir pirkinių sąrašui. Programėlė nenaudoja paskyrų, serverio ar mokamų API; duomenys lieka naršyklėje.

## Paleidimas

- Paprastam naudojimui atverk `index.html` naršyklėje. Dienoraštis, profiliai, valgiaraštis, pirkinių sąrašas ir kainų įvedimas veikia lokaliai.
- PWA diegimui ir patikimam darbui neprisijungus patalpink projekto failus į HTTPS svetainę (pavyzdžiui, GitHub Pages). Naršyklėje pasirink „Įdiegti programėlę“ arba „Add to Home screen“.
- Pirmą kartą puslapį atverk prisijungus prie interneto, kad service worker galėtų išsaugoti programėlės failus. Toliau ji atsidaro ir be tinklo.

## Funkcijos

- „Mano profilis“ ir „Žmonos profilis“ su atskirais antropometriniais duomenimis, kalorijų tikslais, dienoraščiu ir svorio istorija. Viršuje esantis pasirinkimas perjungia aktyvų profilį.
- Kalorijų tikslas apskaičiuojamas pagal Mifflin–St Jeor formulę, aktyvumą ir 400 kcal deficitą. Baltymų orientyras: 1,6 g × tikslinis svoris kilogramais. Profilio skiltyje baltymų tikslą galima pakeisti rankiniu būdu arba grąžinti automatinį skaičiavimą.
- Septynių dienų valgiaraštis su pusryčiais, pietumis ir vakariene. Patiekalai bendri abiem žmonėms, porcijų dydžiai bei apytikslės kalorijos ir baltymai skaičiuojami kiekvienam atskirai. Galima pakeisti vieną patiekalą arba sukurti kitą savaitę.
- Pirkinių sąrašas sumuoja abiejų žmonių ingredientų kiekius, grupuoja pagal kategorijas ir leidžia pažymėti nupirktus produktus.
- Lidl, Maxima ir Norfa palyginimui kainas reikia įvesti rankiniu būdu arba importuoti CSV. Kainos nerenkamos automatiškai; akcijos žymimos naudotojo įvesta informacija. Kaina nurodoma už kg (kietiems produktams), litrą (skysčiams) arba vienetą. Pigiausias krepšelis rodomas tik tada, kai tai parduotuvei įvestos visų sąrašo produktų kainos.
- CSV stulpeliai: `store,ingredientId,price,promo,product`. Galima atsisiųsti šabloną programėlės „Kainos“ skiltyje. Parduotuvės: `Lidl`, `Maxima`, `Norfa`; produkto ID pateikiami šablone.

## Duomenų saugojimas ir migracija

- Nauji duomenys saugomi naršyklės `localStorage` rakte `mma-data-v2`.
- Pirmo atnaujintos versijos paleidimo metu esamas `mma-data` nuskaitomas, dabartinis profilis ir jo maisto bei svorio įrašai priskiriami „Mano profiliui“, o perkeltas objektas patikrinamas prieš naudojimą.
- Senasis `mma-data` raktas neperrašomas ir neištrinamas. Jei perkėlimas ar įrašymas nepavyksta, programėlė apie tai praneša ir nevalo pradinio rakto.
- Atsarginei kopijai naršyklės kūrėjo įrankiuose nukopijuok `mma-data-v2` reikšmę. Valant svetainės duomenis gali būti ištrinti abu raktai.

## Kainų duomenų patikimumas

Programėlė neturi nemokamo patikimo automatinio kainų ar akcijų tiekimo Lidl, Maxima ir Norfa parduotuvėms. Todėl jokių kainų nepateikia, kol jų neįvedi. Krepšelio palyginime dalinės sumos aiškiai pažymimos; ekonomiškiausiu vadinamas tik pilnai įkainotas krepšelis. Kainų ir akcijų teisingumą bei atnaujinimo datą patikrink parduotuvėje prieš pirkdamas.

## Pastabos

Valgiaraščio maistinės vertės yra apytikslės receptų reikšmės, o porcijos proporcingai derinamos prie kalorijų tikslo. Tai nėra medicininė priemonė. Nėra maisto nuotraukų atpažinimo, debesų sinchronizavimo ar automatinių parduotuvių kainų ištraukimo funkcijų.
