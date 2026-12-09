# Thomas Lince

I build and verify production AI systems at the intersection of forward-deployed engineering and formal verification (Lean 4). I ship operational software across live customer voice, bookings, and payments, and prove critical code paths and models with machine-checked specs.

[Website](https://teal-sea.com/) · [X (@tealsea90)](https://x.com/tealsea90) · [LinkedIn / contact](https://www.linkedin.com/in/thomaslince)

## Forward-deployed AI systems and evaluation

- **[grounded-check](https://github.com/teal-sea/grounded-check):** evidence-grounded evaluation for voice AI agents, checking spoken claims against actual tool outputs. [Run the keyless demo](https://github.com/teal-sea/grounded-check#usage).
- **[omission-check](https://github.com/teal-sea/omission-check):** deterministic evaluation for missed obligations, catching required replies and tool calls that never happen. [Run the bundled demo](https://github.com/teal-sea/omission-check#quick-start) (Python 3.10+, zero dependencies).
- **[ostoyae](https://github.com/teal-sea/ostoyae):** runs coding agents over a task graph that grows as they find work. [Try the scripted demo](https://github.com/teal-sea/ostoyae#try-it) with no API key or model calls.
- **[convai-webhook-guard](https://github.com/teal-sea/convai-webhook-guard):** verifies ElevenLabs post-call webhook HMAC signatures with constant-time comparison and local signing tests.
- **[too-soon](https://github.com/teal-sea/too-soon):** lightweight A/B-test stopping utility using Wilson intervals, zero dependencies.

## Formal verification and Lean 4

- **[lean-checked-network](https://github.com/teal-sea/lean-checked-network):** Lean 4 and independent checkers (`leanchecker`, `nanoda`) verify that a trained one-layer, four-head transformer with quantized integer weights and exact real softmax adds mod 113 on all 12,769 inputs (`propext`, `Classical.choice`, `Quot.sound` only; planted faults rejected). Includes a [Lean check of an alpha-beta-CROWN certificate](https://github.com/teal-sea/lean-checked-network/blob/main/acas/README.md) for ACAS Xu 1_1 property 1 under exact-real semantics.
- **[lean-checked-network-exec](https://github.com/teal-sea/lean-checked-network-exec):** safe Rust two-layer causal transformer inference engine (`578` lines) translated to Lean 4 via Charon and Aeneas, proved in Lean 4 (`general_engine_correct`, `forward_logits_spec`; standard axioms only) to match its integer spec without panics or overflow for every weights file passing `load_check`, independently rechecked by `nanoda_bin` (9,261 declarations), mutation-tested against three broken Rust builds, and compiled unchanged to WebAssembly to run a trained byte-level LM and 12,769/12,769 mod-113 sweep in the browser.
- **[Hardy's Z function in mathlib](https://github.com/leanprover-community/mathlib4/pull/42963):** contributed the definition and supporting lemmas to upstream Mathlib ([merged by Bors on 10 October 2026](https://github.com/leanprover-community/mathlib4/pull/42963#issuecomment-6098344268)). Imported and used downstream by Google DeepMind's [`formal-papers`](https://github.com/google-deepmind/formal-papers) (`SelfDual.lean`, `RiemannXi`, `CriticalLineMoments`), [`TauCeti`](https://github.com/TauCetiProject/TauCeti), [`CBirkbeck/LeanBridge`](https://github.com/CBirkbeck/LeanBridge), [`bjbraams/lean-DLMF`](https://github.com/bjbraams/lean-DLMF), and [`mccorvie/riemann-masullo`](https://github.com/mccorvie/riemann-masullo).
- **[zeta-lab](https://github.com/teal-sea/zeta-lab) · [research site](https://zeta.teal-sea.com):** computational number theory and Lean 4 formalization around the Riemann zeta function, including three [Palomar Registry](https://palomar-registry.org/entry.html?id=PALOMAR-2026-08-25-000005) entries (replayed through Lean and NanoDa) and a kernel-checked proof that all 29 critical-strip zeros up to height 100 are simple and on the critical line. Makes no claim of progress toward RH. Adopted or cited downstream:
  - **Google DeepMind `formal-conjectures`** ([PR #8466](https://github.com/google-deepmind/formal-conjectures/pull/8466), merged Dec 2026): marks `riemannZeta.simple_prop_lt` as `research solved` pointing to `PALOMAR-2026-08-25-000005`.
  - **Wolfram MathWorld** ([Riemann Zeta Function Zeros](https://mathworld.wolfram.com/RiemannZetaFunctionZeros.html)): cites `Lince (2026)` and displays the four-point bound (`0.6728470197...`) as Equation (5).
  - **Terence Tao's `teorth/IEANTN`** ([PR #213](https://github.com/teorth/IEANTN/pull/213), [PR #249](https://github.com/teorth/IEANTN/pull/249)) and **Harald Helfgott's `Garald1/RSBounds`**: vendored `RHHeight100`, also pulled via `RSBounds` into [`calr3/ternary-goldbach`](https://github.com/calr3/ternary-goldbach) and [`senamakel/schoenfeld-rh`](https://github.com/senamakel/schoenfeld-rh).
  - **`mccorvie/riemann-masullo`** ([PR #6153](https://github.com/mccorvie/riemann-masullo/pull/6153) by Sophie Alpert, vendored in [PR #6225](https://github.com/mccorvie/riemann-masullo/pull/6225) by Ryan McCorvie): uses vendored `zeta-lab` zero certificates to refute a printed bound.

## Production background

My background is in operations. I have built and run production systems handling live customer conversations, quotes, bookings, payments, and fulfillment across eight US markets.

That experience made me conservative about what should be left to a model. Agents handle ambiguity and conversation; pricing, availability, payments, permissions, and state writes sit behind deterministic tools and machine-checked checks.

**Agents propose; systems and kernels decide what is allowed.**

## Writing and products

- **[Why your AI startup dies at customer six](https://github.com/teal-sea/why-your-ai-startup-dies-at-customer-six):** an essay on reusable forward-deployed architecture: the semantic layer, kinetic layer, and rulebook.
- **[ModalRuns](https://modalruns.com):** a browser-based guitar practice app for exploring modes over changing harmony. Built, launched, and monetized.

For a conversation about forward-deployed AI systems, voice automation, evaluation, or formal verification, [get in touch on LinkedIn](https://www.linkedin.com/in/thomaslince) or visit [teal-sea.com](https://teal-sea.com/).
