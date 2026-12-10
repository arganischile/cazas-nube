# Caza FR · 2026-12-10 (mañana) · C operadores

Sesión FR, nube, desatendida. Jueves → modo C (operadores FR con re-medición vencida ~12-10 + agenda del hub).
Cohorte = ads creados hace 7+ días (creados < 2026-12-03 09:40 UTC) y activos hoy en FR. `limit: 50` = piso. Evidencia: solo API; snapshots y embudos no verificados desde la nube. Mediciones de 15 page_ids hechas por 2 subagentes de solo lectura; 3 (Pretty Little Teacher, FocusDaily, La fée du budget) en el hilo principal.

## Mediciones (page_ids + countries FR, ACTIVE)

| Operador | page_id | Cohorte / activos | Notas |
|---|---|---|---|
| Pretty Little Teacher | 398932843295914 | 21/50 piso (est. 103) | 30 ads <7 d (tandas 12-04, 12-06: promos, «29 livrets de lecture alphabet»); ya con tarjeta |
| FocusDaily | 568832922984924 | 48/50 piso (est. 53) | 2 nuevos «budget 2027» (12-08/09); ya con tarjeta |
| La fée du budget | 387445394447918 | 0/0 | ALL est. 99, último ad 11-27: apagó |
| Car Station | 1124004904129860 | 0/11 | todo creado hoy: «13 manuels + 5 outils» 6, reconversión boîte auto 5; USD |
| Make you Happy | 822298371243648 | 13/19 | budget 6/6, Notion 3/7 (tarjeta 12-03), carnet de Noël gratis 3/3, menús 1/3; 8 fechas; EUR |
| Camille Laurent | 1407481519105013 | 50/50 piso (est. 51) | anatomie 24/24, histoires 16/16, Jésus 10/10; fechas 10-30, 11-14, 11-16; sin ad nuevo en 24 d |
| Maju | 115691698168233 | 0/0 | ALL est. 569, último ad 12-05 («365 activités contre les écrans», «Il va vous réclamer la Bible») |
| Fenix Library | 1455853117614278 | 0/50 piso (est. 390) | Rekordbox/CDJ 0/40, titre pro ITS 0/10, todo 12-08→12-10; muestra = los más nuevos |
| Mission parent | 994644443736564 | 8/21 | 13 ads navideños 12-04→12-09 («Livré avant Noël jusqu'au 21/12» → ¿físico?) |
| Bianca | 1246199001909377 | 16/32 | 11 SKU, ninguno ≥ 10 (Fusion 360 4/6, cartes électroniques 3/5); BRL |
| SkillNova | 1447903168404900 | 10/10 | una sola tanda 11-16 (falla ≥ 3 fechas: posible zombi); MXN; ya con tarjeta |
| Mesa Ligera | 1219245414615500 | 0/3 | re-lanzó 12-05→12-08 |
| Kaito Vale | 1141489242390653 | 14/14 | bajó de 32; títulos vacíos; último ad 11-11 (29 d) |
| Cartes de Fluidité | 1212359138623437 | 11/50 piso | 39 ads nuevos 12-06, mismo SKU; USD; ya con tarjeta |
| Báu do Terapeuta | 881414335064174 | 3/12 | tandas 12-09/10; ya con tarjeta |
| Terapeuta Moderno | 823906397475981 | 6/8 | EMDR 4/6; ya con tarjeta |
| PsiOS | 111707335304926 | 10/37 | mind maps EN 6/6, Lacan ES 4/11, Mappe mentali IT 0/14 (nuevo), Lacan BR 0/4, trauma ES 0/2 |
| The Pencil Method | 1176022415596444 | 0/50 piso (est. 288) | todo 12-05→12-09 |
| Agenda Calistenia · `Kaito Nakamura` FR | — | 0 | único resultado GalaxyCon (ruido) |

## Shortlist

Vacía. Ningún SKU nuevo llega a 10 con 7+ d; los page_ids ≥ 10 ya tienen tarjeta en la bandeja (Camille Laurent, FocusDaily, Pretty Little Teacher, Bianca, Make you Happy, SkillNova, Cartes de Fluidité) o no tienen oferta identificable (Kaito Vale) o solo suman por SKUs separados < 10 (PsiOS).

## Veredicto provisorio

0 tarjetas. Señales en la bandeja.

## Cobertura

- 17 operadores FR con re-medición ~12-10 (o vencida sin medir) + agenda Calistenia FR. Pflegelernzettel (12-19) fuera de la semana.
- Decisiones por default: cohorte por `ad_creation_time`; agenda Calistenia no re-fechada por FR (es de BR, se anota solo el 0 de FR).

## Lo que no se pudo verificar

- Embudos y precios (la API no trae URL). Oferta de Kaito Vale. Si Mission parent es físico.
