# Marca_Personal

Projecte per construir la marca personal d'en Salvador Rueda Pau i actualitzar `salvadorruedapau.com`.

- **Creat:** 19-12-2026, a dh01
- **Fet per:** Salvador Rueda i l'Ada

## 1. Què és la marca personal

La marca personal és **la idea que la gent té de tu quan no hi ets**: què en saben, què en recorden i per a què et vindrien a buscar. Tothom en té una, la treballi o no. La diferència és si la deixes a l'atzar (el que surti a Google, una pàgina antiga, un perfil abandonat) o si la cuides.

Treballar-la vol dir decidir tres coses i ser-hi coherent a tot arreu:

| Peça | Pregunta | Exemple per a en Salvador |
| --- | --- | --- |
| **Qui sóc** | Què faig i des d'on? | Professor d'informàtica (ASIX, especialitat en ciberseguretat) |
| **Què aporto** | Quin problema resolc, per a qui? | Material pràctic per aprendre sistemes, xarxes, programació i IA fent coses reals |
| **Com ho demostro** | On es pot veure la feina? | Projectes, tallers, repositoris, articles |

No és fer-se publicitat ni inventar-se un personatge. És **fer visible la feina que ja fas**, explicada de manera que s'entengui.

## 2. Per què és important

1. **Et busquen abans de conèixer-te.** Alumnes, famílies, companys, centres i empreses posen el teu nom a Google. El primer que surt és la teva carta de presentació, i ara mateix és una pàgina buida.
2. **Diu el que tu vols dir.** Si no expliques tu què fas, ho expliquen les restes que hi hagi per internet, o ningú.
3. **Obre portes.** Col·laboracions, formacions, xerrades, projectes Erasmus, ofertes de feina. Qui sap què fas pot pensar en tu.
4. **Dona valor a la feina feta.** Hi ha molts projectes de classe acabats (Mikrotik, DNSSEC, Moodle, WordPress, agents d'IA...). Mostrar-los els converteix en un portafoli.
5. **És exemple per als alumnes.** A ASIX els alumnes també han de tenir portafoli i perfil professional. Un professor que ho fa pot ensenyar-ho amb el seu propi cas.
6. **És un domini propi.** Un domini teu no depèn de cap xarxa social: si una plataforma tanca o canvia les normes, la web continua sent teva.

## 3. Com està ara salvadorruedapau.com

Comprovat el 19-12-2026 des de dh01:

- `http://salvadorruedapau.com` fa una redirecció 302 (d'IONOS) a un **Google Sites**: `sites.google.com/view/salvadorruedapaucom/`.
- El Google Sites té dues pàgines, **Home** i **test**, i l'única cosa que hi diu és «Salvador Rueda». És una plantilla buida.
- `https://salvadorruedapau.com` **no funciona**: el servidor d'IONOS talla la connexió TLS (`tlsv1 alert internal error`). Qui escrigui la web amb https veu un error.
- El DNS és d'IONOS (àpex i `www` → `217.160.0.136`).

Conclusió: la web actual **no ajuda gens** la marca personal i, amb https, fa mala impressió.

## 4. Pla

| Fase | Què | Estat |
| --- | --- | --- |
| 1 | Definir el missatge: qui sóc, què aporto, a qui m'adreço | 🚧 esborrany a `web/index.html` |
| 2 | Triar què es mostra: projectes, tallers, enllaços | 🚧 proposta a `web/index.html` |
| 3 | Fer la web nova (estàtica, una sola pàgina, sense dependències) | ✅ primera versió a `web/` |
| 4 | Allotjar-la, posar-hi el domini i activar https | ✅ a GitHub Pages amb salvadorruedapau.com des del 19-12-2026 |
| 5 | Coherència: mateixa foto, frase i enllaços a GitLab, LinkedIn, etc. | 💡 |
| 6 | Mantenir-la: afegir un projecte nou quan se n'acabi un | 💡 |

### Publicació

Des del 19-12-2026 la web és a GitHub Pages: https://salvadorrueda.github.io/Marca_Personal/ (repositori `salvadorrueda/Marca_Personal`). Cada push a `main` la torna a publicar amb el flux `.github/workflows/pages.yml`, que només puja la carpeta `web/`.

El 19-12-2026 hi vam apuntar el domini:

- A la configuració de Pages hi ha el domini `salvadorruedapau.com` (GitHub hi redirigeix també `www`).
- Al DNS d'IONOS, l'àpex té els quatre `A` (`185.199.108-111.153`) i els quatre `AAAA` (`2606:50c0:8000-8003::153`) de GitHub Pages, i `www` és un `CNAME` a `salvadorrueda.github.io`. Ho va canviar l'Ada amb l'API d'IONOS i la clau d'acme.sh de dh01.
- Abans, l'àpex i `www` tenien `A 217.160.0.136` i `AAAA 2001:8d8:100f:f000::200` (el redirector d'IONOS cap al Google Sites). **IONOS esborra aquests quatre registres junts** si se n'esborra un.
- El correu (`MX` d'IONOS i el `TXT` de l'SPF) i els `NS` no es van tocar.
- El certificat de Let's Encrypt el fa i el renova sol GitHub (per a l'àpex i `www`), i «Enforce HTTPS» està activat: `http` i `www` redirigeixen a `https://salvadorruedapau.com/` (comprovat el 19-12-2026).
- Per evitar que un altre compte reclami el domini (*domain takeover*), el domini es verifica al compte de GitHub amb el `TXT` `_github-pages-challenge-salvadorrueda.salvadorruedapau.com` (creat el 19-12-2026). **No s'ha d'esborrar.**

### On allotjar-la (fase 4)

| Opció | A favor | En contra |
| --- | --- | --- |
| **Continuar amb Google Sites** | Res a mantenir, s'edita des del navegador | Poc control; cal arreglar igualment l'https de l'àpex |
| **Allotjament d'IONOS** (si el contracte en té) | Ja hi és el domini | Cal mirar què inclou i activar-hi el certificat |
| **GitLab Pages / GitHub Pages** | Gratuït, https automàtic, es publica amb un `git push` | Cal canviar el DNS a IONOS |
| **Servidor de casa** (proxy de dh00 o s00) | Tot sota control, ja hi ha certificats automàtics | Depèn de la llum i la connexió de casa |

Recomanació de l'Ada: **una web estàtica a GitHub Pages o GitLab Pages**, amb el codi en un repositori. És gratis, té https sol i és un bon exemple per als alumnes.

## 5. Fitxers

```
Marca_Personal/
├── README.md        aquest document
└── web/
    ├── index.html   la web nova (una sola pàgina)
    └── estil.css    l'estil
```

Per veure-la en local:

```bash
cd projectes/Marca_Personal/web
python3 -m http.server 8000
# i obrir http://localhost:8000
```

## 6. Pendent de decidir (en Salvador)

- [x] Omplir el centre: Institut Camí de Mar de Calafell (19-12-2026).
- [ ] Si més endavant hi tornem a posar projectes i contacte (els vam treure el 19-12-2026).
- [x] On s'allotja: GitHub Pages (19-12-2026).
- [x] DNS d'IONOS apuntat a GitHub Pages (19-12-2026).
- [ ] Si la web ha de ser en català sol o també en castellà i anglès.
