# HDZero decoder

Current truth for the Rust HDZero decoder (`decoder/src/hdz`). History is in the [ledger](../ledger.md) and [plan](../plan.md).

- A port of [p4vrx](https://github.com/zerowidth/p4vrx)'s hdzrx: 40 to 27 MS/s resampler, CP timing and carrier, whole-bin offset, training runs, channel and equalizer, trim, slots, block codec and colour.
- `hdz::stream::Decoder` acquires on 400 symbols, then tracks CP timing and carrier every 64 symbols; clock steps are applied at a frame's first data symbol. A frame waits for the next training run (its X symbol), up to 1,800 symbols.
- 48 % of an M4 core streaming on capture 191225; see [2026-12-03-rust-decoders.md](../experiments/2026-12-03-rust-decoders.md).
- `rake check` compares batch and stream against hdzrx on C5 captures.
- Not yet run on a live adapter: no HDZero VTX on air so far.
