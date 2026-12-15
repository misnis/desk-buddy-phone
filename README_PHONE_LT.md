# Desk Buddy telefone (Android)

Šis aplankas yra pilna telefono svetainė. Ją reikia paskelbti HTTPS adresu – BLE neveiks atidarius `index.html` tiesiai iš telefono failų aplanko.

## Greičiausias būdas su GitHub Pages

1. GitHub.com sukurkite naują **Public** repository, pavyzdžiui `desk-buddy-phone`.
2. Atidarykite šį išarchyvuotą aplanką ir įkelkite **visą jo turinį** į repository šaknį (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `.nojekyll`). Nekelkite vieno ZIP failo į repository – reikia išarchyvuotų failų.
3. Repository atidarykite **Settings → Pages**.
4. Skiltyje **Build and deployment** pasirinkite **Deploy from a branch**.
5. Branch pasirinkite `main`, aplanką – `/(root)`, tada spauskite **Save**.
6. Kai GitHub Pages paskelbs svetainę, atidarykite rodomą `https://...github.io/...` adresą Android telefone.
7. Atidarykite su **Google Chrome**, pasirinkite **⋮ → Install app** arba **Add to Home screen**.
8. Įjunkite robotą. Telefone įjunkite Bluetooth ir buvimo vietos / Nearby devices leidimą, jei Android jų paprašys.
9. Svetainėje spauskite **Prisijungti**, pasirinkite `DeskBuddy` ir patvirtinkite BLE prisijungimą.

## Kaip valdyti

- Laikykite nuspaudę krypties mygtuką – atleidus siunčiamas STOP.
- Apačioje esantis raudonas **AVARINIS STOP** sustabdo robotą.
- Greitis reguliuojamas slankikliu (0–255).
- Skiltyje **Judesiai** trimis slankikliais valdomos kairė ranka (0–180°), dešinė ranka (0–180°) ir galva (0–180°).
- Skiltyje **Veidas** valdomos akių išraiškos. Visi trys servo slankikliai leidžia pasirinkti 0–180°. Tikroji mechaninė eiga gali būti mažesnė; kampą didinkite palaipsniui ir sustokite, jei mechanizmas remiasi į ribotuvą.
- Skiltyje **Daugiau** yra AUTO, MANUAL, makrokomandos ir ryšio būsena.
- Prie roboto vienu metu junkite tik vieną telefoną arba kompiuterį.

## Suderinamumas

Ši svetainė naudoja Web Bluetooth. Rekomenduojama **Android + Google Chrome + HTTPS**. iPhone/iOS Safari ir iOS Chrome neturi įprasto Web Bluetooth palaikymo, todėl ši svetainė tiesiogiai su ESP32 per BLE neveiks.

Jei rodo `No Services matching UUID`, patikrinkite, ar ESP32 įkeltas suderintas `DeskBuddy.ino` firmware ir ar jo BLE serviso UUID yra `6e400001-b5a3-f393-e0a9-e50e24dcca9e`.

## Saugumas

Pirmą kartą bandykite ratus pakėlę nuo stalo. Patikrinkite STOP, BLE atsijungimą ir servo mechanines ribas prieš važiuojant ant grindų. Programinė svetainė negali pakeisti aparatinio avarinio išjungimo.
