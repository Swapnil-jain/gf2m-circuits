# GF(2^m) field multipliers

Model: AND + XOR fan-in 2, polynomial basis. Method: keep the FP19 product set, merge the reduced output map, and re-synthesise with tools/linear_opt.py (paar/bp/rnbp). Sweep tools/depth.py. tools/window_sat.py found no local improvement. Baselines use tools/naive_reduction.py.

| field | polynomial | record | ours (total = AND+XOR) | depth | sha256 (12) | file | status |
|---|---|---|---|---|---|---|---|
| GF(2^9) | x^9+x^4+1 (0x211) | none | 136 = 54+82 | 7 | 1dd6f01bc71a | f9_d7.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). below the M(9)+naive-reduction baseline by 6 |
| GF(2^9) | x^9+x^4+1 (0x211) | none | 144 = 54+90 | 6 | 66a78d059c4a | f9_d6.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). depth-6 variant |
| GF(2^10) | x^10+x^3+1 (0x409) | none | 172 = 52+120 | 8 | c09e79e866ad | f10_d8.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). equals the baseline. no gain claimed |
| GF(2^11) | x^11+x^2+1 (0x805) | none | 199 = 78+121 | 8 | b78e46259382 | f11_d8.slp | verified. no dedicated published circuit found (Mastrovito formula count 2m²−1 is higher). below the M(11)+naive-reduction baseline by 7 |
| GF(2^128) GHASH | x^128+x^7+x^2+x+1 | none found (author gives M(128) only) | 11972 = 3888+8084 | 20 | 74e3fe5bd998 | ghash_base.slp | verified symbolically. equals the baseline. no gain claimed |
| GF(2^13) | x^13+x^4+x^3+x+1 (0x201B) | `circuits/final_f13.slp`: 283 = 94+189 (d=29) | 265 = 48+217 | 29 | a60cbc5e2079 | f13_265g_d29_48a.slp | verified (AD=1, reused=[]). −18g (−6.4%) vs `final_f13.slp`. XOR-compressed from VerifyHash 48-AND decomposition (348g = 48+300, −83g); no AND optimality claimed |
| GF(2^13) | x^13+x^4+x^3+x+1 (0x201B) | `circuits/final_f13.slp`: 283 = 94+189 (d=29) | 269 = 90+179 | 11 | f50c2f220e46 | f13_269g_d11.slp | verified (AD=1, reused=[]). low-depth variant: −14g, −18d vs `final_f13.slp` |
| GF(2^13) | x^13+x^4+x^3+x+1 (0x201B) | `circuits/final_f13.slp`: 283 = 94+189 (d=29) | 272 = 90+182 | 9 | b3e9794c7ae9 | f13_272g_d9.slp | verified (AD=1, reused=[]). depth-9 variant: −11g, −20d vs `final_f13.slp` |

Verification commands, run from multipliers:

    python3 -I tools/verify.py contrib/circuits/f9_d7.slp --field 0x211 --controls 12
    python3 -I tools/verify.py contrib/circuits/f9_d6.slp --field 0x211 --controls 12
    python3 -I tools/verify.py contrib/circuits/f10_d8.slp --field 0x409 --controls 12
    python3 -I tools/verify.py contrib/circuits/f11_d8.slp --field 0x805 --controls 12
    python3 -I tools/verify.py contrib/circuits/ghash_base.slp --field 0x100000000000000000000000000000087 --controls 3
    python3 -I tools/verify.py contrib/circuits/f13_265g_d29_48a.slp --field 0x201b --controls 12
    python3 -I tools/verify.py contrib/circuits/f13_269g_d11.slp --field 0x201b --controls 12
    python3 -I tools/verify.py contrib/circuits/f13_272g_d9.slp --field 0x201b --controls 12

Baseline commands and results: `python3 -I tools/naive_reduction.py 0x211 126` gives 142. `python3 -I tools/naive_reduction.py 0x409 154` gives 172. `python3 -I tools/naive_reduction.py 0x805 186` gives 206.

Run the included builders from `multipliers/`, for example: `python3 -I contrib/scripts/build_field.py --m 9 --poly 0x211 --out /tmp/f9.slp`. They use `tools/` by a path relative to the script.

Timings (one core per job): build_field 507 s / 755 s / 1003 s for m=9/10/11. GHASH naive merge 200 s (verify 193 s). Depth sweep about 500 s per field. Window SAT: m=9 1900 windows, 1892 UNSAT at w−1, 0 hits. m=10 1361 windows, 1342 UNSAT, 0 hits. m=11 1609 windows, 1602 UNSAT, 0 hits. Verification: 1.2 s / 1.3 s / 1.4 s for m=9/10/11. GHASH about 3 minutes total.
