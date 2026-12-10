# Research notes

Facts measured on 10 December 2026 by querying public BigQuery tables published by the City of Rio de Janeiro.

## Bus GPS (`rj-smtr.br_rj_riodejaneiro_veiculos.gps_sppo`)

- Columns include vehicle id, line (`servico`), GPS timestamp, latitude, longitude, instantaneous speed, a 10-minute estimated speed, distance since the previous point, operation status and flags for "in operation", "moving" and "correct route".
- Data runs at least from 1 January 2023 to 29 April 2026.
- Tuesday 28 April 2026: 9,458,554 points from 3,974 vehicles on 483 lines.
- Time between consecutive points of the same vehicle that day: median 30 s; about a quarter of gaps are under 23 s; the largest gaps last hours (vehicles out of service).
- The table is partitioned by date. Always filter on `data`: a query without that filter scanned about 90 GB.

## Bus trips (`datario.transporte_rodoviario_municipal.viagem_onibus`)

- One row per recorded trip, with line, vehicle, departure and arrival time and trip time.
- 28 April 2026: 41,068 trips on 429 lines; trip time quartiles 41, 62 and 83 (minutes).
- Useful as an independent check: trip times predicted from the travel-time map against recorded ones.

## Street register (`datario.dados_mestres.logradouro`)

- 132,000 line segments, about 11,367 km in total.

## Methods

- **HMM map matching.** Newson and Krumm, "Hidden Markov Map Matching Through Noise and Sparseness", ACM SIGSPATIAL GIS 2009, pp. 336-343. Candidate road positions are hidden states; the emission probability depends on GPS distance to the road, the transition probability on the difference between route distance and straight-line distance; the most likely path is found with Viterbi.
- **FIFO.** With FIFO travel-time functions (leaving later never means arriving earlier), Dijkstra's algorithm with time-dependent edge costs computes earliest arrival correctly (Kaufman and Smith, 1993). Without FIFO and without waiting, the problem becomes NP-hard.
- **Profiles are expensive.** Computing the full travel-time profile over all departure times can need a superpolynomial number of breakpoints (Foschini et al.), so fast time-dependent routing relies on preprocessing and approximation; see Strasser, Wagner and Zeitz, "Space-Efficient, Fast and Exact Routing in Time-Dependent Road Networks" (arXiv:1910.12726).
