# Offline Spanish → English translation

These local assets are deliberately ignored by git. Copy all six files here before
building; do not modify them. They total about 43 MB (decimal). The application
ships the classic worker directly, without the npm wrapper. The service worker
precaches the engine and model; no translation text leaves the device.

Engine source: [browsermt/bergamot-translator](https://github.com/browsermt/bergamot-translator),
including the worker distributed by `@browsermt/bergamot-translator`.
Engine license: MPL-2.0, as identified in the supplied brief.

Model source: Mozilla's Spanish–English Bergamot model (`esen`),
[Mozilla translation models](https://github.com/mozilla/firefox-translations-models).
The supplied files do not include a model license or a release/download URL.
Those provenance details must be supplied by the asset provider; they could not
be independently verified during this offline task. Do not infer the model's
license from the engine's MPL-2.0 license.

SHA-256 fingerprints of the supplied, unchanged files:

| File | SHA-256 |
| --- | --- |
| translator-worker.js | `90257af9ee0758983501bdce77ca7ec168cd7360d4689298c20a81b0251d6b62` |
| bergamot-translator-worker.js | `748b2418418a2ffc6e70721aeb10098d8e6fb589ea156b91f4ae8bc3490d8f7a` |
| bergamot-translator-worker.wasm | `95a2b58dd6773bf1b3f345d71f9149928b9f75f4ec9c9064c0b3e42c298671b2` |
| model.esen.intgemm.alphas.bin | `4aed7734152ae0045d1a69ae49c86cfda18f53c61f90e95e1d1de1c7c7c3b033` |
| lex.50.50.esen.s2t.bin | `e2610211d3b9577d012638fe7e7e74ed7b4b708ce96b9e792e67c282a6492daa` |
| vocab.esen.spm | `5ae254fa9b15aa182e70fd2a6186b1333c63a29a48043a9224c6aa4fcac058ad` |
