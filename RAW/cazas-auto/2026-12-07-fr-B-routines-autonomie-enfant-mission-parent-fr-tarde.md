# Caza FR · 2026-12-07 tarde · B perforar · routines-autonomie-enfant-mission-parent-fr

- Sesión: FR (nube), corrida de la tarde (lunes → B perforar sobre el virgen FR más viejo sin perforar; apareció 11-26 por operadores).
- Hora de corte: 2026-12-07 ~21:40 UTC (18:40 America/Santiago). Cohorte = ads ACTIVE con `ad_delivery_start_time` ≤ hoy − 7 d.
- Evidencia: solo API (`ads_library_search`). Sin navegador; `WebFetch` a `dodolespetits.fr` falló (host fuera de la red permitida de la sesión). Embudos no verificados.

## Keywords corridas (FR, nativas)

| Keyword | Estado | Est. | Qué trajo |
|---|---|---|---|
| `tableau de routines enfant` | ACTIVE | 7 | Elyvel (app, 0/5, 12-03), Daron Création (físico), littlestory (físico) |
| `routines imprimables enfants` | ACTIVE | 0 | — |
| `charge mentale maman` | ACTIVE | 144 | ruido (novelas «Continuer la lecture», suplementos); Cristina Maman Organisée (batch cooking = recetario, excluido; 0/8), Wondermomdigital 0/4 |
| `parentalité positive outils` | ACTIVE | 2 | Centre Pierre Janet (formación), Epanouissement parents-ados (1) |
| `planning familial imprimable` | ACTIVE | 0 | — |
| `crises de colère enfant guide` | ACTIVE | 2 | Amayette |
| `autonomie enfant` | ACTIVE | 1201 | ruido (retail, crèches, Fnac); Easy Learning (BRL, desarrollo infantil, de hoy) |
| `cartes émotions enfants` | ACTIVE | 31 | Sofía Ramírez, Météo du Cœur, Claire Morel, Therapy Toolkit, Amayette, Belle Plume |
| `pictogrammes routine` | ALL | 56 | Mission parent (histórico), Pictoly (app CAD), Les petits pas éducatifs, RitmoKids |
| `sommeil bébé méthode` | ACTIVE | 49 | **Dodo Les Petits**, nuitsdouces_ (Plan 14 Nuits 19 €, de hoy), Camille Rozé (persona), Unbroken Rest (adulto) |
| `écrans enfants guide parents` | ACTIVE | 9 | Estante dos Pequenos (kit de routines à imprimer, BRL), Bulle d'équilibre (lead magnet) |
| `activités Montessori à imprimer` | ACTIVE | 4 | Routine Enchantée Pour Les Enfants |
| `sonno neonato metodo` (IT, cruce) | ACTIVE | 12 | Genitore Informato «Sonno Felice a €39» (2 ads, 11-16), Gabriella Dellisanti (consultora, persona) |

## Conteos por page_id (FR, ACTIVE)

| Página | page_id | cohorte 7+ / activos | Fechas | Nota |
|---|---|---|---|---|
| Mission parent | 994644443736564 | 8/18 | 10-22 (5), 11-17 (3), 12-04 (10) | bajó de 20/28 (11-26); la tanda de 10 del 12-04 cruza 7 d ~12-11. «Pour commencer : juste une imprimante» → printable. No pasa hoy |
| **Dodo Les Petits** | 101484365913666 | **12/23** | 10-07, 10-18 (3), 10-21 (2), 10-26, 11-12 (4), 11-23, 12-03, 12-04 (10) | «Les 6 étapes du sommeil serein»; más viejo ≈ 61 d; 8 fechas; operador vivo. EUR. **Tarjeta** |
| Sofía Ramírez | 221534091045377 | 0/50 piso (57 est.) | 12-01 (~34, 6,7 d), 12-05 (~16) | «Enseigner aux enfants des compétences utiles pour la vraie vie», USD; la tanda grande cruza 7 d el 12-08. Nombre de persona → juzgar marca personal en la PC |
| Météo du Cœur | 1474166105789300 | 0/6 | 12-05 | «pack complet 124 pages 39 €», émotions 10 min/día |
| Amayette | 675269495664667 | 6/6 | 11-19 (5), 11-30 | programme émotions 3-8 ans |
| Belle Plume | 1521932121003975 | 6/6 | 11-14, 11-19 | 40 séquences d'images CP-CM2, 30 structures récit (USD) |
| Routine Enchantée Pour Les Enfants | 410378342169837 | 0/4 | 12-03 | USD |
| Estante dos Pequenos | 1347120708490458 | 0/3 | 12-06 | BRL, «kit de routines à imprimer» (operador BR) |
| Cristina Maman Organisée | 886145184574102 | 0/8 | 12-01, 12-04 | batch cooking → recetario (excluido), se ignora |
| Wondermomdigital | 1449689748221500 | 0/4 | 12-06 | — |
| nuitsdouces_ | 388182627702925 | 0/4 | 12-07 | Plan 14 Nuits 19 € (USD), lanzamiento de hoy |
| Dodo Les Petits (multi-país BE/CH/CA/IT/BR/PT/RO) | 101484365913666 | 22 activos | = los de FR | la API no discrimina país; no hay evidencia de que corra fuera de la francofonía |

## Gate de Dodo Les Petits

- Marca personal: página genérica (no nombre de persona), sin cara visible en los títulos. Snapshot no verificado.
- Formato: «6 étapes vers un sommeil serein», «Toc toc : regarde ce qu'il y a dedans» → método/guía (probable PDF o mini-curso). Puede ser consultoría: **verificar en la PC**.
- Excluidos: no. Descartados: no. Ficha en wiki: no.
- Hueco destino: en IT solo Genitore Informato (2 ads, 39 €) y consultoras con cara; BR/PT/RO sin medir.

## Cobertura

- 12 keywords nativas FR (1 con ALL) + 1 cruce IT + 11 conteos por page_id.
- El subnicho «routines imprimables» da 0 o apps/físicos; el dinero del nodo está en sueño infantil y emociones.
- Nodo queda `superficial` (barrido con 12 keywords, Mission parent no pasa hoy). Nodo nuevo: `sommeil-bebe-6-etapes-dodo-les-petits-fr` (virgen).
- Decisiones del método tomadas sin preguntar: «Toc toc… dedans» leído como producto digital con contenido para mostrar; se dio tarjeta con embudo no verificado (como la del morning C, criterio NUBE §4).
