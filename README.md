# BB84-QKD-Eavesdropper-Detector
# BB84 Quantum Key Distribution & Eavesdropper Detector

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/16oGpZWHvel36HU9J_HpT09a5Tiz4VElb)

A Qiskit simulation of the **BB84 quantum key distribution protocol**. Alice and Bob use it to build a shared secret key, and it **detects an eavesdropper (Eve)** from the errors her measurements cause.

*Quantum Computing Virtual Internship: Project 14 (Intermediate level), by **Muhammad Shafeeq***

---

## What it does

1. **Alice** encodes random bits in randomly chosen bases: Z (`|0⟩`, `|1⟩`) or X (`|+⟩`, `|−⟩`).
2. **Eve** (optional) runs an intercept–resend attack on a fraction `p_eve` of the qubits, using a real mid-circuit measurement.
3. **Bob** measures each qubit in his own random basis.
4. **Sifting:** Alice and Bob announce their bases publicly and keep only the positions where the bases match (about 50%).
5. **QBER check:** they sacrifice 25% of the sifted bits to estimate the Quantum Bit Error Rate. If it is above **11%** (the Shor–Preskill bound), they **abort**.
6. If the key is accepted, it is used as a **one-time pad** to encrypt a message.

Each key bit is a single-qubit circuit run with `shots = 1` (one photon per bit). Each session's 512 circuits go to the Qiskit Aer `SamplerV2` in a single batch.

![BB84 circuit with Eve](figures/full_circuit_eve.png)

## Results

| Scenario | Mean QBER | Verdict |
|---|---|---|
| Ideal channel, no Eve | 0.0% | ACCEPT |
| Noisy channel (2% gate + 2% readout error), no Eve | 3.7% | ACCEPT |
| Eve intercepts 50% | 11.7% | ABORT in 70% of runs |
| Eve intercepts 100% | 24.6% | ABORT (always) |
| Noisy channel + Eve 100% | 27.1% | ABORT (always) |

**Clean session:** 512 qubits were sent and 254 were sifted (49.6%). The QBER was 0%, and Alice's and Bob's 191-bit final keys were identical.

The QBER rises linearly with eavesdropping and matches the theory of 0.25 × `p_eve`:

![QBER vs p_eve](figures/qber_vs_peve.png)

Natural noise stays under the threshold, but an attack does not:

![Noise vs attack](figures/noise_vs_attack.png)

**One-time pad demo:** the message `QUANTUM SAFE` was encrypted with Alice's key and decrypted correctly with Bob's key.

## Run it

**Google Colab (easiest):** click the badge above. In the second cell, delete the `#` before `!pip install`, then choose **Runtime → Run all**.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook BB84_QKD_Eavesdropper_Detector.ipynb
```
The whole notebook runs in about 1–2 minutes on a laptop CPU. A fixed seed (`2026`) makes the results reproducible.

## Repository contents

| File | Description |
|---|---|
| `BB84_QKD_Eavesdropper_Detector.ipynb` | Full code, explanations and outputs |
| `BB84_QKD_Project.pptx` | Project presentation |
| `figures/` | Circuit diagrams and result charts |
| `requirements.txt` | Python dependencies |

## Tools

Python 3.10+, Qiskit 2.x, Qiskit Aer (SamplerV2, NoiseModel), NumPy, Matplotlib

## Limitations

- This is a simulation only. It does not model photon loss or multi-photon pulses.
- Only the intercept–resend attack is modelled.
- There is no error correction or privacy amplification, and the classical channel is assumed to be authenticated.

## References

- C. H. Bennett & G. Brassard, *Quantum cryptography: Public key distribution and coin tossing* (1984)
- P. W. Shor & J. Preskill, *Simple proof of security of the BB84 protocol* (2000)
- Qiskit Textbook: *Quantum Key Distribution*

## Acknowledgements

AI assistance (Claude) was used to help draft the code and documentation. I reviewed and ran all of it, and I can explain the implementation and results.
