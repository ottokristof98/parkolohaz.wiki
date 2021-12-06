# Bejelentkezés

A bejelentkezés gombra kattintva az adatok beolvasása a megfelelő mezőkből. Üres mező ellenőrzése. Ha megtalálható a megadott felhasználónév és jelszó kombináció, akkor igen válasz küldése a frontendnek, ahol “sikeres bejelentkezés” visszajelzés a felhasználó felé, majd továbbítás a felhasználói felületre.

# Regisztráció

Regisztráció gombra kattintva megtörténik az adatok beolvasása a megfelelő mezőkből. Adatok átadása string tömbben a backendnek. Az adatok formai és tartalmi ellenőrzése. Ha minden rendben van, akkor adatbázisba kerülnek, és “sikeres regisztráció” küldése. Ha a jelszavak nem egyeznek, akkor “jelszavak nem egyeznek” küldése. Ha valamelyik mező nem megfelelően, vagy nincs kitöltve, akkor “nincs kitöltve megfelelően az összes mező” küldése. A visszajelzés értéke szerint üzenet megjelenítése a felhasználónak.

# Felhasználói felület 

Az összes parkoló listázása adatbázisból történik. Ha nem található parkoló, akkor üres ArrayList átadása. Ha van parkoló, akkor azt ArrayList-ben adja át a frontend részére. Minden garázs megjelenítése a frontenden.

# Foglalás