# Gestionarea unei biblioteci

Proiect de proiectare a interfeței grafice pentru o aplicație desktop destinată evidenței fondului de carte și a împrumuturilor.

## Scop
Aplicația permite bibliotecarului să consulte catalogul, să caute și să filtreze cărți, să înregistreze cărți noi și să gestioneze împrumuturile și retururile.

## Funcționalități principale
- Vizualizarea catalogului de cărți
- Căutarea și filtrarea după titlu, autor și categorie
- Adăugarea unei cărți noi
- Înregistrarea împrumutului și a returului
- Gestionarea informațiilor despre cititori

## Arhitectura modulară
1. **Interfața grafică (GUI):** afișează ferestrele, formularele, butoanele și tabelele.
2. **Logica aplicației:** validează datele și gestionează operațiile asupra cărților și împrumuturilor.
3. **Stratul de date:** păstrează informațiile despre cărți, cititori și tranzacții.

## Diagrama UML
Diagrama cazurilor de utilizare este disponibilă în `diagrams/04_diagrama_UML.svg`.

## Prototip
Fișierele SVG din `prototype/` pot fi importate în Figma și editate. După import, trebuie configurate conexiunile din fila **Prototype** pentru a obține navigarea interactivă.
- `01_pagina_principala.svg`
- `02_adaugare_carte.svg`
- `03_imprumut_retur.svg`

## Structura proiectului
```text
Gestiune-Biblioteca-Desktop/
├── docs/
├── diagrams/
└── prototype/
```

## Tehnologii și instrumente
- Figma – proiectarea interfeței și prototipare
- Git – controlul versiunilor
- GitHub – găzduirea repository-ului și Pull Request
