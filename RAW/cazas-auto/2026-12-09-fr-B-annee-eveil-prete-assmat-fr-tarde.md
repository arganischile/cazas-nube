# Caza FR · 2026-12-09 (tarde) · modo B perforar · `annee-eveil-prete-assmat-fr`

Sesión FR en la nube, desatendida. Evidencia solo por API (`ads_library_search`); sin navegador, snapshots y embudos no verificados (la API no trae URL de landing, no hubo nada para WebFetch). Hoy = 2026-12-09 ~18:40 America/Santiago (epoch de referencia 1796852491).

## Elección del nodo
- Tarde → B perforar sobre el siguiente `virgen`/`superficial` FR sin toque de otra sesión en 7 días.
- El virgen FR más viejo es `devotionnel-adulte-maju-fr` (11-26), pero su eje quedó cubierto esta mañana por el B sobre su hermano `histoires-bibliques-camille-laurent-fr` (`dévotionnel femme` 0, `journal de prière`, `prières puissantes`…). Default anotado: se salta y se toma el siguiente virgen nunca perforado como nodo: `annee-eveil-prete-assmat-fr` (apareció 11-27; solo tocado en la B del padre `ressources-enseignants-pretty-little-teacher-fr`).

## Keywords corridas (FR, ACTIVE salvo indicación)
| Keyword | Est. | Qué trajo |
|---|---|---|
| `assistante maternelle activités` | 22 | L'Année d'Éveil Prête (×10), Mon Ass'Mat, Miloubo (físico), Toccata (formación «Kit de l'Assistante Maternelle»), Fepem, Tipichou |
| `activités d'éveil bébé` | 94 | ruido: «Histoires d'amour addictives» (novelas), Jollein (juguetes); L'Année d'Éveil Prête |
| `activités Montessori imprimables` | 0 → ALL 3 | Maman Apprends Moi (livret Montessori, apagado, 02-2026), Avenelle Deals |
| `projet d'accueil assistante maternelle` | 506 | ruido total (dramas doblados «L'HÉRITIER PIÉGÉ») |
| `activités 0-3 ans` | 158 | ruido de ocio; Kids Education (BRL) «Vos activités de motricité déjà préparées», Les petits curieux «livrets pédagogiques clés en main» (EUR), Curioko cuaderno físico 29,90 € |
| `activités crèche` | 91 | crèches reales (servicio), Omniyama yoga cartes (físico) |
| `nounou activités` | 13 | servicios de guarda (O2, Assadia), Miloubo |
| Cruce IT `attività asilo nido` | 20 | solo asili reales (servicio) |
| Cruce RO `activități grădiniță` | 161 | grădinițe reales; **Rachel Benneett M.** «Peste 500 de activități pentru grădiniță: azi doar 29,99 lei» (mismo molde que Maestra Elena) |

## Conteos por page_id (ACTIVE, limit 50)
| Página | page_id | País | Cohorte 7+ / activos | Fechas de creación | Más viejo | Moneda | Nota |
|---|---|---|---|---|---|---|---|
| L'Année d'Éveil Prête | 1436576162862622 | FR | **17/27** | 14 (11-12 → 12-08) | ≈ 26,7 d | USD | ya con tarjeta (11-27); sube desde 10/21; hooks PMI / agrément / «15 ans de métier» |
| L'Année Prête Maternelle | 1425721103955559 | FR | **16/25** | 13 (10-31 → 12-08) | ≈ 38,7 d | USD | hermana; «Toute votre année de maternelle prête dès lundi, dans un seul livre», classeur GS, ATSEM, PS/TPS → **tarjeta** |
| Maestra Elena | 1394028280466352 | FR | **24/35** | 4 (11-17, 11-20, 12-01, 12-04) | ≈ 22,7 d | BRL | «+500 activités pour la maternelle et toute l'année programmée, dès 5 €»; ya pasa filtro de operador vivo (≥ 3 fechas, ad de 12-04) → **tarjeta** |
| Maestra Elena | 1394028280466352 | IT (+RO/PT/BR, todo IT) | 9/21 | 11-22, 12-01, 12-04 | — | BRL | «+500 attività per la scuola dell'infanzia - oggi solo 5 €» |
| Rachel Benneett M. | 422138120985987 | RO | 5/12 | 11-20 → 12-08 | ≈ 18 d | USD | clon RO (29,99 lei) + creativos en griego |
| Mon Ass'Mat | 700230426501311 | FR | 2/22 | 10-29, 12-03 | ≈ 40,9 d | EUR | sin título; probablemente app/medio para assmats, no evaluable |
| Kids Education | 1326505117218602 | FR | 0/8 | 12-08, 12-09 | — | BRL | «Vos activités de motricité déjà préparées»: lanzamiento |

## Filtros
- **L'Année Prête Maternelle:** gate OK (página genérica, sin cara en títulos; digital «livre»/classeur; nicho no excluido). Cohorte 16/25 de un page_id, 13 fechas, operador vivo (ads 12-07/08). Embudo no verificado. No en descartados ni ficha.
- **Maestra Elena:** página con nombre de persona (operador BR que vende en FR/IT): juzgar en la PC si la cara vende; por títulos la oferta es genérica («+500 activités… dès 5 €»). 24/35, 4 fechas, ad nuevo 12-04 → pasa el filtro de zombi por API. No en descartados ni ficha.
- Excluidos: ninguno de los nichos del dueño apareció.

## Cobertura
7 keywords nativas FR (1 con ALL) + 2 cruces (IT, RO) + 7 conteos por page_id. Subnichos mirados: assmat/PMI/agrément, éveil 0-3, Montessori imprimable, crèche, nounou, maternelle (PS/GS/ATSEM). Ruido fuerte en `activités d'éveil bébé`, `projet d'accueil…`, `activités 0-3 ans` (no repetir). Sin barrer: `devotionnel-adulte-maju-fr` (Maju no re-medido).

## Resultado
2 tarjetas (L'Année Prête Maternelle 16/25; Maestra Elena 24/35). Nodo pasa a `superficial`.
