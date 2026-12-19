# Kode og data til specialet "Indlånsbetaen som modelrisiko"

Notebooken `FINAL_Speciale_koder.ipynb` indeholder al databehandling og estimation bag specialet. Tabel- og figurnumre i notebooken følger specialet, og oversigten øverst i notebooken viser, hvilke afsnit der hører til hvilke kapitler.

## Sådan køres notebooken

Notebooken, mappen `Data` og mappen `Data til kontrafaktisk analyse` skal ligge i samme mappe. Stierne i notebooken er relative, så der skal ikke rettes noget, før den køres. Kør alle celler fra toppen (Run All).
```
FINAL_Speciale_koder.ipynb
README.md
Data/                              rådata (afsnit 1-3 nedenfor)
Data til kontrafaktisk analyse/    rådata til kapitel 8 (afsnit 4)
skrifttyper/                       valgfri: Latin Modern Roman 10 til figurerne
Clean_data/                        laves af notebooken (afsnit 6)
Tabeller/                          laves af notebooken: en csv-fil pr. tabel, fx tabel_5_lpiv.csv
Figurer/                           laves af notebooken: figurerne som pdf og png med samme navne som i Overleaf
```

Notebooken er kørt med Python 3.11 og pandas 2.2.3, numpy 2.2.6, statsmodels 0.14.4, linearmodels 6.1, scipy 1.15.3 og matplotlib 3.10.3. Excel-filerne læses med openpyxl og xlrd.

Stikprøverne hedder det samme i notebooken og i specialet: hovedstikprøven er 2013M10-2026M07, den historiske periode 2003M01-2013M09 og hele perioden 2003M01-2026M07.

# Data

Oversigt over de datasæt, der bruges i notebooken. Alle filer lægges i mappen `Data`, og filerne til den kontrafaktiske analyse (kapitel 8) i mappen `Data til kontrafaktisk analyse`, som ligger ved siden af `Data`. Filnavnene skal være som nedenfor, fordi notebooken finder filerne ud fra navnet.

Data er hentet i efteråret 2026. Renteserierne slutter i juli 2026 (2026M07), ECB-renten i september 2026 og de pengepolitiske overraskelser i oktober 2025.

## 1. Danmarks Nationalbank (Statistikbanken)

