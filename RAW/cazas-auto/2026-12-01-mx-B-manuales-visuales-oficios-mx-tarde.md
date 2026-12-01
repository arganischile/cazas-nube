# Caza automática — MX · B perforar · manuales-visuales-oficios-mx — 2026-12-01 (tarde)

Evidencia: API (`ads_library_search`, `countries: ["MX"]`); snapshot y embudo no verificados desde la nube (los ads no traen URL de landing ni cuerpo del copy).

## Shortlist
Nadie pasa la vara (≥10 ads con 7+ d de un solo page_id, misma oferta, pasa el gate).

| Página (page_id) | Cohorte 7+ / activos | Qué es | Por qué no es tarjeta |
|---|---|---|---|
| TodoAprende - Guías y Manuales prácticos (1393907173802691) | ≥30/50 piso (54 est.) | Fábrica multi-SKU «<tema>: manual visual» (MXN): quimioterapia, urgencias, radiografía, ecografía, hematología, mecánica de motos, subestaciones eléctricas, concreto armado, mezclas de concreto, gestión de proyectos | Ningún SKU llega a 10 (3-5 ads por tema); misma familia que la red Aprendia (cohorte por tema, no por oferta). Señal. |
| Jorge Ramírez (1383218014880893) | 18/18 (todos de 8,9 a 35 d, BRL) | «Aprende plomería y electricidad — escríbeme por WhatsApp» (copy de WA sin decir qué vende ni precio) | Test del copy: «escríbeme por WhatsApp» sin producto ni precio → cae; además página-persona. Señal. |
| Camilo Herrera (1522597274259486) | 5/17 | «Albañilería para tu casa, paso a paso» (USD) | 13 de los 17 ads son de hace 1,1 d; cohorte 5. Página-persona. |
| Aprende con Guías Profesionales (1380966491766673) | no medible (356 est., tandas ≤ 2 d) | «54 fichas» multi-tema (red Aprendia) | Red ya conocida, churn diario. |
| Fernando Alicante (1234992879706425) | 0/50 piso (155 est., ≤ 4,3 d) | Cursos (llaves automotrices, autoclaves, drones, soporte IT) | Persona + cursos; tanda de ≤ 4 d. |
| La Biblia del Maestro Carpintero (1291857660667090) | 0/7 (de hoy, PEN) | Planos de carpintería («+1.000 planos») | Lanzamiento de hoy; re-medir. |
| Manuales Visuales Técnicos (1469952222868206) | 0/2 (de hoy) | «80 láminas + 3 bonos», $99 MXN | Clon del molde de Vida Práctica; de hoy. |
| Averix (966396149894699) | 0/2 | «Manual Visual de Soldadura MIG/MAG» (USD) | De hoy. |
| Kits & Planos Pro (1343823995481218) | 0 activos (8 en ALL) | «Manual del Electricista Domiciliario» (USD) | Cementerio. |

## Veredicto provisorio
observar. Oficios técnicos como PDF/manual visual en MX: el molde «manual visual» está saturado por fábricas multi-SKU (TodoAprende, Aprendia, OficioPlus, Vida Práctica) y no hay una oferta única con ≥10 ads viejos. Par fuente → destino: sin tarjeta, no hay par; si alguno madura (Vida Práctica / Manuales Visuales Técnicos, $99-199 MXN), el destino natural sería BR/PT (manuais visuais de ofício ya es nodo en BR).

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| `manual plomería` | MX | 23 est. | — | Jorge Ramírez (WA), servicios y ferreterías; Manos a la obra 1 ad |
| `manual soldadura` | MX | 78 est. | — | Averix (2, de hoy), Manuales Visuales Técnicos, cobots/equipos y capacitación presencial (IIMT, CAS) |
| `refrigeración manual` | MX | 95 est. | — | Carlos Medina (≤ 6 d, ya medido), Diagnóstico Inverter (de hoy), Aprendia, short-dramas (Lover Twist) |
| `carpintería planos pdf` | MX | 29 est. | — | La Biblia del Maestro Carpintero 7 (de hoy), Palabra y Fe (COP) 3, DIY Melamine 1, Planos y Diseños de Herrería 3, red Aprendia |
| `albañilería manual` | MX | 15 est. | — | Camilo Herrera 17 |
| `instalaciones eléctricas pdf` | MX | 33 est. | — | Aprende con Guías Profesionales, ProTec Maquinaria (cursos), Libros digitales (ARS) 1 |
| `mecánica motos manual` | MX | 24 est. | — | TodoAprende (mecánica de motos), Diego Navarro scooters eléctricos 7 (de 5 d), Kenta Editorial (ARS) |
| `tablero eléctrico guía` | MX | — | 383 est. | Fernando Alicante, Kits & Planos Pro (muerto), Faradayos 5, Energía Rentable |
| conteos por page_id | MX | Camilo Herrera, Averix, Biblia del Maestro Carpintero, Manuales Visuales Técnicos, TodoAprende, Jorge Ramírez, Kits & Planos Pro, Fernando Alicante, Aprende con Guías Profesionales | | ver shortlist |

Trampas nuevas: `manual soldadura` y `refrigeración manual` en MX traen equipos industriales, distribuidores y capacitación presencial; `refrigeración manual` además short-dramas (Lover Twist). `tablero eléctrico guía` en ALL = 383 est. de ruido (seguridad e higiene, vehículos).
Nodos nuevos propuestos: `manual-visual-todoaprende-mx` (operador TodoAprende, ≥30/50 piso, multi-SKU).

## Lo que no se pudo verificar
Oferta y precio de Jorge Ramírez (WA, copy sin producto); formato/precio de TodoAprende; snapshots y landings (403 desde la nube).
