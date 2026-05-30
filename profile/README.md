# wadspa

**LADSPA and LV2 audio plugins compiled to WebAssembly, published as npm packages.**

Real C audio DSP — filters, compressors, EQ, synthesizers — running directly in the browser via the Web Audio API. No native code. No shared memory. No plugin-API churn.

---

### quick start

```sh
npm install @wadspa/core @wadspa/amp
```

```js
import { loadPlugin } from '@wadspa/core';
import * as amp from '@wadspa/amp';

const ctx  = new AudioContext();
const node = await loadPlugin(ctx, amp);

node.set('Gain (dB)', -6);
source.connect(node.input);
node.output.connect(ctx.destination);
```

For LV2 instruments (synthesizers):

```js
const synth = await loadPlugin(ctx, mySynth);
synth.output.connect(ctx.destination);
synth.noteOn(60, 100);   // middle C
synth.noteOff(60);
synth.set('Filter Cutoff', 0.7);
```

---

### how it works

Each plugin is compiled with [Emscripten](https://emscripten.org/) to a `.wasm` binary and loaded as an `AudioWorkletNode`. A thin generated C shim exposes `shim_init`, `shim_run`, and typed port accessors. No runtime bridge code. No shared memory. Works in Chrome and Safari.

---

### porting a plugin

See [docs/porting-a-plugin.md](https://github.com/wadspa/wadspa/blob/master/docs/porting-a-plugin.md) for the full guide. The short version:

```sh
# SWH LADSPA plugin — add entry to plugins/manifest.json, then:
node scripts/build-all.js --only my_plugin

# Custom LADSPA plugin
wadspa build plugins/my_plugin --name @wadspa/my-plugin

# LV2 instrument
wadspa build-lv2 plugins/my_synth --include /opt/homebrew/include
```

---

**[wadspa/wadspa](https://github.com/wadspa/wadspa)** — source, toolchain, and all plugins
