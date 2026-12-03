# Caza FR · 2026-12-03 tarde · modo B perforar · `guides-illustres-examens-metiers-fr`

Sesión FR en la nube, desatendida. Hora de corte: 2026-12-03 ~18:41 America/Santiago (epoch 1796334088). Cohorte 7+ = ad creado ≤ 1795729288 (2026-11-26 21:41 UTC) y activo hoy. Evidencia: solo API (`ads_library_search`, `countries: ["FR"]`, ACTIVE salvo indicación). Snapshots y embudos no verificados desde la nube.

## Elección del nodo

Jueves tarde → B perforar sobre el `virgen` FR más viejo sin tocar en 7 días. `guides-illustres-examens-metiers-fr` (cobertura del nodo sin cambios desde la huella del 11-24; Fenix Library solo se re-midió como operador en el modo C, con `limit 50` que trae los ads más nuevos). La sesión EU perforó hoy un nodo distinto (`examenes-ilustrados-digital-megy-us`, mercado US); no se repite.

## Keywords nativas corridas (7 + 1 ALL)

| Keyword | Est. | Qué trajo |
|---|---|---|
| `CAP AEPE fiches` | 1 | Destination : petite enfance réussie (1 ad, EUR, hoy) |
| `habilitation électrique fiches` | 16 | Magistium (p. 201532649717913) 16 ads, todos de hoy (12-03), MXN: «Le kit de l'électricien en 3 guides», NF C 15-100 «en dessins» → lanzamiento 0/16; Studio Facile 1 (11-17) |
| `fiches révision examen PDF` | 19 | Ormeane (examen civique, hoy), La psychopathologie en fiches (ARS, 6 ads de hoy), Diane AI (app), Mesa Ligera 2, **Fenix Library 5 ads de 9-11 d**, SchoolMouv |
| `examen civique` | 184 | ola «examen civique obligatoire 2026-2027»: France Examen Civique (p. 898860949978907, AED) ~40 ads 11-30/12-01 (≤ 3,4 d); Objectif Nationalité (p. 1472107892650541) 4/4 con 7+ d («Kit Naturalisation 2027 · 14,90 €», tanda única 11-25); Accès Nationalité = centro presencial Aubervilliers + formaciones CPF (servicio); Cap Étapes, Ormeane, TSA FiiC, MYSTORY (servicios/formación) |
| `guide illustré examen` | 4 | Digital Guides 1, Maple Nook 3 (11-21, USD) |
| `permis bateau fiches` | 0 | → `permis bateau` ALL: 12.094 est., barcos sin permiso, escuelas náuticas, short-dramas |
| `concours aide-soignant fiches` | 0 | — |
| `QCM examen pdf` | 43 | FemBooks, Study Pages Co. (examen VTC, contrôleur finances publiques), Diane AI, Mesa Ligera, **Fenix Library ×24**, **Étudefacile** («Le froid et la clim, en dessins», ≈ 27 d), Memmo Learn, LearnyZen |

## Conteos por page_id (FR)

