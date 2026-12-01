# blackjack_strats

A C++ blackjack simulation experiment for comparing hit, stand, and double-down outcomes by player hand, dealer upcard, and Hi-Lo true count. It writes separate CSV tables for hard and soft hands, including sample counts.

## Build

Use CMake 3.22+, Git, and a C++23 compiler and standard library with ranges support, including `std::views::zip`. CMake downloads Glaze v5.5.4 for CSV serialization. Your standard library's parallel algorithms backend may require additional system libraries.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target blackjack_strats
```

## Run

```sh
./build/blackjack_strats/blackjack_strats
```

For multi-configuration generators, build with `--config Release` and use the corresponding executable directory. Windows executables have the `.exe` extension.

There are no command-line parameters. `main()` runs `datagen()`, configured in source for 15,000,000 simulations split across eight data partitions, with 100 rounds per simulation. Reduce `num_games` in `blackjack_strats/main.cpp` for a shorter experiment.

Results are written into the working directory. Names include the action and true-count bucket:

```text
hard_chart_<action>_<count>.csv
hard_chart_counts_<action>_<count>.csv
soft_chart_<action>_<count>.csv
soft_chart_counts_<action>_<count>.csv
```

Chart files contain estimated returns, while count files record the contributing samples. These are experimental simulation outputs; the source determines the rules and sampling procedure.

## Configuration and code

All paths below are under `blackjack_strats/`:

- `BlackJack/game_rules.hpp`: six decks by default, a dealer stand threshold of 17, 3:2 blackjack payout, and a 75% shoe depletion reshuffle threshold.
- `BlackJack/player/`: fixed-action, random, and basic-strategy player policies.
- `BlackJack/value/`: card scoring, hand scoring, and Hi-Lo counting.
- `main.cpp`: simulation size, aggregation, and CSV export.

Rebuild after changing simulation constants or rules.

## License

See [LICENSE.txt](LICENSE.txt).
