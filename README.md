# Rekenschrift voor Android

Nederlandse rekenapp (optellen, aftrekken, keersommen) met een printbaar werkblad. De app zelf staat in `app/src/main/assets/www/index.html` en draait offline in een WebView.

Elke push naar `main` bouwt via GitHub Actions een ondertekende APK en zet die onder **Releases**.

De sleutel `app/release.keystore` ondertekent elke versie, zodat updates over de oude versie heen installeren. Houd deze repo privé.
