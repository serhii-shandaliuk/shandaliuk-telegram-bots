# Codzienny raport dla właściciela: sprzedaż, należności i magazyn o 8:00

> Originally published at [https://shandaliuk.dev/pl/blog/raport-dla-wlasciciela/](https://shandaliuk.dev/pl/blog/raport-dla-wlasciciela/) by [shandaliuk.dev](https://shandaliuk.dev/).

Autor: [Serhii Shandaliuk](https://shandaliuk.dev/pl/) Aktualizacja 16.12.2026

Dobry codzienny raport dla właściciela mieści się na jednym ekranie telefonu i ma cztery bloki: wczorajsza sprzedaż, kto spóźnia się z płatnością, co się kończy w magazynie i które zamówienia utknęły. Tylko to, co wymaga uwagi dzisiaj. Analityk AI sam zbiera taki raport z Allegro, sklepu, faktur, banku i magazynu i wysyła go na Telegram o 8:00.

## Co powinno być w raporcie

| Blok | Po co | Skąd dane |
|---|---|---|
| Wczorajsza sprzedaż | Zobaczyć, czy dzień był zwyczajny | Allegro, sklep, kasa |
| Zaległe płatności | Przypomnieć klientowi pierwszego dnia, a nie po miesiącu | Faktury i bank |
| Co się kończy | Zamówić towar, zanim oferta się zatrzyma | Magazyn albo arkusz stanów |
| Zaległe zamówienia | Wysłać, zanim kupujący anuluje | Allegro, sklep, dostawy |
| Klienci, którzy przestali zamawiać | Zadzwonić, zanim klient odejdzie na dobre | Historia zamówień i faktur |

## Czego w raporcie być nie powinno

- **Wszystkich liczb po kolei.** Raportu na trzy ekrany nikt nie czyta. O resztę można zapytać głosem.

- **Liczb bez źródła.** Jeśli nie widać, skąd jest liczba i z której godziny, trudno jej ufać.

- **Tego, co nie wymaga działania.** „Wszystko w porządku” w jednej linijce jest lepsze niż tabela z normalnymi wskaźnikami.

## Przykład raportu

Dzień dobry. Wczoraj sprzedaż 6 240 zł: Allegro 4 100 zł, sklep 2 140 zł. To o 12% więcej niż w zeszły wtorek.

Zaległe płatności: 2 klientów, 11 300 zł. Najdłużej Budmax: 9 800 zł, 21 dni.

Kończy się: grzejnik Termo 2000, zostały 3 szt., sprzedaje się 2 szt. dziennie.

Niewysłane od ponad 2 dni: 1 zamówienie na Allegro, 389 zł.

Nie zamawia od 45 dni: Kowalski Instalacje, wcześniej zamawiał co miesiąc.

Pod każdą liczbą analityk pokazuje źródło i godzinę danych, na przykład „Allegro, dane z 07:55”.

## Jak to zrobić

Można ręcznie: co rano otwierać panele i przepisywać liczby. To 20–30 minut dziennie i właśnie z tego nawyku właściciele rezygnują najszybciej.

Można automatycznie. Analityk AI łączy się z Twoimi systemami z dostępem tylko do odczytu, liczy liczby kodem i wysyła raport o 8:00. Poranny raport jest w każdym pakiecie, od 996 zł. Co dokładnie obejmuje każdy pakiet, rozpisałem w artykule [Ile kosztuje asystent AI dla firmy w Polsce](https://shandaliuk.dev/pl/blog/ai-asystent-cena/).

[Zapytaj bota sklepu „TeploDim” na Telegramie](https://t.me/shandaliuk_demo_bot?start=teplodim--blog-raport)

## Pytania

### Czy można zmienić, co będzie w raporcie?

Tak. Bloki i progi ustawiamy pod Twoją firmę, na przykład „ostrzegaj, gdy stan jest mniejszy niż tydzień sprzedaży”.

### Czy raport może przychodzić o innej godzinie niż 8:00?

Tak, o dowolnej. 8:00 to po prostu wygodny początek dnia pracy.

### A jeśli chcę zapytać o coś, czego nie ma w raporcie?

Pytasz głosem albo tekstem w tym samym czacie, na przykład „ile zarobiliśmy na Allegro w listopadzie?”.

**Autor:** Serhii Shandaliuk, programista, podłączam asystentów AI do danych firm w Polsce. Aktualizacja 16.12.2026.

Firmy, towary i liczby w przykładzie są zmyślone. To ilustracja, nie gwarancja wyniku.

---

Originally published at [https://shandaliuk.dev/pl/blog/raport-dla-wlasciciela/](https://shandaliuk.dev/pl/blog/raport-dla-wlasciciela/). More on [shandaliuk.dev](https://shandaliuk.dev/).
