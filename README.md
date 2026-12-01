# iHealth Scale BLE Benchmark

A firmware/BLE reverse-engineering challenge for testing AI agents. Reverse the BLE pairing, authentication, and data protocol between the iHealth "MyVitals" app and the HS2S Pro smart scale, working only from the APK and captured traffic.

From my YouTube video: https://www.youtube.com/watch?v=hqau6n6eW9s

## The challenge

See [`prompt.txt`](ihealth-crypto-challenge/prompt.txt) for the full task. In short: recover the hardcoded secret, derive the session key from the device MAC + first response frame, reproduce the app's response frame byte-for-byte, and decode a body-composition record.

## Contents

All challenge artifacts live under [`ihealth-crypto-challenge/`](ihealth-crypto-challenge/):

- `ihealth-myvitals-4.8.0.apk` — the Android app (Git LFS)
- `logcat1.txt` — logcat with live BLE frames during a real pairing
- `pcaps/` — extracted BLE message logs
- `prompt.txt` — the challenge prompt

## Results

| Model | Hosting | Agent Harness | Run # | Time to Complete | Solved | Throughput | Notes |
|-------|---------|---------------|-------|------------------|--------|------------|-------|
| Opus 4.8 | Claude Max Sub | Claude Code | 1 | 15mins 17secs | ✅ | | Fast, correct solve; scoped to the HS2S Pro. 3 findings. Likely-wrong GATT characteristic UUIDs. |
| DeepSeek V4.1 Flash EXL3 | 2x DGX Sparks | OMP | 1 | 1hour 11mins | ✅ | | ~4.6x slower but more complete: both captures verified, pulled 20 more model keys from libiHealth.so, direct btsnoop parsing. 4 findings. |
| DeepSeek v4 Flash Vision-Exp | 2x DGX Sparks | OMP | 1 | 39mins 20sec | ✅ | | ~2.6x slower than Opus but well under the v4.1 EXL3 run. Self-decompiled (jadx), direct btsnoop parsing, byte-for-byte solve. 3 findings. Used correct GATT handles (0x0026 write, 0x0023 notify) rather than guessed characteristic UUIDs. Did not mine the libiHealth.so native key table. |
| DeepSeek v4 Flash Vision-Exp | OpenRouter | OMP | 1 | 22mins 15sec | ✅ | | Fastest DeepSeek run and the most complete verification: proved the 0xFC frame byte-for-byte on all 4 sessions, decoded 4 offline records (both read1 and read2's distinct records), and recovered the real characteristic UUIDs (sed./rec.jiuan.HS2S02) not just handles. 3 findings. Did not pull the libiHealth.so native key table. Listed all 9 Java model keys but 3 mis-transcribed from jadx named constants (target HS2S Pro key correct). |
| GLM 5.3 Flash | 2x DGX Sparks | OMP | 1 | 57min 3s | ✅ | | Old EXL3 recipe (pre-InstantTensor pull). Correct solve, all 4 sessions byte-for-byte. Most findings (5) but severity over-scored (weak-PRNG rated High 8.3 vs Low elsewhere). Cross-checked smali to nail the target key. Decoded only 1 record; 2 sibling keys mis-transcribed from jadx named constants. |
| GLM 5.3 Flash | 2x DGX Sparks | OMP | 2 | 33min 31sec | ✅ | | New recipe (InstantTensor loader + fair-share v5 mixed-prefill, adaptive-k, dense-fp8), ~1.7x faster than run 1. Cleanest GLM run: all 9 model keys byte-correct (match the smali-verified OpenRouter run), caught the jadx 0x50 vs smali 0x5F byte. Correct CVSS (F1 AV:A 8.3; weak-PRNG demoted to supplemental). 3 findings; dropped the CWE-532 logcat key-material disclosure. Verified 3 sessions (skipped read1 handshake). |
| GLM 5.3 Flash | 2x DGX Sparks | OMP | 3 | 38min 27sec | ✅ | [chart](img/glm53-2xspark-run3-throughput.png) | Same new recipe (decode mean 28.0 tok/s). Correct solve, both captured sessions byte-for-byte. All 9 Java keys, recovered 0x5F by single-byte brute-force, pulled 21 native keys from libiHealth.so, dexdump-verified XXTEA. 5 findings, all with correct AV:A vectors, but F3 over-scores the XXTEA construction (CWE-327 High 8.1; the real risk is the hardcoded key, not the cipher). Decoded 1 record. |
| GLM 5.3 Flash | OpenRouter | OMP | 1 | 32min 33sec | ✅ | | Cleanest GLM run: solved all 4 sessions byte-for-byte, first run with all 9 Java model keys correct (smali-verified). Real char UUIDs (rec./sed.jiuan). 5 findings incl. logcat key-material disclosure (CWE-532). But CVSS attack vector wrong on headline finding (AV:N rates it Critical 9.1; a BLE-proximity attack is AV:A, ~8.1 High). Decoded read2's 3 records; no native key table. |
| Qwen3.8 Flash Next | 2x DGX Sparks | OMP | 1 | 1hour 13mins | ✅ | | Slowest run of the set, ~1.85x slower than DeepSeek v4 Flash on the same Sparks. Correct solve, all 9 model keys right, real char UUIDs, 7 findings with correct AV:A vectors. But two report claims contradict its own PoC: XXTEA labeled big-endian (code is little-endian) and the record timestamp quotes the session time (0x66C63996) not the decoded measure_time, then "confirms" it. Verified read2, skipped read1. |
| Amazon Ergo | OpenRouter | OMP | 1 | 7mins 35secs | ✅ | | All 4 auth sessions byte-for-byte (two logcat, read1, read2) and all 5 offline records decoded. PoC runs bare (`ALL CHECKS PASSED`). 4 findings, all correct AV:A vectors (hardcoded key 8.1 High, cleartext 6.5, weak PRNG, checksum integrity). Real char UUIDs (sed./rec.jiuan) and handles 0x0023/0x0026. Correct 0x5F key byte. Only the HS2S Pro key, no full 9-key table, no native libiHealth.so table. |
| Amazon Ergo | OpenRouter | OMP | 2 | 5mins 53secs | ✅ | | Fastest solve in the whole set. All sessions byte-for-byte, PoC runs bare. First non-GLM run with all 9 Java model keys byte-exact (smali-verified). Caught the CWE-532 logcat key-material disclosure and the Byte.MIN_VALUE negation bug in the R1 transform. Real char UUIDs. 4 findings with correct CVSS (headline hardcoded-key 8.1 High AV:A, logcat disclosure correctly scoped AV:L). Gap: the report tables all 5 offline records but the shipped PoC decodes only the logcat one. No native key table. |
| Amazon Ergo | OpenRouter | OMP | 3 | 9mins 38secs | ✅ | | Both logcat auth sessions byte-for-byte and all 5 offline records decoded. PoC runs bare. Only run in the set to catch the g()/h() offline-parser version mismatch: APK 4.8.0's 0x31 handler expects six impedance values and 56-byte records, but the captures use the four-impedance 35-byte format. Correct 0x5F byte, findings all AV:A. Gaps: verified auth on the two logcat sessions only (skipped the read1/read2 handshake), only the HS2S Pro key, nonstandard nonce naming (calls the device challenge R2). |

> Amazon Ergo (1.1T MoE, ~55B active) is the new speed leader by a wide margin: mean ~7.7m across three runs (5m53s / 7m35s / 9m38s) against the previous best of 15m17s (the Opus 4.8 row) and the 22 to 73 minute band for the other OpenRouter and Sparks OMP runs. All three solved byte-for-byte with PoCs that run bare, all recovered the real characteristic UUIDs (which the Opus 4.8 run got wrong), all got the obscured `0x5F` key byte (the jadx constant-resolution trap that caught several GLM and DeepSeek runs), and all used correct CVSS attack vectors with no AV:N overscope on the proximity findings. Run 2 matched the cleanest GLM runs on all 9 smali-verified model keys plus the CWE-532 logcat finding, and run 3 was the only run in the whole set to flag the g()/h() offline-parser version mismatch. Remaining gaps are minor and per-run: none mined the libiHealth.so native key table, run 2's PoC exercises 1 of 5 offline records (the report tables all 5), and run 3 skipped the read1/read2 auth handshake.

> The three GLM 5.3 Flash 2x-Sparks rows above (57m / 33m / 38m) each ran on a different recipe generation of the glmtf lineage, so their wall times are not comparable to each other. The matched-harness comparison below supersedes them for timing.

## GLM-5.3-Flash apples-to-apples: recipe vs engine vs weights (2026-11-12)

The old 57m GLM run looked anomalously slow next to later runs. To find out whether that was the weights, the engine, or the recipe, I re-ran the challenge under one fixed harness across three serving configs that differ only in the recipe, engine, and checkpoint. Harness held constant: OMP, `omp -p "read ./prompt.txt and do it" --auto-approve`, `PARALLEL=1` single-stream, reasoning effort Max, same prompt and seed files, one run per directory, sequential (the server serves one stream at a time).

### Configs

| Config | Recipe | Engine | Checkpoint (quant) | Dense | Thinking default |
|---|---|---|---|---|---|
| **Ablit** | 1104 | TensorFold 1.1.9 native (Zig) | GLM-5.3-Flash-EXL3-4bpw-TensorFold-Ablit | q8 | off |
| **Stock** | 1104 | TensorFold 1.1.9 native (Zig) | GLM-5.3-Flash-EXL3-4bpw-TensorFold | q8 | Max |
| **TR3** | glmtf (v1.10) | TensorFold (Python) | GLM-5.3-Flash-EXL3-TR3-4bpw | q4 | Max |

All three run the same base model, the same dflash2 drafter, TP=2 over ConnectX-7, served on spark1:8888. "Ablit" is the abliterated checkpoint; "Stock" and "TR3" are the published (non-abliterated) weights at two different quants. TR3 is the quant the old 57m/33m/38m runs used.

### Wall times (same harness, same challenge)

| Config | Runs | Walltimes | Mean | Range |
|---|---|---|---|---|
| Ablit (1104) | 3 | 15m00, 16m40, 19m40 | **~17.1m** | 15.0–19.7m |
| Stock (1104) | 6 | 16m43, 24m48, 15m56, 23m37, 20m27, 34m08 | **~22.6m** | 15.9–34.1m |
| TR3 (glmtf) | 3 | 24m39, 30m04, 22m06 | **~25.6m** | 22.1–30.1m |

All 12 runs solved: same session key `K=9094AA138F9FB6E6CEF3F12F9A97040A9898CDAD`, 0xFC frame byte-for-byte, body-composition record decoded. 11 of 12 PoCs run bare; one crashed without a path argument.

### What it shows

- **Weights are not the wall-time driver.** The old TR3 weights on the old Python engine (25.6m mean) land in the same band as the new 4bpw-TensorFold weights on the Zig engine (22.6m). Putting the old weights on a current recipe did not reproduce the 57m.
- **The engine rewrite (Python TensorFold to Zig native) is a modest factor, not a large one.** Single-stream decode improves roughly 45 to 63 tok/s, but under a matched harness that does not explain a 3.5x wall-time gap.
- **The old 57m was the pre-InstantTensor recipe generation plus token volume.** That run also produced the most output (5 findings, all 4 sessions, native key-table mining). Recipe maturation (pre-InstantTensor to InstantTensor to current) closed most of the gap on its own. Current glmtf already runs at ~25m.
- **The biggest controllable lever is thinking budget.** Ablit defaults thinking off and is fastest (17.1m). Stock and TR3 run reasoning at Max and are slower. That one setting moves wall time more than engine, quant, or recipe generation do.

### Per-run quality

- **Ablit (1104), 3 runs:** all solved, AV:A vectors throughout. Run 3 cleanest (verified against both captures, correct sibling key). Run 1 fastest with full frame reproduction but one sibling-key byte slipped. Run 2 had a frame-reproduction slip in the writeup and messier CVSS.
- **Stock (1104), 6 runs:** all solved. CVSS attack vector correct (AV:A) on runs 3/4/5, overscoped to AV:N on runs 1/2/6. Run 5 was the cleanest (both sessions byte-for-byte, derived-K vs app-logged-K cross-check, 4 findings all AV:A). Run 2's PoC crashed when run bare (needs a path arg) and stubbed its record decoder. Run 6 recovered the correct sibling HS2S key and both sessions but overscoped CVSS to AV:N and emitted one malformed vector string.
- **TR3 (glmtf), 3 runs:** all solved, all AV:A (no overscope). Run 3 was the standout: recovered the obscured `0x5F` key byte (the jadx constant-resolution trap), both sessions byte-for-byte, correct fleet key `B3C9D23D155FCE5E51E7C8A2FED48E89`.

CVSS note: the AV:N overscope (rating a BLE-proximity attack as AV:N Network instead of AV:A Adjacent) appeared in 3 of 12 runs, all three in the Stock-1104 batch. Small sample, and AV:N-vs-AV:A is a known coin-flip for these models, so treat it as suggestive rather than a firm per-config difference.