| Página | page_id | cohorte 7+ / activos | Fechas | Notas |
|---|---|---|---|---|
| **Fenix Library** | 1455853117614278 | **≥ 25 / ~110** (piso; la API devuelve los 50 más nuevos, los viejos se alcanzaron con `page_ids` + términos `en schémas`, `dessins`, `CATS`, `QCM examen pdf`) | 7+: 11-22 ×6 (radioamateur ANFR, loi d'Ohm), 11-23 ×10 (CATS ×6, CRR ×4), 11-24 ×7 (radioamateur, technicien son), 11-26 ×2 (vidéaste); más tandas 11-27, 11-29, 11-30, 12-01, 12-02, 12-03 | USD; guías ilustradas de 50-59 páginas por examen/oficio («57 pages», «guide + 2 bonus», «feuilletez quelques pages»): radioamateur, CRR, CATS, QualiPAC, technicien son, DJ, vidéaste, titre FPA, onglerie/CAP esthétique, odontologie, physique, plaies/escarres, diagnostiqueur immobilier. Más viejo ≈ 11,3 d. Vivo (ads de hoy). En IT/PT/BR/RO: est. 226 activos, todos de 12-02/03 (latino, immunologia, agente immobiliare, som e mistura) → está abriendo mercados |
| **Étudefacile** | 1299578486577349 | **30 / 30** (total, no piso) | 11 fechas: 10-18, 10-20, 11-06 ×2, 11-09, 11-13, 11-14, 11-15, 11-17, 11-18, 11-21 ×13, 11-25 | USD; «X expliqué en dessins» multi-tema (ECG + 2 livres offerts, hormones, œil, carrelage, électricité, froid/clim, chariot élévateur, solfège, Bourse, maths CP-CM2, Bible, latin, ambulancier, hygiène alimentaire, pain, physique illustrée) + «Regardez les pages avant de le télécharger». Más viejo ≈ 46,8 d. Flag: sin ad nuevo desde 11-25 (8 d) |
| FemBooks | 1428908536975654 | 0 / 43 | 11-28 (5 ads, ≈ 4,9 d), 12-02, 12-03 | USD; mismo molde («CNOV · 59 pages», «Gestionnaire de paie · 60 pages + 2 cahiers», ORL, éducatrice canine); cruzan 7 d el 12-05 |
| Study Pages Co. | 1385043808036718 | 1 / 9 | 11-21, 11-30, 12-01, 12-02 | USD; examen VTC, contrôleur des finances publiques |
| Magistium | 201532649717913 | 0 / 16 | todo 12-03 | MXN; kit électricien en 3 guides en dessins; lanzamiento |
| Objectif Nationalité | 1472107892650541 | 4 / 4 | 11-25 (tanda única) | EUR; «Kit Naturalisation 2027 · 14,90 €» |
| Mesa Ligera | 1219245414615500 | 1 / 4 | 11-20, 11-30, 12-01, 12-02 | EUR; psychiatrie 210 fiches, 300 cartes mentales anglais |
| Accès Nationalité | 528399720365191 | 0 / 39 | 11-27, 11-30, 12-03 | servicio presencial + formaciones CPF: no es infoproducto |

## Gate

- Fenix Library y Étudefacile: páginas de marca genérica, sin persona; producto digital (guía ilustrada descargable, «feuilletez avant de télécharger»); no excluido; no está en `descartados.md` ni tiene ficha. Embudo: la API no trae URL; WebSearch no encontró landing → no verificado desde la nube.
- Mismo molde y probablemente la misma red (Fenix, Étudefacile, FemBooks, Study Pages, Studio Facile, Magistium: títulos «en dessins», «XX pages», «feuilletez»). Van juntos en **una** tarjeta (una tarjeta = una oferta).
- Objectif Nationalité: 4 < 10 → señal. Ola examen civique → nodo nuevo.

## Resultado

1 tarjeta (Fenix Library ≥ 25/~110 + Étudefacile 30/30, guías ilustradas «en dessins» por examen/oficio). Señales: ola examen civique, FemBooks, Magistium, expansión de Fenix a IT/PT/BR/RO.

## Trampas nuevas

- `page_ids` + `limit 50` en una página que lanza decenas de SKUs por día devuelve solo lo más nuevo: Fenix dio «0/50 piso» en 4 mediciones y hoy tiene ≥ 25 ads con 7+ d. Para fábricas multi-SKU, contar con `page_ids` + un término recurrente del título (`en schémas`, `dessins`, `pages`, nombre del examen).
- `permis bateau` (ALL) = barcos sin permiso, escuelas náuticas y short-dramas; `concours aide-soignant fiches` y `permis bateau fiches` = 0; `CAP AEPE fiches` = 1.

## Cobertura

Nodo `guides-illustres-examens-metiers-fr`: 7 keywords nativas FR + 1 ALL + 13 conteos por page_id (Fenix ×6 con términos, Étudefacile, FemBooks, Study Pages, Magistium, Objectif Nationalité, Mesa Ligera, Accès Nationalité) + Fenix en IT/PT/BR/RO. Subnichos mirados: electricidad, náutica/radio, petite enfance, sanitario, VTC/finanzas públicas, naturalización. Queda `superficial`: faltan CACES, code de la route, BAFA, concours fonction publique con estas nativas y medir Étudefacile en IT/PT/BR/RO.
