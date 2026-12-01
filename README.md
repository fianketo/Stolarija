# Stolarski kalkulator

Web aplikacija (PWA) za stolare: jedan HTML fajl, bez servera, može da se instalira na telefon i radi i bez interneta.

- **Krojenje ploča**: unese se veličina ploče, debljina reza i obrez, pa lista delova (naziv, dužina, širina, komada). Aplikacija raspoređuje delove po pločama, crta raspored u razmeri i računa broj ploča, iskorišćenost i otpad. Raspored se seče ravnim prolaznim rezovima (formatizerka). Kvačica „Okr.“ dozvoljava okretanje dela; isključi je gde je bitan smer šare.
- **Rupe za police**: unese se visina (ceo element ili unutrašnja visina), broj polica i debljina materijala. Aplikacija računa ravnomeran razmak i visine na kojima se buše rupe.
- Podaci se čuvaju samo na uređaju (`localStorage`).

Otvara se na `https://fianketo.github.io/Stolarija/` (kad se uključi GitHub Pages: Settings → Pages → Deploy from branch → main / root). Instalacija: Android Chrome → ⋮ → *Instaliraj aplikaciju*; iPhone Safari → Podeli → *Dodaj na početni ekran*.
