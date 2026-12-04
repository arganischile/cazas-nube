# Caza FR · 2026-12-04 tarde · modo B perforar · `fiches-anatomie-musculation-fr`

Sesión FR en la nube, desatendida. Corte: 2026-12-04 ~18:41 America/Santiago (epoch 1796420489). Cohorte 7+ = ad creado ≤ 1795815689 (2026-11-27 21:41 UTC) y activo hoy. Evidencia: solo API (`ads_library_search`, `countries: ["FR"]`, ACTIVE, `limit 50`); snapshots y embudos no verificados desde la nube (la API no trae URL de landing). Dos subagentes de solo lectura barrieron las keywords en paralelo.

## Elección del nodo

Viernes tarde → B perforar sobre el `virgen` FR más viejo sin perforar y sin toque de otra sesión en 7 días. `fiches-tcc-neurokit-clinico-fr` (11-25) quedó afuera porque RO lo tocó el 11-28. Entre los de 11-26, `fiches-anatomie-musculation-fr` nunca se perforó (Camille Laurent solo se re-midió como operador FR el 11-30 y 12-03).

## Subnichos y keywords nativas (12 + 3 cruces + 1 control)

Ejes: formato (fiches anatomía), avatar (mujer/glúteos, en casa, coach), disciplina (yoga, pilates, calistenia, movilidad), objetivo (masa, nutrición).

| Keyword | País | Est. | Qué trajo |
|---|---|---|---|
| `fiches anatomie musculation` | FR | 24 | solo Camille Laurent 24/24 (tanda única 11-14) |
| `programme musculation PDF` | FR | 3 | Nutrimuscle (suplementos, app Nm Training), Guillaume Coaching |
| `programme fessiers femme` | FR | 14 | apps/quiz (Dr. Kegel, Calisthenics Challenge for Women, 28 Day Challenge), coaches locales, suplementos |
| `anatomie yoga` | FR | 36 | **Elevify** 6 ads de hoy («Anatomie Appliquée au Yoga · 4 livres bonus»); escuelas de certificación (Damalis 8/11, Get Bendy, Yoga danse), Yoganimé 1, Adapter son yoga 3 |
| `exercices pilates PDF` | FR | 1 | Marie Physiocore (marca personal, lead magnet) |
| `programme prise de masse` | FR | 96 | coaches, suplementos, comida, short-dramas; TITI Gonnaway 2/2 («Programmes dès 49 €», marca personal) |
| `exercices poids du corps` | FR | 592 | apps (Muscle Booster y su red: Mia Works Out, Military Workouts with Marcus, Mike Fitness), todo de hoy |
| `guide nutrition musculation` | FR | 2 | So Shape (sustituto de comida), mouladekech |
| `étirements fiches` | FR | 3 | Alain H. Bernard 2/2 (historia de prótesis de cadera), Rowan Sterling 0/1 |
| `programme musculation maison` | FR | 34 | **Musculation à la maison By Jo** 14 (35/35 por page_id), Mia Works Out 0/14, coaches |
| `fiches exercices musculation` | FR | 27 | Camille Laurent 24, Fernanda Ruiz 0/3 (BRL, «Des repères pour chaque exercice», 12-03: posible clon) |
| `coach sportif fiches` | FR | 5 | Canva, Les Copywriters, Camille Laurent 3 |
| `programme calisthénie` | FR | 109 | 100 % apps de hoy (Muscle Booster 21, Lessie Fitness 14, Mia Works Out 6…) |
| `mobilité exercices guide` | FR | 30 | **Lorenz Varen** 8/8 («60 Exercices pour Cyclistes»), **Leon Varnier** 5/5 («100 Exercices avec votre Cheval»), Movewithjulien 4, advertoriales |
| `100 exercices` (control) | FR | 1.298 | ruido: test de QI, Muscle Booster, Tai Chi app, inhaladores |
| `anatomia muscolazione schede` | IT | 0 (ALL 0) | — |
| `fichas anatomia musculação` | BR | 0 (ALL 0) | — |
| `fișe anatomie fitness` | RO | 0 (ALL 0) | — |

Ninguna keyword FR dio cero; las tres de cruce dieron cero también en ALL (hueco, no cementerio).

## Conteos por page_id

