# Holodratic

Deterministic software you can inspect down to the instruction — **[holodratic.com](https://holodratic.com)** | **kris@holodratic.com**

Holodratic builds portable, **0-FP / 0-divq / 0-malloc** C++17 systems primitives, bare-`Init` **Lean 4.14.0** formal proofs (zero `sorry`, zero external axioms), and fail-closed CI verification gates.

## Public Repositories

| Repository | Overview | Local Verification |
| --- | --- | --- |
| [**Lean_on_me**](https://github.com/holodratic/Lean_on_me) | Pure bare-Init Lean 4.14.0 integer and bitvector formal proofs (zero sorry, zero external axioms, zero Mathlib). | `lean proofs/IntegerBounds.lean` |
| [**Kernel_Sanders**](https://github.com/holodratic/Kernel_Sanders) | Deterministic 0-FP, 0-divq, 0-malloc C++17 bare-metal arithmetic and bitwise kernels audited via objdump -d CI. | `g++ -O3 -std=c++17 -mno-sse -mno-avx -shared -fPIC src/deterministic_primitives.cpp -o /tmp/kernel.so` |
| [**Residue_4U**](https://github.com/holodratic/Residue_4U) | Zero-FP, zero-division Small-Moduli RNS ({3, 5, 7, 11}, M=1155) C++17 library paired with bare-Init Lean 4.14.0 CRT proofs. | `g++ -O3 -std=c++17 -mno-sse -mno-avx -shared -fPIC src/small_moduli_rns.cpp -o /tmp/residue_4u.so` |
| [**Belnap_Time**](https://github.com/holodratic/Belnap_Time) | Belnap 4-valued logic bilattice utilities plus fail-closed CI gates for Lean 4 proof-theater and objdump 0-FP/0-divq ISA audits. | `python3 -m py_compile belnap_time/bilattice.py gates/lean_proof_theater_gate.py gates/isa_zero_div_gate.py tests/test_belnap.py` |

Explore the live interactive workbench at **[holodratic.com](https://holodratic.com)**.
