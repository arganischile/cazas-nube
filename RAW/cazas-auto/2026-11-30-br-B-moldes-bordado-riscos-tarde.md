# Caza automática — BR · B perforar · moldes-bordado-riscos — 2026-11-30 (tarde)

Evidencia: API (`ads_library_search`); snapshot y embudo no verificados desde la nube (los títulos son lo único que trae la API; sin URL de landing).
Hora de corrida 18:3x Santiago (now = 1796074384 UTC; corte 7 d = 1795469584).

## Shortlist
**Mundo da Pedagogia** (p. 1039269859262453) — BR 16/31 con 7+ d (ACTIVE = ALL = 31; PT/IT/FR/RO = 0 con ALL).
- Ads Library BR: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1039269859262453
- Desglose por título: «Os 4 painéis por apenas R$12,90!» 14 ads (13 con 7+ d: starts 11-23 12:44 → 11-23 22:44 UTC, creados 11-22; 1 más cruza 7 d en minutos) · «Apenas $10 / Apenas R$10» 3 ads (1 con 7+ d, 11-23) · «+200 Modelos» 8 ads (2 con 7+ d: 11-23; resto 11-24 → 11-27) · «+200 Bordados de natal / Modelos Bordados de Natal» 6 ads (11-27 → 11-30; 0 con 7+ d).
- Fechas de creación distintas ≥ 7 (11-22, 11-23, 11-24, 11-25, 11-27, 11-28, 11-30) y ads creados en las últimas 24 h → operador vivo.
- Qué vende: no identificado con certeza. Los 13 «4 painéis» son de pedagogía (paneles/murales de aula, ¿PDF imprimible?); la oferta vigente es «+200 modelos de bordados de Natal por R$10» (PDF de moldes/riscos probable). Moneda BRL. Sin cara en el nombre de la página.
- Hallazgo de fondo: la cohorte 7+ es **una sola tanda** (todos creados el 11-22) de un SKU distinto al que hoy empuja la página; la página rota el SKU cada ~3-5 días (painéis → +200 modelos → bordados de Natal).

## Veredicto provisorio
Observar / ENTRAR condicional → destino Portugal o Rumania (PT/IT/FR/RO = 0 con ALL; hueco). Re-medir ~12-03: si «+200 bordados de Natal» (ads del 11-27) cruza 7 d con ≥ 10, la oferta es de moldes y cae en este nodo. Nunca DESCARTAR.

## Cobertura
| Keyword / medición | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| `bordado russo` | BR | 20 | — | O Rei do Ponto Russo 3 (hoy; punch needle), Minart (físico), Ateliê dos Fios 4 (+750 traços, creados 2026-09-11: zombi), resto tiendas |
| `ponto cruz gráficos` | BR | 77 | — | Luana Silva «Por apenas R$10» (32 ads, todos < 3 d), Maria Schneider «gráficos de ponto cruz de bebê» 5 de hoy, Luciene Lopes (crochet, ignorado), Eliana Zerbinatti (kits) |
| `riscos para bordar pdf` | BR | 103 | — | Isabela Luz «150 riscos para bordado R$10» 47 ads (53 ALL), 0 con 7+ d (más viejo ≈ 2,7 d); Mundo da Pedagogia; Nannyvarie |
| `bordado chinês` | BR | 913 | — | Casa Pjshare «Bordado Chinês do Zero» 17 ads de hoy (físico/curso; página mixta con gominhas y cristais), Patricia Nutri «Vivendo de Bordado Chinês» 11 ads (USD, ≈ 3 d; curso) |
| `page_ids` Isabela Luz | BR | 53 | 53 | 0 / 53 con 7+ d |
| `page_ids` Luana Silva | BR | 32 | 32 | 0 / 32 |
| `page_ids` Maria Schneider | BR | 5 | 5 | 0 / 5 |
| `page_ids` Mundo da Pedagogia | BR | 31 | 31 | **16 / 31** |
| `page_ids` Casa Pjshare | BR | 38 | 38 | ~12 «converse conosco» con 7+ d (cristais/gominhas: no infoproducto de moldes; tienda/ecom mixta), bordado chinês 0 |
| `page_ids` Nannyvarie | BR | 6 | 6 | 4 con 7+ d (el más viejo ≈ 20 d): se desinfló de 39/45 (11-19) a 4/6 |
| `page_ids` Ateliê dos Fios | BR | 4 | 4 | 4 / 4 con 7+ d pero creados el 2026-09-11 (≈ 80 d: zombi); «+750 traços para bordado russo + vídeo aulas» |
| `painéis pedagógicos` / `bordados de natal modelos` | BR | 32 / 62 | — | clones «+200 modelos por menos de R$10» Meus Achadinhos Online 3 ads (≤ 3 d), BordaPapel Ateliê 1 (200 modelos de bordado em papel; 11-17), Vivendo de Bordado (aula gratuita = back-end curso) |
| Mundo da Pedagogia | PT/IT/FR/RO | — | 0 | sin presencia fuera de BR |

Trampas nuevas: `bordado chinês` = 913 ads de cursos/tiendas; `bordado russo` trae kits físicos (Minart, Armarinho); «Converse conosco» es título de ads WA de tiendas, no oferta; `ponto cruz gráficos` = ruido de Luana Silva (R$ 10, todos de hoy).
Nodos nuevos propuestos: `paineis-pedagogicos-mundo-da-pedagogia-br` (virgen), `riscos-bordado-r10-red-br` (red de clones R$ 10: Isabela Luz 53, Luana Silva 32, Meus Achadinhos 3, todos < 3 d; re-medir ~12-05).

## Lo que no se pudo verificar
Qué es exactamente «Os 4 painéis» y «+200 modelos» (la API no trae el cuerpo del copy ni la landing); formato de entrega y precio real; si hay cara detrás de la página; snapshots (403 desde la nube).
