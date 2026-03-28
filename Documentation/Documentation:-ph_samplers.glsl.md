# `/photonics/ph_samplers.glsl` (since v0.3.1)

Photonics API for sampling its lighting outputs. These methods are always available, even if when using `photonics.lightingMode = OFF`.

## `sample_photonics_direct` (since v0.3.1)
```glsl
vec3 sample_photonics_direct(vec2 coord);
```

Returns the direct contribution for a given `coord`, where `coord` is 0..1.

## `sample_photonics_handheld` (since v0.3.1)
```glsl
vec3 sample_photonics_handheld(vec2 coord);
```

Returns the handheld contribution for a given `coord`, where `coord` is 0..1.