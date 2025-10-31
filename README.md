# Onlinelomake - Interaktiivinen Web-lomake

Interaktiivinen web-lomake, joka sisältää JavaScript-pohjaisen validoinnin ja reaaliaikaisen kentän tarkistuksen. Lomake käyttää HTML5-validointia ja CSS3-muotoilua luodakseen responsiivisen käyttökokemuksen.

## Teknologiat
- HTML5
- CSS3
- JavaScript
- Form validation
- Responsiivinen suunnittelu

## Ominaisuudet
- Reaaliaikainen lomakkeen validointi
- HTML5 input-tyypit
- Responsiivinen A4-muotoilu
- CSS Grid ja Flexbox
- Automaattinen päivämäärän asetus

## Asennus ja käyttö
1. Kloonaa repositorio
2. Avaa `onlinelomake.html` selaimessa
3. Tai käynnistä paikallinen web-palvelin

## Projektin rakenne
```
onlinelomake/
├── onlinelomake.html           # Pääasiallinen lomake
├── styles/
│   └── muotoilu-oplomake.css   # Lomakkeen tyylit
└── assets/
    └── op/
        └── op-koti-logo.png    # Yrityksen logo
```

## Responsiivisuus
Lomake skaalautuu automaattisesti eri näyttökokoihin:
- Desktop: 100% koko
- Tablet: 85% koko
- Mobile: 60-40% koko
- Small mobile: 35% koko

## Lomakkeen kentät
- Yhtiön tiedot
- Y-tunnus
- Päivämäärät
- Osoitetiedot
- Osakehuoneistotiedot
- Hallintamuoto

## Validointi
- Pakolliset kentät merkitty *
- HTML5 validointi
- Automaattinen focus-hallinta
- Virheiden näyttö