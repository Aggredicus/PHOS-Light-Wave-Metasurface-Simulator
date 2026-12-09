# PHŌS — Light Wave Metasurface Simulator

An interactive, local-first laboratory for the geometry of light, coherent interference, mathematical phase transforms, and generative optical art.

**[Launch PHŌS — GitHub Pages demo](https://aggredicus.github.io/PHOS-Light-Wave-Metasurface-Simulator/)**  
The demo URL becomes available after GitHub Pages is enabled and the application is published. Alternatively, download [index.html](index.html) and open it directly in a modern browser.

## Explore

- Ten starting presets, from Eye of Ra and Solar Bloom to Bessel Lantern, Airy Garden, and Aberration Sea.
- Six emitter geometries, including Fibonacci spirals, rings, hexagonal and square lattices.
- Five animated views: transverse (face), axial, oblique, aperture phase, and Fourier diffraction.
- Layered phase masks: hyperbolic lens, optical vortex, axicon, linear grating, cubic phase, astigmatism, and fourth-order radial aberration.
- Adjustable wavelength, focal and observation distances, aperture geometry, steering, phase quantization, and apodization.
- Top-bar Randomize and a six-level master Detail slider that couples optical sampling, output dimensions, and recording bitrate.
- Multiple color palettes, animation controls, theater mode, scientific captions, and portrait, landscape, and square formats.
- PNG snapshots, browser-dependent video recording (MP4 or WebM), and JSON settings import/export.

## Quick start

1. Open the demo or download `index.html` and open it locally.
2. Select a preset and viewing mode.
3. Press **Animate** and explore the phase parameters or use **Randomize**.
4. Raise **Detail** for finer fringes and higher-resolution exports; reduce it for smoother live playback.
5. Choose a recording aspect ratio and use **Record** or **PNG** to capture the result.

No installation, API keys, build step, external libraries, or network connection are required for the application itself.

## Mathematical model

Each point emitter has position r_j, amplitude a_j, and programmable phase phi_j. For monochromatic scalar light at wavelength lambda, k = 2*pi/lambda. The near-field complex amplitude is modeled as a coherent superposition of spherical waves:

```text
E(P) = sum_j [a_j / |P - r_j|] exp(i [k |P - r_j| + phi_j])
I(P) = |E(P)|^2
```

A metalens compensates for differences in source-to-focus distance using a hyperbolic phase profile. An optical vortex adds a phase proportional to azimuthal angle, producing a helical wavefront. A linear phase gradient steers the beam, while conical, cubic, quadrupole and quartic phase terms explore other diffraction structures. The far-field view uses an angular diffraction approximation.

Fibonacci layouts use the phyllotactic construction r_j proportional to sqrt(j), with successive points separated by an adjustable divergence angle (the golden angle is approximately 137.508 degrees). The geometry and programmed phases together determine the resulting interference.

The application is an educational scalar-wave approximation, not a vector electromagnetic Maxwell solver or a fabricated metasurface design tool. Color palettes and tone mapping are artistic representations of computed intensities or phases, not calibrated optical measurements.

## Detail and performance

| Detail | GPU sampling (long edge) | Output (long edge) | Target recording bitrate |
| --- | ---: | ---: | ---: |
| Fast | 256 px | 720 px | 5 Mbps |
| Balanced | 420 px | 1080 px | 10 Mbps |
| Fine | 640 px | 1440 px | 18 Mbps |
| High | 900 px | 1920 px | 26 Mbps |
| Ultra | 1280 px | 2160 px | 40 Mbps |
| Maximum | 1920 px | 2560 px | 55 Mbps |

WebGL 2 accelerates field calculations when available; the CPU fallback uses lower sampling resolutions to keep the studio usable. Actual recording resolution, codec, bitrate, and frame rate depend on browser and device capabilities. Start with Balanced or Fine on mobile.

## Development and hosting

The complete app lives in `index.html`, with inline CSS, JavaScript, and GLSL. To serve locally, run `python -m http.server 8000` from the repository and open `http://localhost:8000/`.

To publish with GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. The demo URL above is the standard project-site URL; deployment must be confirmed separately.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
