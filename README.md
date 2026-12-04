# Pădurea din satelit

Proiect de inovare FIRST LEGO League: un site unde desenezi o zonă de pădure pe hartă și afli, din imagini Sentinel-2, dacă a fost defrișată, dacă vegetația e slăbită și ce tip de pădure este (conifere, foioase sau amestec).

**Site:** https://stancupatrick1.github.io/padure-din-satelit/

## Cum funcționează

1. Pentru fiecare an ales se iau cele mai senine imagini Sentinel-2 din iunie–august (10 m/pixel).
2. Se calculează NDVI = (NIR − Roșu) / (NIR + Roșu), iar norii sunt eliminați cu stratul SCL.
3. Pădure dispărută: NDVI ≥ 0,65 înainte și sub 0,40 după. Pădure slăbită: scădere de cel puțin 0,12.
4. Tipul pădurii: se compară vara cu o imagine fără zăpadă din sezonul rece. Coniferele rămân verzi, foioasele nu.

Raportul se generează automat din cifre. Butonul „Cere raportul scris de Claude” trimite cifrele și imaginile la un server Supabase (`supabase/functions/raport-padure`), care păstrează cheia API ascunsă și cere raportul de la Claude.

## Date

- Imagini: Copernicus Sentinel-2, prin Earth Search (AWS)
- Hartă de fundal: Esri World Imagery
