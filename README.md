# subsurface-scattering-wgsl

![Subsurface Scattering WGSL](assets/banner.jpg)

Separable screen-space subsurface scattering (SSSS) and back-surface translucency library for WebGPU / WGSL, with a CPU reference filter, material presets, and a Three.js uniform adapter.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

## Install

```bash
npm install subsurface-scattering-wgsl
```

## Exported API

### Kernel & Diffusion Math (`KernelGenerator`)

- `KernelGenerator.generate1DKernel(profile: SSSSProfile, sampleCount?: number): DiffusionKernel` — generates a 1D symmetric, energy-conserving 6-term Gaussian sum kernel (per-channel RGB weights sum to 1.0). Even `sampleCount` values are incremented by 1.
- `KernelGenerator.burleyDiffusion(d: number, s: number): number` — evaluates the Christensen–Burley normalized diffusion profile `R(d)`.
- `KernelGenerator.calculateProjectedRadius(sssWidth, linearDepth, cameraFov, viewportHeight): number` — projects world-space scattering width to screen-space pixels.

### WebGPU Coordinator (`SSSSPipeline`)

```ts
import { SSSSPipeline, PRESET_SKIN, separableSSSSShader } from 'subsurface-scattering-wgsl';

const pipeline = new SSSSPipeline(device, {
  width: 1920,
  height: 1080,
  sampleCount: 17,
  sssWidth: 1.5,
  maxDepthError: 0.05,
}, PRESET_SKIN);

const horizontalUniforms = pipeline.buildUniformData([1, 0]); // 48-byte Float32Array
const verticalUniforms = pipeline.buildUniformData([0, 1]);

pipeline.recordPasses(encoder, computePipeline, horizBindGroup, vertBindGroup);
```

- `new SSSSPipeline(device?: GPUDevice | null, config?: Partial<SSSSConfig>, profile?: SSSSProfile)`
- `setProfile(profile: SSSSProfile): void`
- `buildUniformData(dir: [number, number]): Float32Array` — packs 48 bytes (12 floats, `sampleCount` bitcast to `u32` at index 9) matching `SSSSUniforms`.
- `recordPasses(encoder, computePipeline, horizontalBindGroup, verticalBindGroup): void` — dispatches horizontal and vertical passes with workgroup size `16x16`.

### WGSL Shaders

- `separableSSSSShader` — compute shader performing one 1D separable convolution pass with bilateral depth rejection (`@workgroup_size(16, 16)`).
- `translucencyShader` — compute shader computing back-surface transmission from normal and thickness textures (`@workgroup_size(16, 16)`).

### CPU Reference (`CPUReferenceDiffusion`)

- `CPUReferenceDiffusion.filter(colorBuffer: ImageBuffer, depthBuffer: Float32Array, profile: SSSSProfile, config: SSSSConfig): ImageBuffer`
- `CPUReferenceDiffusion.computeTranslucency(surfaceDepth, shadowDepth, thicknessScale?, distortion?): number`

### Three.js Adapter (`ThreeSSSSPass`)

- `new ThreeSSSSPass(config?: Partial<SSSSConfig>, profile?: SSSSProfile)`
- `setProfile(profile: SSSSProfile): void`
- `setSize(width: number, height: number): void`
- `getUniforms(): Record<string, { value: any }>`
- `packUniformBuffer(direction: [number, number]): Float32Array` — packs 32 bytes (8 floats).

### Color Utilities (`ColorUtils`)

- `srgbToLinear(c: number): number`
- `linearToSrgb(c: number): number`
- `rgbToLinear([r, g, b]): [number, number, number]`
- `linearToRgb([r, g, b]): [number, number, number]`
- `calcLuminance(r: number, g: number, b: number): number`

### Material Presets

- `PRESET_SKIN` (`[1.44, 0.55, 0.25]` mm)
- `PRESET_MARBLE` (`[2.19, 2.05, 1.62]` mm)
- `PRESET_JADE` (`[0.65, 2.50, 0.75]` mm)
- `PRESET_WAX` (`[2.80, 2.10, 1.20]` mm)
- `PRESET_MILK` (`[3.45, 3.20, 2.80]` mm)

### Types

`Vec3`, `Vec4`, `SSSSProfile`, `DiffusionKernel`, `SSSSConfig`, `TranslucencyParams`, `ImageBuffer`, `ThreeRenderTargetLike`

## Development

```bash
npm run build      # Compile TypeScript to dist/
npm test           # Run Vitest unit tests
npm run benchmark  # Run CPUReferenceDiffusion benchmark
```

## Demo

```bash
npx serve .
# Open http://localhost:3000/examples/
```

## License

[Apache-2.0](LICENSE)
