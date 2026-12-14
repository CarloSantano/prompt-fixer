# Prompt Fixer: trys darbo režimai

Rašyk arba diktuok natūraliai. Prompt Fixer padeda išgryninti tikslą,
išsaugoti svarbius reikalavimus, parinkti metodą ir gauti patikrinamą
rezultatą. Atskiro serverio ar API rakto šiam paketui nereikia.
Vykdymo prieiga, modeliai ir jų naudojimo kaina priklauso nuo tavo AI aplinkos.

## Kaip naudoti

| Komanda | Kas vyksta |
| --- | --- |
| Tag Prompt Fixer | Tik pagerina promptą ir sustoja. |
| Tag Prompt Fixer vykdyk (EXECUTE) | Pagerina ir atlieka autorizuotą užduotį. |
| Tag Prompt Fixer AUTO | Atkuria kontekstą, parengia planą, gauna vieną patvirtinimą ir paleidžia palaikomą vykdytoją. |

AUTO tinka ir jau pradėtam projektui: pirmiausia patikrinami aktualūs failai,
priimti sprendimai ir likę darbai. Planas turi aiškų rezultatą, patikras,
vykdymo apimtį, modelį bei resursų ribas. Patvirtinęs planą gali pasakyti
„Paleisk pagal šį planą“. Jei native Goal ar persistent vykdymas neprieinamas,
AI turi įvardyti kliūtį, o ne apsimesti paleidęs užduotį. Mokamas API
nepaleidžiamas be konkrečiai patvirtinto biudžeto.

## Codex arba Claude Code

1. Parsisiųsk repozitoriją per **Code → Download ZIP** ir išskleisk arba
   naudok `git clone https://github.com/CarloSantano/prompt-fixer.git`.
2. Pasirink esamą projektą (naujam projektui gali sukurti tuščią aplanką).
3. Nukopijuok **visą** `skills/prompt-fixer` aplanką, įskaitant `references`:

| Aplinka | Vieta tavo projekte |
| --- | --- |
| Codex | `.agents/skills/prompt-fixer/` |
| Claude Code | `.claude/skills/prompt-fixer/` |

Atverk arba iš naujo įkelk projektą asistente. Patikrink, ar įgūdžių sąraše
matomas `prompt-fixer`. Codex pavyzdžiai:

```text
$prompt-fixer Noriu vidinio pardavimų įrankio, techniką pasirink pats.
$prompt-fixer EXECUTE: Sutvarkyk patvirtintą CSV eksportą ir patikrink.
$prompt-fixer AUTO: Tęsk šį projektą, suplanuok likusį darbą.
```

Claude Code pradėk nuo `/prompt-fixer`. Pirmas režimas rodo originalią užklausą,
patobulintą promptą ir pakeitimų paaiškinimą. „Tik galutinį promptą“ paslepia
palyginimą. Diegimo pagalbininkas (Python 3.12+) aprašytas
[README](../README.md#quick-install-codex-or-claude-code). Jis saugo ankstesnius
valdomus diegimus ir atsisako perrašyti tavo pakeistus failus.

## ChatGPT Work Mode

Jei paskyroje palaikomi privatūs papildiniai, iš
[Releases](https://github.com/CarloSantano/prompt-fixer/releases/latest)
parsisiųsk naujausią paketą su trimis režimais. Pridėk ZIP Work pokalbyje,
kuriame prieinamas Plugin Creator, ir paprašyk:

```text
Sukurk man privatų Prompt Fixer pluginą iš pridėto archyvo.
Patikrink, kad prieinamas prompt-fixer skill su visomis references.
```

Pasirink sukurtą pluginą ir naudok @Prompt Fixer, @Prompt Fixer EXECUTE arba
@Prompt Fixer AUTO. Jeigu tavo paskyra nepalaiko privataus plugino,
pridėk skill failus pokalbyje ir paprašyk juos perskaityti bei taikyti.
Tai veiks to pokalbio kontekste, ne kaip globalus diegimas. Vien GitHub
nuorodos įklijavimas neįdiegia plugino automatiškai.

## Diktavimas, savo komandos ir hotkeys

Gali naudoti Wispr Flow, Handy, Lemon arba kitą diktavimo programą.
Pasirink patogų įrašymo hotkey ir diktuok komandą prieš pačią užduotį.
Jei programa palaiko snippets / text expansion, gali susikurti trumpesnius
savo žodžius. Pavyzdžiui, „prompt juodraštis“, „prompt darbas“ ir
„prompt misija“. Jie turi būti susieti su atitinkama kanonine komanda.
Nėra būtina naudoti būtent šiuos žodžius.

Kad AI padėtų sukonfigūruoti būtent tavo sistemą, parašyk:

```text
Padėk man susikonfigūruoti Prompt Fixer balso komandas ir hotkeys.
Perskaityk references/voice-setup.md. Jei nežinai, paklausk, kokią
operacinę sistemą, diktavimo programą ir AI aplinką naudoju, kokie mano
dabartiniai spartieji klavišai ir kokius trumpinius noriu pasirinkti.
Pasiūlyk patogias nekonfliktuojančias komandas FIX, EXECUTE ir AUTO,
parodyk, kaip jas nustatyti, ir padėk išbandyti. Nekeisk globalių
nustatymų ir neįjunk automatinio siuntimo ar mokamo apdorojimo be leidimo.
```

Išsamios programėlių instrukcijos ir patikros:
[Voice & hotkeys guide](../skills/prompt-fixer/references/voice-setup.md).
Wispr turi snippets ir keičiamus shortcuts; Handy turi transkribavimo
hotkey bei individualų žodyną; Lemon naudok Dictation režimą ir
žodyną, kai palaikoma. Žodynas savaime nėra komandos išplėtimo funkcija.
Balsu ištarta @ žyma savaime nepasirenka plugino ChatGPT meniu.

Pirmiausia patikrink, ką diktavimo programa įrašo į paprastą teksto lauką,
tada išbandyk visus tris režimus su nepavojinga užduotimi. FIX turi
sustoti po perrašymo; EXECUTE pateikti rezultatą; AUTO palaukti
patvirtinimo ir tik po jo paleisti faktiškai palaikomą vykdytoją.
