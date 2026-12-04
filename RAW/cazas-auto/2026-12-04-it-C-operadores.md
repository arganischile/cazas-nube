# IT 2026-12-04 (mañana) · modo C operadores (vie)

Evidencia: API (`ads_library_search`, `countries: ["IT"]`, `ACTIVE`, `limit 50`); snapshot y embudo no verificados desde la nube (los ads no traen URL de landing).
Hora de corrida: 06:35 America/Santiago (epoch 1796376973; corte 7 d = 1795772173).

## Mediciones
| Operador | page_id | Resultado | Lectura |
|---|---|---|---|
| Linework Books | 1381943905010114 | **15/30** activos con 7+ d (est. 30; 5 «Il porto d'armi illustrato» 8,2 d... ver abajo); tandas 11-24 (esame di caccia 5), 11-25 (vetroresina 5), 11-26 (porto d'armi 5), 12-03 (pilota privato 5, guardia venatoria 6, falconeria 5, ≤1,2 d) | Pasa la vara por page_id (15 ≥ 10), 6 fechas de creación, ads nuevos de hoy. Multi-SKU «libro illustrato + 2 regali», USD. Formato (PDF vs físico) y precio no verificados. Tarjeta. |
| Maestro Kaito | 1323428457528453 | 11/50 piso (est. 169); 9 ads del 11-26 + 2 del 11-24; tanda de ~20 del 11-27 cruza 7 d hoy/mañana | Clon de Ryu Nakamura (calistenia), página con persona → marca personal probable; sin tarjeta. Re-medir ~12-06 por si cruzan los 20. |
| Studio Visivo | 1453132321211846 | ≥23/50 piso (est. 138): «Scopri il materiale» BRL 8 (11-26) + 15 (11-24) con 7+ d; tandas nuevas de hoy y de ayer en inglés (wound charts, foot reflexology) | Oferta sigue sin identificar (título genérico, sin URL): gate no pasa; señal. |
| Margot Sinclair | 1330674750140116 | 0 activos | Apagó todo; re-medir ~12-11 por si vuelve. |
| The Oops Crew | 1424078144112757 | 0/32 (todo ≤ 0,8 d) | Tanda única de ayer; re-medir ~12-08. |

No medidos (re-medición vence 12-08): Giulia Ferraresi, Silvia Moretti, Impulso Digital, Mente Accademica, Metodo Universitario, MrGeppetto.

## Cobertura
5 page_ids con `countries: ["IT"]` + `ACTIVE`. Sin keywords (modo C).
## Decisiones por defecto
Linework Books a tarjeta aunque el formato no esté verificado: se marca «verificar en la PC si es PDF o libro físico».
