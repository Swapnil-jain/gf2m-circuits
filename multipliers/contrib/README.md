# GF(2^m) field multipliers

Model: AND + XOR fan-in 2, polynomial basis. Method: keep the FP19 product set, merge the reduced output map, and re-synthesise with tools/linear_opt.py (paar/bp/rnbp). Sweep tools/depth.py. tools/window_sat.py found no local improvement. Baselines use tools/naive_reduction.py.

| field | polynomial | record | ours (total = AND+XOR) | depth | sha256 (12) | file | status |
|---|---|---|---|---|---|---|---|
| GF(2^9) | x^9+x^4+1 (0x211) | none | 136 = 54+82 | 7 | 1dd6f01bc71a | f9_d7.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). below the M(9)+naive-reduction baseline by 6 |
| GF(2^9) | x^9+x^4+1 (0x211) | none | 144 = 54+90 | 6 | 66a78d059c4a | f9_d6.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). depth-6 variant |
| GF(2^10) | x^10+x^3+1 (0x409) | none | 172 = 52+120 | 8 | c09e79e866ad | f10_d8.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). equals the baseline. no gain claimed |
| GF(2^11) | x^11+x^2+1 (0x805) | none | 199 = 78+121 | 8 | b78e46259382 | f11_d8.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). below the M(11)+naive-reduction baseline by 7 |
| GF(2^128) GHASH | x^128+x^7+x^2+x+1 | none found (author gives M(128) only) | 11972 = 3888+8084 | 20 | 74e3fe5bd998 | ghash_base.slp | verified symbolically. equals the baseline. no gain claimed |
| GF(2^12) | x^12+x^3+1 (0x1009) | 207 = 81+126, d7 (VerifyHash `gf4096_1230_207_d7.slp`, 2026-12-11, DOI `10.5281/zenodo.25080640`); 210 = 78+132, d17 (`final_f12.slp`) | 207 = 81+126 | 7 | 9d92d434860b | f12_d7.slp | verified (independent reproduction of VerifyHash 207g/d7; local search, no minimality claim). 6/12 outputs at depth 6 (avg 6.50 vs 6.75 in VerifyHash). FP19 `s_12` 81-AND product set + merged 0x1009 reduction; matches M(12)=207 & layered floor 207. −3 total gates & −10 depth vs `circuits/final_f12.slp` (+3 AND / −6 XOR trade-off). Depth 6 impossible for this rank-81 81-AND decomposition + 2-input XOR post-layer (c11 Kraft sum 45/32 = 1.40625 > 1) |
| GF(2^7) | x^7+x^3+1 (0x89) | 83 = 32+51, d6 (`final_f73_d6.slp`); CMT 85 = 40+45, d5 (`slp_730.txt`) | 81 = 32+49 | 6 | 470d368151c4 | f73_d6.slp | verified (local search, no minimality claim). Distinct 32-AND product set (18/32 overlap with `final_f73_d6.slp`), matches M(7)=81 & layered floor 81. −2 XOR vs `circuits/final_f73_d6.slp` at same 32 AND & max depth 6; −4 total gates vs CMT `slp_730.txt` at +1 depth (both Pareto-optimal). Depth 5 impossible for this rank-32 32-AND decomposition + 2-input XOR post-layer (c5 Kraft sum 19/16 = 1.1875 > 1) |

Verification commands, run from multipliers:

    python3 -I tools/verify.py contrib/circuits/f9_d7.slp --field 0x211 --controls 12
    python3 -I tools/verify.py contrib/circuits/f9_d6.slp --field 0x211 --controls 12
    python3 -I tools/verify.py contrib/circuits/f10_d8.slp --field 0x409 --controls 12
    python3 -I tools/verify.py contrib/circuits/f11_d8.slp --field 0x805 --controls 12
    python3 -I tools/verify.py contrib/circuits/ghash_base.slp --field 0x100000000000000000000000000000087 --controls 3
    python3 -I tools/verify.py contrib/circuits/f12_d7.slp --field 0x1009 --controls 12
    python3 -I tools/verify.py contrib/circuits/f73_d6.slp --field 0x89 --controls 12

Baseline commands and results: `python3 -I tools/naive_reduction.py 0x211 126` gives 142. `python3 -I tools/naive_reduction.py 0x409 154` gives 172. `python3 -I tools/naive_reduction.py 0x805 186` gives 206.

Run the included builders from `multipliers/`, for example: `python3 -I contrib/scripts/build_field.py --m 9 --poly 0x211 --out /tmp/f9.slp`. They use `tools/` by a path relative to the script.

Timings (one core per job): build_field 507 s / 755 s / 1003 s for m=9/10/11. GHASH naive merge 200 s (verify 193 s). Depth sweep about 500 s per field. Window SAT: m=9 1900 windows, 1892 UNSAT at w−1, 0 hits. m=10 1361 windows, 1342 UNSAT, 0 hits. m=11 1609 windows, 1602 UNSAT, 0 hits. Verification: 1.2 s / 1.3 s / 1.4 s for m=9/10/11. GHASH about 3 minutes total.
