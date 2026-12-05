# Caza automática — FR · B perforar · fiches-tcc-neurokit-clinico-fr — 2026-12-05

Corrida de la mañana (sábado → B perforar). Nodo: `fiches-tcc-neurokit-clinico-fr`, el virgen FR más viejo sin perforar (sin toque desde 11-25).
Evidencia: solo API (`ads_library_search`). La API no trae la URL de la landing, así que no se pudo hacer WebFetch: embudo no verificado desde la nube.
Ahora = 2026-12-05 06:40 America/Santiago (epoch 1796463674). Cohorte 7+ d = ad_delivery_start_time < 1795858874 (2026-11-28).
Dos subagentes de solo lectura barrieron los subnichos A-C y D-F en paralelo; el recuento de NeuroKit y la verificación de No Insomnia Lab se hicieron en el hilo principal.

## Shortlist

### 1. No Insomnia Lab — programa de sueño (¿TCC-I?) «Commencez à mieux dormir» → TARJETA
- page_id 227982697069034 · Ads Library FR: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=FR&view_all_page_id=227982697069034&search_type=page&media_type=all
- FR: 119 activos est. (93 «Commencez à mieux dormir» en francés + 26 «Start Sleeping Better» en inglés). Se vieron 76: **41 con 7+ d (25 FR + 16 EN)**. Quedan 43 FR sin ver, más viejos que los vistos, así que la cohorte francesa es un **piso de 25** (probable ≥ 60).
- 8 fechas de creación (10-26, 11-18, 11-20, 11-23, 11-27, 12-01, 12-03, 12-04): escalonado, operador vivo. El ad más viejo visto tiene ≈ 40 d.
- USD. Página genérica, sin persona → no es marca personal (cara no verificada).
- Ya está en todos los destinos: IT 134 activos est. (EN + «Empieza a dormir mejor»), BR+PT+RO 86 est. («Comece a dormir melhor»).
- Pistas de formato: 4 ads matchean `application` y 26 `TCC` dentro de la página (el matcher es laxo). Es probable que sea una **app o programa por suscripción con quiz** (molde de las redes de apps de salud, como Muscle Booster), no un PDF. **Hay que verificarlo en la PC.**
- Snapshots: https://www.facebook.com/ads/library/?id=2196754434213075 · https://www.facebook.com/ads/library/?id=1785491629408199 · https://www.facebook.com/ads/library/?id=2096811641039207
- Score 1/4 provisorio: duplicación ×93 y escalonamiento ✓; formato, precio y embudo sin ver; sin hueco de destino (ya corre en IT/PT/BR/RO).

### Re-mediciones (señales, sin tarjeta nueva)
- **NeuroKit Clínico** (883009701566343): FR 29/45 (era 30/31 el 11-25). SKU nuevo «72 fiches pour la conduite de la cure» (psicoanálisis) 11/11, tanda del 11-26. Deuil 11-15 ×11 (vivos) + tanda de deuil de hoy ×10. Tanda nueva «X : quelle technique utiliser ?» ×6 (de hoy; culpabilité, estime de soi, insomnie, panique). 90 fiches TCC ×6 (10-23, ≈ 42 d). 6 programmes ×1. En IT 29 est. y en PT+RO+BR 32 est., **todo con creativos en francés**: el hueco de idioma nativo sigue abierto. Ya tiene tarjeta del 11-25.
- **Therapy Toolkit** (102506312071455): 50/50 piso (86 est.). FR 18, IT 12, EN 8, «21 Mental Reprogramming Protocols» 7+3. Ya tiene tarjeta del 11-25.
- **Sector Digital** (1122535934265327): 13/25, pero los 13 de la cohorte son creativos en **inglés** (Perinatal / Addiction Psychology Kit, USD). Los 6 en francés son del 12-02 al 12-05 («Baby blues ou dépression post-natale ?»). No cuenta como cohorte francesa; re-medir ~12-10. Mismo operador que el nodo MX `kits-psicologos-plantillas-mx`.
- **ACT Fiches** (1373564459182929): 3/3 «ACTFiches : 120 exercices d'ACT prêts à conduire», USD, tanda única del 11-26. Lanzamiento; re-medir ~12-10.
- **ProfessionalHub** (1326720760533367): 0 en cohorte de 110 vistos, 284 activos est. Catálogo «Clés en Main» (84 séances de sophrologie enfants & ados ×10, auto-hypnose, rupture, bols sonores). Todo ≥ 11-28.
- **Boîte du Thérapeute** (695207747000913): 0 en cohorte de 50 vistos (piso), 108 est. («+500 Cartes Systémiques» ×25, «Générateur de Bilan Énergétique» ×23, numérologie ×2).
- **Claire Morel** 6/30 (era 3/17); **Louis Martin** 4/4 («250 cartes mentales thérapeutiques», BRL, solo ads del 10-23, posible zombi); **Cursos digitales** 0/7 («Vos 10 semaines de groupe, déjà prêtes», de hoy); **Atlas Thérapeutique Visuel** 0/3 (UYU, de hoy).
- Apagados (ALL): **Digital Home** «90 fiches de travail TCC prêtes pour la séance» (5 ads del 11-04, 0 activos) y **Cahiers Premium** «Ce qu'on fait entre deux séances» (0 activos): clones de NeuroKit que no sobrevivieron.

