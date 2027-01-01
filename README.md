# Choosing Where Fore Coffee Should Open Its Next 50 Stores with DDD

An end-to-end business strategy portfolio project using data-driven decision-making (DDD) to compare 48 Indonesian cities and regencies and choose where Fore Coffee should open its next 50 stores (2025 – 2026 data).

**Tools Used:** Microsoft Excel, Google Slides, Claude (Data Gathering)

**Methods / Metrics:** Data Collection, Issue Tree, Market Sizing, City Scoring, Unit Economics, Scenario and Sensitivity Analysis, Stores per 100k People, Average Daily Sales (ADS), Store Cash Margin, Payback Period

---

## 📌 Business Overview

Fore Coffee had 388 active stores in Indonesia in September 2026, after opening more than 70 in nine months. Its website already lists stores in 100 cities and regencies, so few large cities are still empty. We compare 48 cities and regencies outside Greater Jakarta to answer three questions:

1. Should the next 50 stores go to existing cities, new cities, or both?
2. Which cities have room for more stores?
3. How long does a new store need to pay back its investment?

The goal is to help the expansion team decide which cities to open first.

---

## 🗂️ Dataset

We will use Claude to get pass through the start of our project with Data Gathering/Collecting with the Data Information and Source Table:

| Data | Period | Source |
|---|---|---|
| Food and drink spending per person, by city | 2025 | [BPS](https://www.bps.go.id/id/statistics-table/2/MjEyMyMy/rata-rata-pengeluaran-perkapita-seminggu--menurut-kelompok-makanan-minuman-jadi-per-kabupaten-kota--rupiah-kapita-minggu-.html) |
| Female population by city and age | 2026 | [BPS](https://www.bps.go.id/id/statistics-table/2/Mjc5MiMy/jumlah-penduduk-perempuan-menurut-kabupaten-kota-dan-kelompok-umur.html) |
| Population by province and sex | 2020 | [BPS](https://www.bps.go.id/id/statistics-table/2/MTg4NiMy/jumlah-penduduk-hasil-proyeksi-menurut-provinsi-dan-jenis-kelamin--ribu-jiwa-.html) |
| Store locations (426 website listings) | January 2027 | [Fore Coffee](https://fore.coffee/store/) |
| Company results and number of stores | 2025 – 2026 | [Fore Coffee](https://fore.coffee/fore-records-idr-1-6-trillion-revenue-with-ebitda-growing-71-yoy-in-9m26/), [NH Korindo Sekuritas](https://www.nhis.co.id/wp-content/uploads/2026/07/XA-FORE-Initiation-Report_22-July-2026.pdf), [Mikirduit](https://www.mikirduit.com/saham-fore-masih-tidak-tergoyahkan-pelemahan-daya-beli-begini-prospeknya/), [Receh.in](https://www.receh.in/2026/11/fore-buka-85-gerai-baru-estimasi-capex.html) |
| Daily sales per store, payback period and discounts | 2026 | [BCA Sekuritas](https://bcasekuritas.co.id/api/pdf/FORE%20-%20Small%20Cup,%20Big%20Returns.pdf), [NH Korindo Sekuritas](https://www.nhis.co.id/wp-content/uploads/2026/07/XA-FORE-Initiation-Report_22-July-2026.pdf), [IDX broker report](https://www.idx.co.id/Media/cqxnau5b/lre-fore-id-cc-260424.pdf) |
| Investment per store | 2026 | [Receh.in](https://www.receh.in/2026/11/fore-buka-85-gerai-baru-estimasi-capex.html), [Kabar Bursa](https://www.kabarbursa.com/syariah/fore-kebut-100-toko-baru-tidak-ada-dividen-saham-uma) |
| Minimum wage | 2027 | [Ingeos Atlas](https://atlas.ingeos.co/umk), checked against a second source for each city (see the `Wage_Sources` sheet) |

Claude decided to estimate the Total Population, Market Size and Store Cash Margin, because this data is not available for every city.

- **Total population:** women in 2026 divided by the female share of the province in 2020
- **Market size:** total population × weekly drinks spending × 52 weeks
- **Store cash margin:** an assumption of 15% to 25%, tested in three cases

---
