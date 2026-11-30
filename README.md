# Passa paraula de Nadal i Cap d’Any

Joc de passa paraula (rosco de 15 lletres) sobre tradicions laiques de Nadal i Cap d’Any a Catalunya. Pensat per a educació especial i adolescents: respostes d’opció múltiple, lletra gran, sense temps i amb lectura en veu alta.

És una sola pàgina HTML (`index.html`), sense dependències ni instal·lació. Només carrega la tipografia Atkinson Hyperlegible de Google Fonts, i si no es pot carregar fa servir la del sistema.

## Com publicar-lo amb GitHub Pages

1. Crea un repositori nou a GitHub (per exemple, `passa-paraula-nadal`).
2. Puja `index.html` i `README.md` a l’arrel del repositori.
3. Ves a **Settings → Pages**.
4. A *Build and deployment*, tria **Deploy from a branch**, la branca `main` i la carpeta `/ (root)`.
5. Desa. Al cap d’un minut el joc estarà a `https://EL-TEU-USUARI.github.io/passa-paraula-nadal/`.

## Com canviar les paraules

A `index.html`, dins de `<script>`, hi ha la llista `Q`. Cada línia és una paraula:

```js
{l:"A",w:"Avet",e:"🎄",d:"Arbre que decorem a casa amb boles i llums."},
```

- `l`: lletra
- `w`: resposta correcta
- `e`: emoji de suport visual
- `d`: pista

Si afegeixes o treus paraules, el rosco s’adapta sol.
