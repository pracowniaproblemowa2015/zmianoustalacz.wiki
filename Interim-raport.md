## PRACOWNIA PROBLEMOWA - POLITECHNIKA KRAKOWSKA - 2015

Lider grupy - Przemysław Michalik

Programista główny - Łukasz Kracoń

Strona internetowa, raportowanie - Piotr Marchlewicz

Grafik, tester - Łukasz Paczkowski

Pomoc programistyczna, tester - Hubert Żarna, Piotr Kuźma




**1. Opis problemu.**

Problem dotyczy optymalizacji pracy personelu medycznego w szpitalu. Należy zoptymalizować harmonogram pracy dla 13 pielęgniarek, zatrudnionych na różnych kontraktach godzinowych. Harmonogram ma być opracowany na 35 dni(5 tygodni) i ma zapewnić obsadę personelu na wszystkich zmianach zgodnie z wymaganiami.



**Ograniczenia obowiązkowe**
* Wszystkie zmiany muszą być pełne
* Na każdy dzień pielęgniarka może zostać tylko na jednej zmianie
* Każda z pielęgniarek może przekroczyć swój etat maksymalnie o 4 godziny na 5 tygodni.
* Maksymalna liczba nocnych zmian (N) to 3 na okres 5 tygodni.
* Pielęgniarka musi dostać co najmniej 2 weekendy wolne na 5 tyg. Wolny weekend to 60 godzin, a w tym na pewno od soboty 00:00 do poniedziałku 04:00.
* Po serii co najmniej 2 zmian nocnych wymagana jest przerwa 42 godzin.
* Wymagana jest 11 godzinna przerwa co 24 godziny
* Po nocnej zmianie musi nastąpić 14 godzinna przerwa. Wyjątkiem jest raz na 21 dni w ciągu kolejnych 24 godzin - przerwa może trwać 8 godzin. 
* maksymalnie 3 nocne zmiany pod rząd.
* maksymalnie 6 dni pracy pod rząd.
* 1 z 12 pielęgniarek nie bierze popołudniowej zmiany (L)


**Ograniczenia dodatkowe**
* Przez okres Piątek 22.00 - Poniedziałek 00.00 - pielęgniarki nie mają żadnej zmiany, albo co najmniej dwie (complete Weekend)
* Dla pracowników dostępnych 30-48 godzin tygodniowo seria nocnych zmian powinna być 2 lub 3. Może być przed inną serią. (przyp. Takie osoby powinny mieć 2 - 3 noce po rząd w innym wypadku naruszamy ograniczenie)
* Przerwa po serii zmian D, E, L to minimum 2 dni
* Dla Pracowników dostępnych 0 - 30 godzin tygodniowo, ilość zmian w tygodniu to 2 - 3.
* Dla Pracowników dostępnych 0 - 30 godzin tygodniowo, seria zmian w tygodniu to 2 - 3.
* Nie powinno być nocnej (N) zmiany po porannej (E)



**Ogólne wymagania:**

Wygenerowany plan powinien:
* spełniać wszystkich ograniczenia obowiązkowe
* spełniać przynajmniej część ograniczeń dodatkowych
* stanowić jedną całość z planem pozostałych pielęgniarek.

**Wymagania dla administratora systemu:**
* wyświetlanie całego planu
* wyświetlenie planu poszczególych pielęgniarek
* generowanie planu dla pielegniarek z uwzględnieniem wszystkich ograniczeń.



