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
| Food and drink spending per person | 2025 | [BPS](https://www.bps.go.id/id/statistics-table/2/MjEyMyMy/rata-rata-pengeluaran-perkapita-seminggu--menurut-kelompok-makanan-minuman-jadi-per-kabupaten-kota--rupiah-kapita-minggu-.html) |
| Female population by age | 2026 | [BPS](https://www.bps.go.id/id/statistics-table/2/Mjc5MiMy/jumlah-penduduk-perempuan-menurut-kabupaten-kota-dan-kelompok-umur.html) |
| Store locations (426 listings) | January 2027 | [Fore Coffee](https://fore.coffee/store/) |
| Company results and store sales | 2025 – 2026 | [NH Korindo Sekuritas](https://www.nhis.co.id/wp-content/uploads/2026/07/XA-FORE-Initiation-Report_22-July-2026.pdf), [BCA Sekuritas](https://bcasekuritas.co.id/api/pdf/FORE%20-%20Small%20Cup,%20Big%20Returns.pdf), [Mikirduit](https://www.mikirduit.com/saham-fore-masih-tidak-tergoyahkan-pelemahan-daya-beli-begini-prospeknya/) |
| Investment per store | 2026 | [Receh.in](https://www.receh.in/2026/11/fore-buka-85-gerai-baru-estimasi-capex.html), [Kabar Bursa](https://www.kabarbursa.com/syariah/fore-kebut-100-toko-baru-tidak-ada-dividen-saham-uma) |
| Minimum wage | 2026 – 2027 | [Ingeos Atlas](https://atlas.ingeos.co/umk) |

Claude decided to estimate the Total Population, Market Size and Store Cash Margin, because this data is not available for every city.