## Veredicto provisorio
- Subnicho A psicoanálisis (FR): **observar**. NeuroKit es el único operador; su SKU de la cure llegó a 11/11 en 9 días.
- Subnicho B duelo (FR): **observar**. NeuroKit es el único vendedor de fichas de duelo; lo demás son servicios o formaciones.
- Subnicho C ACT/esquemas (FR): **superficial**. ACT Fiches 3/3 está en lanzamiento; de terapia de esquemas no hay infoproducto.
- Subnicho D scripts hypnose/sophrologie (FR): **superficial**. Solo ProfessionalHub, sin cohorte; el resto es marca personal o formaciones.
- Subnicho E TCC para el paciente (FR): **ENTRAR a verificar**. No Insomnia Lab (sueño, cohorte ≥ 25 FR). Si es app → pasarlo a PDF/programa de 6 semanas de TCC-I. Destino: sin hueco de idioma en IT/PT/BR/RO (el operador ya está ahí); competir por ángulo o formato.
- Subnicho F problemas concretos (TOC, insomnie, enfants): **superficial**. Ads sueltos (Esprit Académique, Sector Digital, NeuroKit); Therapy Toolkit ya tiene tarjeta.
- Par fuente → destino para NeuroKit (sigue vigente): FR → IT/PT/BR/RO, donde solo corre creativos en francés.

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| page_id NeuroKit | FR | 45 est. (29 con 7+ d) | — | ver arriba |
| page_id NeuroKit | IT | 29 est. | — | creativos FR |
| page_id NeuroKit | PT+RO+BR | 32 est. | — | creativos FR |
| `fiches TCC` | FR | 24 | — | NeuroKit, Diagnóstico Certo (códigos de caja automática, ruido), AFPRO (formación, 130 d), Brigitte Mercier (acúfenos) |
| `fiches psychanalyse` | FR | 13 | — | NeuroKit 11, Visual Study 1, Discover You 1 |
| `conduite de la cure` | FR | 21 | — | NeuroKit 11 + ruido (suplementos) |
| `Lacan fiches` | FR | 11 | — | NeuroKit 11 |
| `fiches deuil` | FR | 53 | — | NeuroKit 21, Cursos digitales 7, Claire Morel 6, Louis Martin 4, Sector Digital 3, sueltos |
| `accompagnement du deuil` | FR | 83 | — | servicios, formaciones, la app Après |
| `deuil séance` | FR | 145 | — | NeuroKit 10, Cursos digitales 7, Boîte du Thérapeute 4, Sector Digital 4, sueltos |
| `thérapie ACT fiches` | FR | 1 | — | AFPRO |
| `schémas précoces` | FR | 2 | — | Deepli (SaaS), ruido |
| `thérapie des schémas` | FR | 145 | — | ruido (coaching, hipnoterapeutas) |
| `exercices ACT` | FR | 4 | — | ACT Fiches 3, Studio Facile 1 |
| `scripts hypnose` | FR | 3 | — | Distribution DPA, marca personal |
| `protocoles sophrologie` | FR | 3 | — | marca personal, ProfessionalHub, escuela |
| `séances sophrologie prêtes` | FR | 10 | — | ProfessionalHub 10 |
| `cahier d'exercices anxiété` | FR | 10 | — | Multimalin (físico) y sueltos |
| `TCC anxiété exercices` | FR | 1 | — | Marine Dumas |
| `journal TCC` | FR | 0 | 310 | No Insomnia Lab, Digital Home (apagado), Cahiers Premium (apagado), apnea, apps |
| `fiches TOC` | FR | 6 | — | sueltos |
| `fiches insomnie TCC` | FR | 1 | — | NeuroKit |
| `outils thérapeutiques enfants` | FR | 38 | — | Therapy Toolkit 27, ABA Online (formación/libro/app), sueltos |
| `insonnia programma` | IT | 39 | — | apps (WalkFit, Muscle Booster), Unbroken Rest |

Conteos por page_id (FR salvo indicación): NeuroKit (FR/IT/PT+RO+BR), No Insomnia Lab (FR + 5 sub-búsquedas internas, IT, BR+PT+RO), Therapy Toolkit, Sector Digital, Claire Morel, ACT Fiches, Louis Martin, Cursos digitales, Atlas Thérapeutique Visuel, Boîte du Thérapeute, ProfessionalHub (3), ABA Online, Multimalin, Monique Bernard, Sofía Ramírez, Impulso Digital (1131540133375582), Digital Home (ALL), Cahiers Premium (ALL), Bien-être physique et mental (ALL).

Trampas nuevas:
- `accompagnement du deuil` y `thérapie des schémas` = servicios, formaciones y coaching.
- `cahier d'exercices anxiété` = cajas físicas (Multimalin).
- `journal TCC` da 0 en ACTIVE y 310 en ALL (apps y cuentas psy de Instagram).
- `schémas précoces` = SaaS.
- Dentro de un page_id, `search_terms` es laxo (`quiz` devolvió los 119): no sirve para clasificar la oferta.

Nodos nuevos propuestos: `programme-sommeil-no-insomnia-lab-fr` (virgen).

## Lo que no se pudo verificar
- Ningún embudo: la API no trae URL y los snapshots dan 403 desde la nube.
- No Insomnia Lab: no se sabe si es app, PDF o programa; tampoco el precio ni la cara. Quedan 43 ads FR sin ver por el tope de 50.
- Therapy Toolkit, Boîte du Thérapeute y ProfessionalHub: cohortes con piso por el tope de 50.
