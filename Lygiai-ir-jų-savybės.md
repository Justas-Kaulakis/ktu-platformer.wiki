## Trumpai apie lygius

Lygiai – erdvės, kuriose ir vyksta visas žaidimo veiksmas, savo dizainu primenančios požeminius kalėjimus (būtent iš šito principo ir kildinamas žaidimo pavadinimas). Svarbiausias žaidėjo tikslas kiekviename lygyje – iš jo pabėgti. Tai padaryti padeda ne tik tam tikslui suteikiamos pagalbinės priemonės tiek žaidėjo aksesuaro, tiek lygyje esančio objekto pavidalais, bet ir kontrolinių punktų, skiriančių žaidėjui skirtingų tipų platformas ir tam tikrą bendrą jų skaičių bei saugančių žaidėjo pažangą iki tam tikros vietos, gausa.

Žaidime iš viso egzistuoja **4 lygiai** – po vieną kiekvienam kūrėjui.

## Kontrolinis punktas (angl. _checkpoint_)

Tai tarpinė stotelė, kurioje žaidėjas pažymi, jog perėjo prieš jį buvusias kliūtis, ir gauna kitai sričiai pereiti reikalingus įrankius. Be to, žaidėjo atributai (platformų skaičius ir gyvybės) yra atstatomi į maksimalias reikšmes.

Nors lygiuose kontrolinių punktų skaičius skiriasi, kiekvienas iš jų turi bent 3 kontrolinius punktus.

Kol žaidėjas nėra pasiekęs tam tikro kontrolinio punkto, tol minėtas punktas yra „neaktyvus“. Vos tik tai įvyksta, punktas yra „aktyvuojamas“ – atmetant naujų įrankių suteikimą, tai yra indikuojama užsidegusios kontrolinio punkto šviesos. Nuo suaktyvinimo akimirkos tam tikras punktas tampa nauja žaidėjo prisikėlimo vieta po mirties ar platformų šautuvo perkrovimo.

![Checkpoint](https://i.postimg.cc/XNGDmPc7/Checkpoint.png)
![Checkpoint2](https://i.postimg.cc/XJmRC63X/Checkpoint2.png)

## Vartai

Prieš kiekvieną tarpinę stotelę stovi užrakinti vartai. Jiems atrakinti reikalingas tam tikros spalvos raktas. Vartų rakto objektas randamas lygio ruožo metu įveikiant kliūtis, „sergėjančias“ raktą. Kad raktą būtų galima panaudoti, žaidėjas turi ne tik rasti ir pasiimti rakto objektą, bet ir be mirčių ar platformų šautuvo perkrovimų susiliesti su vartais. Tam įvykus vartai yra atrakinami, o pats žaidėjas gali netrukdomai pereiti į kitą vartų pusę (kur yra kontrolinis punktas).

![Gate](https://i.postimg.cc/wjcBLfSV/gate.png)

## Raktai

Tai objektai, leidžiantys žaidėjams atsirakinti vartus, vedančius į sekantį ruožą. Priklausomai nuo vartų, kuriuos gali atrakinti bet koks vienas raktas, galima išskirti 5 raktų tipus:
1. **Baltasis** (tekstūra jis panašus į geltoną raktą, bet jį galima nuo jo atskirti dėl didesnio geltonos spalvos sodrumo geltoname rakte)
1. **Mėlynasis**
1. **Raudonasis**
1. **Geltonasis**
1. **Žaliasis**

![Key](https://i.postimg.cc/zBk4BHvD/Key.png)

Rakto turėjimas ar neturėjimas indikuojamas kairiajame apatiniame kampe esančių pranešimų.

**_SVARBU!_** Mirtis arba šautuvo perkrovimas iš žaidėjo atims ir jo turimus raktus.

## Lygio pabaigos portalai

Šie objektai yra kiekvieno lygio palaima – perėjimas į sekantį lygį reiškia, jog žaidėjas yra 1 lygiu arčiau pabėgimo iš požeminio kalėjimo.

Lygio pabaigos portalai svarbumu neatsilieka nuo vartų, nes abiem atvejais priimta, jog erzinančių spąstų prie pat vartų ar lygio pabaigos portalų neturėtų būti.

![Portal](https://i.postimg.cc/ZRYVw7YZ/portal.png)