| Página | page_id | País | cohorte 7+ / activos | Fechas | Notas |
|---|---|---|---|---|---|
| Camille Laurent | 1407481519105013 | FR | 50/50 piso (56 est.) | 10-30, 11-14, 11-16 | USD; anatomie 24/24 (todo 11-14), histoires 16/16, Jésus 10/10; **ningún ad nuevo desde 11-16 (18 d)**; IT/PT/BR/RO 0. Ya tiene tarjeta (11-26) → señal |
| Musculation à la maison By Jo | 100346778133575 | FR | 35/35 | 6 fechas, 2025-04-07 → 2026-10-14 | EUR; «Ton corps change après 45 ans ? Ce guide est pour toi» ×12, «Le programme qui transforme ton corps en 8 semaines» ×10; **último ad creado hace 51 d → posible zombi (NUBE §4)**; «By Jo» = probable marca personal |
| Elevify | 1173579039169074 | FR | 42/50 piso (86 est.) | 12 fechas 11-13 → 12-04 | USD; fábrica hispana «<X> Aplicada · 4 bonos»; en francés: Kinésiologie appliquée à l'entraînement 7/7 (11-25/26), Anatomie Appliquée au Yoga 0/6 + 0/1 (hoy); el resto en español. Ya tiene tarjeta (MX 11-25, colorimetría) |
| Lorenz Varen | 1351005084760173 | FR | 8/8 | 10-02, 10-17 | USD; «60 Exercices pour Cyclistes»; sin ad nuevo en 48 d |
| Leon Varnier | 1403433639510437 | FR | 5/5 | 10-02 | USD; «100 Exercices avec votre Cheval»; mismo molde persona + «N exercices» |
| Fernanda Ruiz | 1192479320604231 | FR | 0/3 | 12-03 | BRL, creativo FR; posible clon de las fiches de Camille |

## Gate

- Camille Laurent: pasa la vara pero ya tiene tarjeta del 11-26 → señal (sin refresh desde 11-16, 0 fuera de FR).
- Musculation à la maison By Jo: cohorte 35/35 pero último ad del 10-14 (> 30 d) → «posible zombi», no pasa a tarjeta; además «By Jo» apunta a marca personal (juzgar en la PC).
- Elevify FR: el SKU francés más viejo tiene 7/7 (< 10); la fábrica ya está en bandeja vía MX → señal.
- Lorenz Varen / Leon Varnier: < 10 y sin ads nuevos en 30 d → señal.
- Apps (Muscle Booster y red), coaches, gimnasios, suplementos, escuelas de certificación: fuera del gate.

## Veredicto provisorio

Observar. El subnicho «fichas de anatomía» tiene un solo operador en FR y hueco total en IT/BR/RO (ACTIVE y ALL = 0): la tarjeta del 11-26 sigue siendo la jugada (modelar en IT/PT/BR/RO). El resto del fitness FR en Meta es apps y coaches. Nunca DESCARTAR.

## Resultado

0 tarjetas. Señales: Camille Laurent sin refresh, By Jo posible zombi, Elevify en francés, red persona «N exercices».

## Trampas nuevas

- `programme calisthénie`, `exercices poids du corps`, `programme fessiers femme` = apps de fitness (red Muscle Booster: Mia Works Out, Military Workouts with Marcus, Mike Fitness, Lessie Fitness) con tandas de hoy.
- `anatomie yoga` = escuelas de certificación de profesores; `programme prise de masse` = coaches, suplementos y short-dramas; `100 exercices` = 1.298 de ruido (test de QI, inhaladores).

## Cobertura

Nodo `fiches-anatomie-musculation-fr`: 12 keywords nativas FR + 1 control + 3 cruces IT/BR/RO (con ALL) + 9 conteos por page_id (Camille Laurent ×5 países, By Jo, Elevify, Lorenz Varen, Leon Varnier). Subnichos mirados: anatomía/fiches, glúteos mujer, en casa, yoga, pilates, calistenia, movilidad/estiramientos, masa, nutrición, coach.
Nodos nuevos propuestos: `exercices-par-sport-persona-fr` (Lorenz Varen / Leon Varnier, «N exercices pour <deporte/animal>»), virgen.

## Lo que no se pudo verificar

Landings y precios (la API no trae URL); cara/marca personal de By Jo y de las personas «Lorenz Varen / Leon Varnier / Camille Laurent»; si Fernanda Ruiz clona las fiches.
