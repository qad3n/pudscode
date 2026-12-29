# pudscode

Small sound engine for games, on [cpal](https://crates.io/crates/cpal). Plays Ogg Vorbis, and WAV with the `wav` feature. Without an output device it stays silent and logs one line.

```toml
[dependencies]
pudscode = { git = "https://github.com/qad3n/pudscode" }
```

```rust
use pudscode::{Bus, Engine, Play, Settings, Sound, Source};
use std::time::Duration;

let engine: Engine = Engine::new(Settings::new());
let music: Bus = engine.addBus();
let step: Sound = Sound::load(&Source::File("sounds/step.ogg".into()))?;
engine.play(&step, Play { m_volume: 0.8, m_pitch: 1.1, ..Play::new() });
let song = engine.stream(&Source::File("music/day.ogg".into()), Play {
    m_bus: music,
    m_looping: true,
    m_fadeIn: Duration::from_secs(1),
    ..Play::new()
})?;
engine.setBusVolume(music, 0.5, Duration::from_millis(200));
```

- `Sound` is fully decoded and cheap to clone. Use it for effects.
- `Engine::stream` decodes in the background. Use it for music and long ambience.
- `Play` sets bus, volume, pitch, looping, priority, fade in, start offset and position. Sounds with a position pan and fade around the listener.
- `play` and `stream` return a `Voice` to stop, fade or change it later. A `Voice` whose sound has ended does nothing.
- When every voice is busy, a new sound takes over one without priority. `Settings` sets how many there are.
- `Source::Bytes` plays from memory.

## paulscode compatibility

The `paulscode` feature adds `pudscode::sound`, a copy of the parts of paulscode SoundSystem that Minecraft Beta 1.7.3 uses. Channel counts, channel stealing, distance fade and stream buffering match the original, and commands run on a worker thread, so `playing` lags right after `play` as it did there.

Register codecs with `SoundSystemConfig::setCodec`. `registerStreamFilter` changes the file bytes before decoding, for formats such as `.mus`. No WAV here.

## License

MIT or Apache 2.0, at your option.