Hentet fra [statistikbanken.dk](https://www.statistikbanken.dk) som Excel-filer (bred form, en kolonne pr. måned). Månedsdata.

| Fil | Tabel i Statistikbanken | Serier, der bruges | Periode | Bruges til |
|---|---|---|---|---|
| `DNRUIPI.xlsx` | DNRUIPI: Udestående indenlandsk indlån i pengeinstitutter | Effektiv rente (pct.) i DKK for husholdninger (S.1400) og ikke-finansielle selskaber (S.1100): anfordringsindlån, indlån i alt og tidsindskud ekskl. puljer, alle løbetider | 2003M01-2026M07 | Afhængige variable i hele analysen; tabel 2, 4-6, B.1-B.9, C.2-C.9, D.1, D.5-D.13; figur 3, 5, 6, A.1-A.3, B.1, C.1-C.5, D.1 |
| `DNRNIPI.xlsx` | DNRNIPI: Nye indenlandske indlån i pengeinstitutter | Effektiv rente på nye tidsindskud ekskl. puljer (alle løbetider og op til 3 mdr.), HH og NFC | 2003M01-2026M07 | Mekanismetjek: tabel 2, D.1, D.12, E.6; figur 5 |
| `DNRENTM.xlsx` | DNRENTM: Rentesatser og aktieindeks (månedsobservationer) | Indskudsbevisrenten og folioindskudsrenten (månedsultimo), 1-måneds CIBOR | 1985M10-2026M08 | Den pengepolitiske rente $r^P_t$ i alle modeller; tabel C.1 (CIBOR) |
| `DNPINDK.xlsx` | DNPINDK: Indenlandsk indlån i pengeinstitutter | Ultimobalance (mio. kr.) for anfordringsindlån og tidsindskud, HH og NFC | 2003M01-2026M07 | Figur 4; likviditetsvariablen i tabel B.8 |
| `DNRUGPI.xlsx` | DNRUGPI: Pengeinstitutternes forretninger, gruppeinddelt | Rente på udestående indlån i alt for pengeinstitutter i alt, store og mellemstore institutter | 2003M01-2026M07 | Tabel D.4 og betavarianten for store institutter (tabel E.1) |
| `DNRUPPPI.xlsx` | DNRUPPPI: Pengeinstitutternes forretninger fordelt på percentiler | Øvre og nedre decil af renten på indlån i alt, HH og NFC | 2003M01-2026M07 | Tabel D.11 |
| `Data til kontrafaktisk analyse/DNRUIPI_2.xlsx` | DNRUIPI (andet udtræk) | Forretningsomfang og rentebetalinger (mio. kr.) for anfordringsindlån, HH og NFC | 2013M10-2026M08 | Sektorvolumener og effektive renter ultimo 2024 (afsnit 5.5, tabel 3) |

Nationalbanken omlagde MFI-statistikken i oktober 2013, så niveauerne før og efter 2013M10 er ikke direkte sammenlignelige. Notebooken udelader derfor renteændringen fra 2013M09 til 2013M10 i alle estimationer i første differenser.

## 2. ECB Data Portal

Hentet fra [data.ecb.europa.eu](https://data.ecb.europa.eu) som Excel-filer i lang form (arket `DATA(...)`).

| Fil | Datasæt og serienøgle | Indhold | Periode | Bruges til |
|---|---|---|---|---|
| `Deposit_facility_long.xlsx` | FM: `FM.D.U2.EUR.4F.KR.DFR.LEV` | ECB's indlånsfacilitetsrente (daglig, månedsultimo i notebooken) | 1999-2026M09 | Instrument i LP-IV (tabel 5, bilag C); figur 2, 3, A.3; tabel 2, A.2, A.4 |
| `HH_Overnight_depositis_long.xlsx` | MIR: `MIR.M.<land>.B.L21.A.R.A.2250.EUR.N` | Rente på dag-til-dag-indlån fra husholdninger, 21 lande og euroområdet (U2) | 1980-2026M07 | Figur A.3, tabel A.4, D.2, D.3, C.3 |
| `NFC_overnight_deposits_long.xlsx` | MIR: `MIR.M.<land>.B.L21.A.R.A.2240.EUR.N` | Rente på dag-til-dag-indlån fra virksomheder, 21 lande og euroområdet (U2) | 2000-2026M07 | Figur A.3, tabel A.4, D.2, D.3, C.3 |
| `ECB_Data_Portal_long_20260916124301.xlsx` | SSI: `SSI.A.<land>.122C.H10.X.A1.Z0Z.Z` | Herfindahl-indeks for kreditinstitutternes samlede aktiver (årlig) | 1999-2025 | Tabel A.5, D.2, D.3 |

## 3. Pengepolitiske overraskelser

| Fil | Kilde | Indhold | Periode | Bruges til |
|---|---|---|---|---|
| `Dataset_EA-MPD.xlsx` | Euro Area Monetary Policy Event-Study Database (Altavilla et al., 2019), [ecb.europa.eu](https://www.ecb.europa.eu/pub/pdf/annex/Dataset_EA-MPD.xlsx) | Ændringen i 3-måneders OIS (basispoint) i Monetary Event Window omkring ECB's møder | 1999-2025M10 | Alternativt instrument: tabel C.3, C.4; figur C.2 |
| `shocks_ecb_mpd_me_m.csv` | Jarociński og Karadi (2020), opdateret serie: [github.com/marekjarocinski/jkshocks_update_ecb](https://github.com/marekjarocinski/jkshocks_update_ecb) (`shocks/shocks_ecb_mpd_me_m.csv`) | Månedlige pengepolitiske stød (MP) og informationsstød (CBI), samlet overraskelse (pc1) | 1999M01-2025M10 | Tabel C.4 |

Datokolonnen i EA-MPD er blandet: datoer og tekst som "14/12/2023" (dag først). Notebooken læser de to typer hver for sig.

## 4. Data til den kontrafaktiske analyse (mappen `Data til kontrafaktisk analyse`)

| Fil | Kilde | Indhold | Bruges til |
|---|---|---|---|
| `TRA_OTH.csv` | EBA, 2025 EU-wide stress test, bankspecifikke resultater (transparensdata), [eba.europa.eu](https://www.eba.europa.eu) | NII, renteindtægter og -udgifter, resultat før skat, skat, CET1, REA og CET1-ratio (mio. euro) for 2024 (faktisk og CRR3) og 2025-2027 (grundscenariet og det ugunstige scenarie). Bankerne findes via LEI-koden | Tabel 3, 7, 8, E.2-E.5, E.10; figur 7, 8 |
| `Additional Pillar 3 Disclosures Q4 2024_danske bank.xls` | Danske Bank, søjle 3-rapport Q4 2024 | Skema EU LIQ1, EU IRRBB1 og EU KM1 | Husholdningsandel (tabel 3), tabel E.7-E.9 |
| `Jyske+Bank+Disclosure+Q4+2024.xlsx` | Jyske Bank, søjle 3-rapport Q4 2024 | Skema EU LIQ1, EU IRRBB1 og EU KM1 | Husholdningsandel (tabel 3), tabel E.7-E.9 |
| `additional_pillar_3_disclosure_q4_24_2025-02-05_nykredit.xlsx` | Nykredit, søjle 3-rapport Q4 2024 | Skema EU LIQ1, EU IRRBB1 og EU KM1 | Husholdningsandel (tabel 3), tabel E.7-E.9 |

## 5. Tal, der er indtastet direkte i notebooken

| Tal | Kilde | Afsnit i notebooken |
|---|---|---|
| 1-måneds og 3-måneds DKK-swaprente ultimo 2024 og i 2025-2027 (grundscenariet og det ugunstige scenarie) | ESRB (2025), makrofinansielt scenarie til EBA's stresstest 2025 | 7.2 |
| Bankernes anfordringsindlån ultimo 2024 (891,6, 145,5 og 99,1 mia. kr.) | Danske Bank (Fact Book Q4 2024, tabel 1.7.5), Jyske Bank (årsrapport, note 33) og Nykredit (årsrapport, note 37) | 7.2 |
| Dansk andel af Danske Banks indlån (57,6 pct.) | Danske Bank, Fact Book Q4 2024, tabel 1.7.2 og 2.2.2 | 7.2 |
| Danske Banks gennemsnitlige genprisningsløbetid for indlån uden fast løbetid (1,95 år) | Danske Bank, Risk Management 2024 (EU IRRBBA) | 8 |
| Kurs 7,46 kr. pr. euro | Omregning af EBA's tal | 7.2 |

## 6. Konstruerede datasæt (mappen `Clean_data`)

| Fil | Indhold | Laves i notebookens afsnit |
|---|---|---|
| `monthly_rates.csv` | Samlet månedligt datasæt 2003M01-2026M07: renter, førstedifferenser, indlånsspænd, regimer og markering af den tekniske justering i 2021M03 | 2.7 |
| `volumener.csv` | Indlånsvolumener (mia. kr.) og anfordringsandele | 2.4 |
| `betaer_A3.csv` | Indlånsbetaer til den kontrafaktiske beregning (tabel E.1) | 7.1 |
| `A3_resultater.csv` | ΔNII og ΔCET1 pr. bank, husholdningsandel, betavariant, scenarie og år | 7.3 |
