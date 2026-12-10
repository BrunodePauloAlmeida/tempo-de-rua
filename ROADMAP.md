# Roadmap

## Where this is going

A travel-time map of Rio for every street and every time of day, learned from the city's bus GPS, and a router that answers time-dependent queries over it in milliseconds. Every number is checked against data the model did not see.

## Constraints

- No internet on the development machine: all data comes in as exports in `data/`.
- No routing or map-matching libraries for the engine itself. NumPy is fine.
- Only public data. Bus ids and line numbers are public fleet data; there is no personal data in the GPS stream.
- Everything must run on a 4-CPU, 16 GB machine.

## Phase 0: Ground truth and data

- [ ] Load the street register and the GPS and trip exports; document the columns and their quirks.
- [ ] Synthetic generator: buses driving known routes on the real network with configurable noise and sampling, so the matcher can be scored against a known truth.
- [ ] Hold-out plan: which days and lines are never used for fitting.

## Phase 1: Network

- [ ] Routable graph from `logradouro`: split at intersections, directions, turn rules where they can be inferred.
- [ ] Spatial index for candidate segments around a point.
- [ ] Checks: connectivity, dangling ends, segments with no direction.

## Phase 2: Map matching

- [ ] Stream cleaning: duplicates, stationary points, jumps, garage time.
- [ ] HMM matcher (emission from GPS distance, transition from route distance versus straight-line distance), Viterbi decoding, breaks where no path exists.
- [ ] Accuracy on synthetic traces at several noise and sampling levels.
- [ ] Throughput target: a full day of GPS matched in under an hour on this machine.

## Phase 3: Travel times

- [ ] Split each matched interval over its segments.
- [ ] Separate dwell at stops and signals from moving time.
- [ ] Travel-time function per segment and time of day, with uncertainty; fallback for sparse segments.
- [ ] FIFO guaranteed for every function.
- [ ] Check against held-out GPS days.

## Phase 4: Routing

- [ ] Time-dependent Dijkstra for earliest arrival.
- [ ] Latest departure ("arrive by 8:30").
- [ ] Preprocessing for fast queries; target under 50 ms per query across the city.
- [ ] Check: predicted versus recorded bus trip times.

## Phase 5: Page

- [ ] Map of travel times by hour, with uncertainty.
- [ ] Query box with the route drawn and a time range.

## Done means

- Matcher accuracy measured on synthetic truth and reported per noise level.
- Travel-time error on held-out days reported per road type and hour.
- Recorded trip times predicted within an error the project states in advance.
- Queries under 50 ms, measured.

## Open decisions

- How much GPS to export: one full week, or more days for fewer lines?
- Segment granularity: street register segments as they are, or split at every intersection?
- Uncertainty: quantiles per hour, or a distribution per segment?
- Should hot paths move to Rust or Numba later?

## Later

- Live mode: update the map as new GPS arrives.
- BRT corridors as a separate network.
- Compare weekdays, weekends, rain days.
