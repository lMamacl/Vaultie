---
type: clip
title: "Propozycja bootstrapu projektu Rejoltance w labs"
created: 2026-11-01
updated: 2026-11-01
tags: [proposal, project-bootstrap, labs, rejoltance]
aliases: ["Rejoltance Labs Bootstrap"]
up: "[[90_Meta/_index]]"
status: accepted
---

# Propozycja bootstrapu projektu Rejoltance w `labs`

## Cel

Zarejestrować repozytorium [lMamacl/Rejoltance](https://github.com/lMamacl/Rejoltance)
jako zewnętrzny submoduł Vaultie w `labs/projects/Rejoltance`, aby projekt był
dostępny obok pozostałych projektów laboratoryjnych bez kopiowania jego źródeł.

## Użytkownicy docelowi

- właściciel projektu rozwijający Rejoltance,
- agenci i ćwiczenia Vaultie analizujący projekt,
- osoby odtwarzające środowisko Vaultie przez `git clone --recurse-submodules`.

## Poza zakresem

- implementacja funkcji produktu,
- migracja lub przepisywanie historii repozytorium,
- tworzenie plików projektu w pustym repozytorium zdalnym,
- wybór finalnego stosu technologicznego bez źródeł i manifestów do weryfikacji.

## Wymagania

### Funkcjonalne

1. Submoduł wskazuje `https://github.com/lMamacl/Rejoltance.git`.
2. Ścieżka lokalna to `labs/projects/Rejoltance`.
3. Wersja submodułu jest przypięta do konkretnego commita, zgodnie ze standardem
   Git submodule.

### Niefunkcjonalne

- checkout głównego repozytorium nie kopiuje źródeł do historii Vaultie;
- konfiguracja pozostaje zgodna z istniejącym `.gitmodules`;
- bootstrap nie zmienia niezwiązanych lokalnych modyfikacji.

## Stan i obecny stack

Submoduł śledzi gałąź `develop` z `origin`, przypiętą obecnie do commita
`04c3dee`. README, manifesty, testy, instrukcje agentów i licencja nie są
jeszcze dostępne do audytu.

Planowany kierunek opisany w istniejących notatkach Vaultie dotyczy gry karcianej
oraz potencjalnego reworku C#/.NET + React/SignalR, ale nie jest to potwierdzony
stan repozytorium Rejoltance i nie powinien być traktowany jako aktualny stack.

## Ograniczenia i ryzyka

- audyt uruchomienia i testów wymaga osobnego kroku po bootstrapie;
- przyszły commit z plikami może wymagać osobnego audytu oraz aktualizacji charteru;
- nazwa ścieżki zachowuje branding repozytorium (`Rejoltance`), podczas gdy
  istniejące projekty mogą używać nazw technicznych lub zespołowych.

## Notatki architektoniczne

Vaultie pozostaje nadrzędnym repozytorium organizacyjnym. Rejoltance zachowuje
własny Git, historię, instrukcje i cykl życia; Vaultie przechowuje wyłącznie
gitlink oraz wpis w `.gitmodules`. Integracja kodu lub wspólne narzędzia powinny
powstać dopiero po osobnym planie implementacyjnym.

## Kryteria akceptacji

- `git submodule status` pokazuje `labs/projects/Rejoltance` przypięty do
  `04c3dee` na gałęzi `develop`;
- `.gitmodules` zawiera właściwą ścieżkę, URL i `branch = develop`;
- `git diff --check` nie zgłasza błędów dla zmian bootstrapu;
- istniejące modyfikacje robocze pozostają nietknięte;
- po pojawieniu się źródeł można wykonać osobny audyt README, stacku i testów.

## Pierwsze kamienie milowe

1. Dodać submoduł i śledzić gałąź `develop` z `origin`.
2. Po pierwszym commitcie zawierającym źródła wykonać audyt repozytorium.
3. Zatwierdzić osobny plan implementacji lub nauki dopiero na podstawie audytu.

## Źródła

- [Repozytorium Rejoltance](https://github.com/lMamacl/Rejoltance)
- [Raport modernizacji Rejoltance](../_agent_bus/reports/2026-10-17-research-rejoltance-modernization.md)
- [Brainstorm reworku Rejoltance](../../90_Meta/project-kickoff-kit/brainstorm-cardgame-rejoltance-rework.md)
