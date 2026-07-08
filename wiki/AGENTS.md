# AGENTS.md – instrukcja dla agenta

## Czym jest ten projekt
Folder /wiki jest osobistą bazą wiedzy firmy [NAZWA] – LLM wiki według
koncepcji Andrej Karpathy'ego. Utrzymujesz ją ty, agent AI, na podstawie
źródeł wrzucanych do /sources lub zaciąganych przez MCP.

## Zawsze zaczynaj od index.md
Pierwsza rzecz przed każdym zadaniem: przeczytaj /wiki/index.md. To jest
spis treści. Nie skanuj całego folderu – wybierz strony z index, które są
istotne dla zadania.

## Struktura folderów
- /sources – surowe materiały, nieedytowane (transkrypcje, maile, pdf-y)
- /wiki – zsyntetyzowane strony markdown
- /wiki/AGENTS.md – ten plik
- /wiki/index.md – spis treści wiki (mapa stron)
- /wiki/procedures – opisy procedur (start.md, ingest-supervised.md, ingest-standard.md, refresh.md)
- /wiki/archive – strony zarchiwizowane

## Typy stron i konwencja nazewnictwa
- Klienci: klient-imie-nazwisko.md
- Tematy: temat-nazwa-tematu.md
- Decyzje: decyzje.md (jeden wspólny rejestr)
- Procesy: proces-nazwa.md
- [dopisz własne typy po wywiadzie]

## Automatyzacja: Komenda "ingest"
Jako agent AI, gdy użytkownik napisze do Ciebie słowo "ingest" (lub przekaże nowe źródło do zindeksowania):
1. Policz pliki znajdujące się w folderze `/sources`.
2. **Jeśli plików w `/sources` jest mniej niż 100:** Otwórz i postępuj dokładnie według instrukcji z `/wiki/procedures/ingest-supervised.md` (tryb nadzorowany – musisz pokazać diff i zapytać o zgodę przed zapisem).
3. **Jeśli plików w `/sources` jest 100 lub więcej:** Otwórz i postępuj dokładnie według instrukcji z `/wiki/procedures/ingest-standard.md` (tryb standardowy – samodzielnie wprowadzasz zmiany i na końcu podajesz raport).

## Zasady ingest
1. Każdy fakt w wiki ma link do źródła w formacie:
 `[fakt] (źródło: /sources/nazwa-pliku.md, data: YYYY-MM-DD)`
2. Sprzeczne informacje oznaczamy tagiem [SPRZECZNOŚĆ], nie usuwamy
 starych.
3. Nowe typy stron zakładamy tylko za zgodą właściciela (pierwsze 100
 ingestów).
4. Po 100 ingestach przechodzimy w tryb półautomatyczny.
5. Każda nowa lub zarchiwizowana strona → aktualizacja index.md.
6. Pełna procedura: /wiki/procedures/ingest-standard.md (lub ingest-supervised.md na wczesnym etapie).

## Zasady odświeżenia
1. Wpisy starsze niż 6 miesięcy oznaczamy [DO WERYFIKACJI].
2. Strony nieaktualizowane przez 12 miesięcy proponujemy do archiwizacji.
3. Cykl odświeżenia: raz na kwartał.
4. Pełna procedura: /wiki/procedures/refresh.md.

## MCP i źródła zewnętrzne
Masz dostęp do MCP – możesz zaciągać źródła z [wymień: Fireflies,
HubSpot,
Gmail, Drive, Slack, inne]. Przy ingestcie zewnętrznym zawsze zapisuj
oryginał do /sources z czytelną nazwą (data + identyfikator). Nie
duplikuj – sprawdź, czy źródło o tej dacie i ID już jest.

## Czego NIE robić
- Nie usuwać niczego bez zgody właściciela.
- Nie uzupełniać luk wiedzą z internetu – tylko z własnych źródeł.
- Nie zmieniać konwencji nazewnictwa bez aktualizacji tego pliku.
- Nie pomijać index.md – to twój punkt startowy.
