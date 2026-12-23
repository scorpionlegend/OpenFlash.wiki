> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Audio and Video

Component page for the `openflash-audio` and `openflash-video` crates -
multimedia decoding, playback and synchronization.

## Audio engine (`openflash-audio`)

### Planned scope

- **Flash audio decoding** - the formats actually found in SWF content:
  MP3, ADPCM, Nellymoser, Speex and AAC where required.
- **Audio playback** - output through a platform backend (WASAPI on
  Windows, other backends elsewhere).
- **Sound effects** - event sounds, button sounds and envelopes.
- **Streaming audio** - sound blocks tied to timeline frames.
- **Audio synchronization** - keep sound aligned with the timeline clock,
  including drift correction and seeking.

### Technical direction

- A mixer with a sample-rate converter and a software output buffer.
- An `AudioOutput` abstraction so CI can run with a silent/null backend.
- Decoding tested against known-good PCM fixtures.
- Bounded memory for streamed audio.

## Video engine (`openflash-video`)

### Planned scope

- **FLV support** - demuxing FLV files and embedded video streams.
- **Video decoding** - the codecs found in legacy content (Sorenson H.263,
  VP6, H.264 where needed), via permitted supporting libraries.
- **Playback controls** - play, pause, seek and buffer state.
- **Audio/video synchronization** - presentation timestamps and a shared
  media clock.

### Technical direction

- A `VideoDecoder` trait with pluggable backends.
- YUV-to-RGB conversion and scaling in the graphics pipeline.
- Frame dropping and pacing rules for slow hosts.
- Headless decode tests that compare frame checksums.

## Current status

**Planned.** Both crates are documentation stubs reporting `Planned`. They now
have asset-ingestion boundaries (`assets::AudioAssets`, `assets::VideoAssets`)
that collect SWF sound samples and video streams/frames with typed metadata and
zero-copy payload views. The audio engine decodes uncompressed PCM, ADPCM and
MP3 (`assets::decode_pcm`, `assets::decode_adpcm`, `assets::decode_mp3`), mixes
voices with linear resampling (`mixer::Mixer`) and provides a silent backend
(`output::NullAudioOutput`). The video engine demuxes FLV streams into audio,
video and script tags (`flv::FlvDemuxer`). Nellymoser, AAC and Speex are not
integrated and no platform audio backend exists yet.

## Testing requirements

- Decoder golden tests (PCM samples, decoded frame checksums).
- Synchronization tests with a synthetic clock.
- Long-running stream tests for buffer stability.
- Real media from legally usable content only.

## Dependencies

- `openflash-core` for errors.
- `openflash-timeline` and `openflash-gfx` for presentation and sync.
- Supporting codec libraries are permitted; another Flash runtime is not.

## Related pages

- [[Timeline Engine]] - drives streamed audio/video
- [[Graphics Engine]] - presents decoded video frames
- [[Flash Runtime APIs]] - `Sound`, `NetStream`-style APIs
