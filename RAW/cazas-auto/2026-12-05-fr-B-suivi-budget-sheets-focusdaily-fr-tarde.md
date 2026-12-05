# Caza FR · 2026-12-05 (tarde) · modo B perforar · `suivi-budget-sheets-focusdaily-fr`

- Sesión: FR (nube, desatendida). Corrida de la tarde (18:40 America/Santiago, sábado). Mercado `countries: ["FR"]`, más cruces IT/PT/BR/RO.
- Nodo: es el virgen FR más viejo que nunca se perforó. Como nodo, su último toque fue el 11-25; el 12-03 FocusDaily solo se re-midió como operador en el modo C.
- Evidencia: solo API (`ads_library_search`). Los ads no traen URL en el copy, así que no hubo WebFetch y no se abrió ningún snapshot ni landing.
- Barrido: 2 subagentes de solo lectura + 3 llamadas propias.

## Shortlist
Nadie pasa la vara (10+ ads en francés con 7+ días, de un solo page_id, con gate).

| Página | page_id | País | 7+ d / activos | Est. | Fechas | Moneda | Oferta | Lectura |
|---|---|---|---|---|---|---|---|---|
| FocusDaily | 568832922984924 | FR | **50 / 50 piso** | 54 | ≥ 14 fechas, 2025-10-17 → 2026-11-11 | EUR | «Suivi du Budget Mensuel & Annuel» (Excel + Google Sheets) | Sigue fuerte. Ya tiene tarjeta del 11-25, así que va como señal. Ninguno de los 50 visibles es de los últimos 24 d (los 12 nuevos del 12-03 no aparecen entre los listados). El ad más nuevo tiene 24 d, así que el operador sigue vivo |
| FocusDaily | 568832922984924 | IT / PT / BR / RO | 0 / 0 | 0 | — | — | — | Hueco total fuera de FR, confirmado otra vez |
| Dragon Fire Method | 163589696835008 | FR | 35/50 en total (est. 59), pero solo **2 en francés, ambos ≤ 5 d** | 59 | 23 fechas, 10-04 → 12-03 | EUR | Packs B2B de plantillas Word/Excel: «300 modèles financiers», IT management, consultorio dental, «1012 security templates», SOPs, NIST | La cohorte es de creativos en inglés, así que no cuenta para FR. Es un catálogo B2B en inglés que entra a FR con 2 ads del 11-30/12-01. Re-medir ~12-10 |
| Simple Budget (Excel) | 233823119815880 | IT | 14 / 15 | 15 | 10 fechas, 2025-03-05 → 2026-12-05 | EUR | Excel de presupuesto en italiano («Tieni i conti in ordine in pochi clic») | Fuera de mercado (IT). Pasaría el número, pero los ads son viejos y sueltos (≈ 4 nuevos desde 11-14). Es competencia nativa IT del molde FocusDaily, así que IT ya no es hueco virgen |
| Ressources Prêtes | 1321209951083263 | FR | 0 / 17 | 17 | 12-03 → 12-04 | MXN | Kit de contabilidad para estudiantes y juniors (ejercicios corregidos, CA3, balance, nóminas, «Premier jour en cabinet») + fichas PMS/HACCP para restaurantes | Lanzamiento de un operador MX. Re-medir ~12-11 |
| Torna | 1415059461698061 | FR (+IT 1) | 0 / 11 | 11 | 12-03 → 12-05 | USD | Budget tracker («Combien il reste jusqu'à la paie», «factures déjà déduites») | Lanzamiento. No se sabe si es app o planilla |
| Budget Clair | 1497071863487465 | FR | 0 / 4 | 4 | 12-05 | BRL | Plantilla de presupuesto a 14,90 €, pago único, garantía | Operador BR que testea FR |
| Educa Nova | 807093765827954 | IT | 0 / 6 | 6 | 12-04 → 12-05 | USD | «Il foglio Excel che fa i conti da solo» | Lanzamiento IT |
| Adrianne Mariet Julie | 1469318912928349 | BR | 0 / 35 | 35 | 11-29 → 12-05 | USD | Todos los títulos dicen solo «Continuar» | Probable RSOC, descartar como ruido |
| Objectif Epargne · Excel & Google Sheet · Xltemplate · Pulse Stream · Mon Agenda Budget · Compound Era (RO) | varios | — | 0 activos | — | — | — | Plantillas | Cementerio: solo aparecen con ALL |

## Veredicto provisorio
- Observar. El molde «plantilla de presupuesto Excel/Sheets» en FR lo sostiene un solo operador sólido (FocusDaily), más Make you Happy con multi-SKU. La ola nueva (Torna, Budget Clair, Educa Nova IT, Ressources Prêtes) tiene ≤ 3 d.
- Par fuente → destino: FocusDaily FR → PT/BR/RO sigue con hueco (0 ads). En IT ya hay competencia nativa: Simple Budget 14/15 y Educa Nova en test.

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| (page_id FocusDaily) | FR | 54 | — | 50/50 piso |
| `modèle Excel` | FR | 36 | — | PYM Automotive, Ressources Prêtes (MXN), Bookmark Bay, Dragon Fire Method, SaaS (Dougs, Gryzzly, Ekklo); ruido |
| `tableau Excel budget` | FR | 34 | — | FocusDaily 17, Make you Happy 4, Torna 5, Budget Clair 4, apps/SaaS |
| `budget étudiant` | FR | 111 | — | ruido: bancos, estufas, RSOC, Soliguide (ONG) |
| `fichier Excel dépenses` | FR | 22 | — | FocusDaily 13, Budget Clair 3, cursos de Excel |
| `suivi épargne tableur` | FR | 0 | 782 | broad match; Objectif Epargne ~33 inactivos (oct.), Mon Budget Serein (12,90 €, BRL) |
| `plan remboursement dettes` | FR | 3 | — | servicio y manifestation |
| `budget mariage Excel` | FR | 33 | — | ~90 % app de ficción NovelTime |
| `modèle Google Sheets` | FR | 6 | — | Bookmark Bay, SaaS |
| `suivi patrimoine Excel` | FR | 9 | — | Utopia Consulting (servicio) |
| `simulateur investissement Excel` | FR | 0 | 21 | lead magnets inmobiliarios, apps, CGP |
| `planner budget imprimable` | FR | 0 | 14 | Mon Agenda Budget (Etsy, inactivo), cosytemplates, na.familytools |
| `facturation auto-entrepreneur Excel` | FR | 0 | 23 | software de facturación; Melisa López «Kit Comptable 2027» 1 ad (clon del molde Boissieu) |
| `gestion locative Excel` | FR | 11 | — | SaaS (BailFacile…) |
| `trésorerie Excel modèle` | FR | 5 | — | Dragon Fire 2, consultoría |
| `planning Excel modèle` | FR | 0 | 53 | vendedores de plantillas inactivos, lead magnets de HR-SaaS, RSOC |
| `devis artisan Excel` | FR | 13 | — | SaaS de construcción |
| `modèles financiers Excel` | FR | 3 | — | Dragon Fire 2, Nova Digi 1 |
| (page_id Dragon Fire + `modèles`) | FR | 2 | — | solo 2 creativos FR, ≤ 5 d |
| `foglio Excel budget` | IT | 22 | — | Simple Budget 11, Educa Nova 3, Torna 1 |
| `budget familiare Excel` | IT | 4 | — | Educa Nova 3, SimpleBudget 1 |
| `planilha orçamento familiar` | PT | 0 | 52 | short dramas; Habittus Planilhas 1 (BRL) |
| `planilha financeira pessoal` | BR | 323 | — | Meu Assessor (app WA), RSOC «Continuar», marcas personales |
| `buget personal Excel` | RO | 0 | 11 | Compound Era (inactivo), SaaS |
| `planificator buget` | RO | 1 | — | ArtDeko Creator 1 («Planificator de Buget 2027 · 49 lei») |

- Subnichos mirados:
  - Avatar: estudiante, pareja/boda, familia, autónomo, propietario, artesano.
  - Problema: deudas, ahorro, patrimonio, inversión, tesorería.
  - Formato: Excel, Google Sheets, planner imprimible, packs de modelos.
- Total: 18 keywords FR (5 con ALL), 7 de cruce IT/PT/BR/RO, ~16 conteos por page_id.

Trampas nuevas:
- `budget étudiant` trae bancos, estufas y RSOC.
- `budget mariage Excel` es casi todo la app de ficción NovelTime.
- `suivi épargne tableur` en ALL hace broad match (782 ads).
- `gestion locative Excel`, `devis artisan Excel`, `facturation auto-entrepreneur Excel` y `suivi patrimoine Excel` traen SaaS y servicios.
- `planilha orçamento familiar` (PT) trae short dramas.
- `planilha financeira pessoal` (BR) trae la app Meu Assessor y RSOC «Continuar».
- Los vendedores de plantillas no ponen «Excel» en el copy: rinde más el conteo por page_id.

Nodos nuevos propuestos: ninguno. Torna, Budget Clair, Educa Nova y Ressources Prêtes quedan para re-medir ~12-11.

## Lo que no se pudo verificar
- Precio y checkout de FocusDaily: los ads no traen URL y no hay navegador.
- Si Torna es app o planilla.
- Contenido de los packs de Dragon Fire.
