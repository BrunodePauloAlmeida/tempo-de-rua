# Tempo de Rua

**How long every street in Rio takes, hour by hour, learned from the city's own buses.**

Rio's municipal buses report their position about every 30 seconds: close to 9.5 million GPS points on a normal weekday, from about 4,000 buses on more than 480 lines. Those points are noisy, irregular and sometimes wrong, but together they drive over most of the city's main streets all day long.

Tempo de Rua turns that stream into a travel-time map of Rio: for each street segment and each time of day, how long it takes to cross it, with an uncertainty. On top of that map it answers questions like "Centro to Barra, leaving Tuesday at 18:00: how long, and which way?" and "when should I leave to arrive by 8:30?"

## Why it is hard

- **Map matching.** A GPS point 25 m from two parallel streets, or under a viaduct, does not say which street the bus is on. Tempo de Rua matches each bus trace to the street network with a hidden Markov model (Newson & Krumm, 2009), decoded with Viterbi, and it has to do this for millions of points a day without a routing library to lean on.
- **From traces to travel times.** A matched trace gives times at points, not on segments. Times have to be split over the segments between two points, stops and traffic lights separated from congestion, and segments with few observations borrowed from similar ones, all with an honest uncertainty.
- **Time-dependent routing.** Travel times change with the departure time. Each segment gets a travel-time function of the time of day, and the router answers earliest-arrival queries on those functions. That only works if the functions keep the FIFO property (leaving later never gets you there earlier), so the model must guarantee it.
- **Speed.** A query over Rio's network has to answer in milliseconds, which means preprocessing the network, not running a plain search every time.
- **Truth.** Every estimate is checked against data the model did not see: held-out days of GPS, and the City's own records of bus trip times.

## Status

Starting point only: project setup, research notes and a roadmap. The engine is built in the sessions.

## How it will work

1. **Network.** Build a routable graph from the City's street register (`dados_mestres.logradouro`, about 132,000 segments): nodes, directions, turns, and a spatial index.
2. **Clean the stream.** Remove duplicate points, parked buses, jumps and garage time.
3. **Match.** HMM map matching per bus trace, with a quality score per trace.
4. **Learn.** Travel-time functions per segment and time of day, with uncertainty, built only from matched traces.
5. **Route.** Time-dependent earliest-arrival and latest-departure queries, then preprocessing so queries are fast.
6. **Check.** Predicted versus observed times on held-out GPS and on recorded trip times.
7. **See.** A local web page with the map of travel times by hour and a query box.

## Built with

Python 3.12 and NumPy. The map matcher, the travel-time model and the router are written in this repo, without routing or map-matching libraries.

## Data

Public data from the City of Rio de Janeiro: bus GPS (`rj-smtr.br_rj_riodejaneiro_veiculos.gps_sppo`), bus trips (`datario.transporte_rodoviario_municipal.viagem_onibus`) and the street register (`datario.dados_mestres.logradouro`). See [docs/research.md](docs/research.md). Exports are added to `data/`, which git ignores.

## Setup

```bash
python3.12 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
