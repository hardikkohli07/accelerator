# AES-128 Hardware Crypto Accelerator Verification

A comprehensive **UVM-based verification environment** for an **AES-128 hardware cryptographic accelerator**, featuring constrained-random verification, Register Abstraction Layer (RAL), DPI-C golden model integration, functional coverage, and protocol-aware register verification.

## Overview

This project verifies a synthesizable AES-128 RTL implementation supporting both **encryption** and **decryption** operations. The verification environment was developed using **SystemVerilog** and **UVM**, leveraging a **C-based AES golden reference model** through **DPI-C** for cycle-accurate and bit-accurate output comparison.

The verification methodology focuses on functional correctness, register programming, protocol compliance, reset behavior, and corner-case validation using coverage-driven verification.

---

## Features

- ✅ UVM testbench with reusable verification components
- ✅ C golden reference model integrated using SystemVerilog DPI-C
- ✅ Automated checking of **10,000+ constrained-random transactions**
- ✅ Bit-accurate RTL vs. software model comparison
- ✅ APB-based register interface verification
- ✅ UVM Register Abstraction Layer (RAL)
- ✅ Functional coverage collection
- ✅ Scoreboard-based automated checking
- ✅ Reset and error condition verification
- ✅ Corner-case and control sequence validation

---

## RTL Architecture

The DUT is an AES-128 cryptographic engine consisting of the following major modules:

```
aes.v                 Top-level AES Core
├── keysched.v        AES Key Expansion
├── subbytes.v        SubBytes Transformation
├── sbox.v            AES S-Box
├── mixcolum.v        MixColumns Transformation
├── word_mixcolum.v   Word-level MixColumns
├── byte_mixcolum.v   Byte-level MixColumns
└── timescale.v
```

The design implements the standard AES datapath, including:

- Key Expansion
- SubBytes
- ShiftRows
- MixColumns
- AddRoundKey

with support for both encryption and decryption modes.

---

## Verification Architecture

```
                 +-------------------------+
                 |        UVM Test         |
                 +-----------+-------------+
                             |
                    Sequence / Virtual Seq
                             |
                     +-------v-------+
                     |   Sequencer   |
                     +-------+-------+
                             |
                     +-------v-------+
                     |    Driver     |
                     +-------+-------+
                             |
                     +-------v-------+
                     |      DUT      |
                     +-------+-------+
                             |
                     +-------v-------+
                     |    Monitor    |
                     +-------+-------+
                             |
              +--------------+---------------+
              |                              |
      Functional Coverage             Scoreboard
                                             |
                           DPI-C AES Golden Model
```

---

## Verification Components

### Driver

- Drives APB register transactions
- Programs encryption/decryption configuration
- Loads plaintext, ciphertext, and keys
- Starts AES operations

### Monitor

- Observes APB transactions
- Captures DUT outputs
- Sends transactions to the scoreboard

### Scoreboard

- Invokes the C-based AES reference model through DPI-C
- Compares RTL outputs against the software reference
- Reports mismatches automatically

### Register Model (RAL)

Implemented using the UVM Register Abstraction Layer to model:

- Configuration registers
- Control registers
- Status registers
- Data registers
- Key registers

The RAL model enables:

- Frontdoor register access
- Register mirroring
- Prediction
- Register reset verification

---

## Functional Coverage

Coverage models were developed to verify:

- Encryption mode
- Decryption mode
- Key programming
- Reset behavior
- APB register accesses
- Control sequences
- AES operation completion
- Corner-case register values
- Error scenarios

Cross coverage was used to ensure comprehensive validation across different operating modes and control combinations.

---

## Verification Flow

1. Generate constrained-random AES transactions
2. Program DUT registers through APB
3. Execute AES operation
4. Compute expected output using the DPI-C golden model
5. Compare RTL output against the reference model
6. Collect functional coverage
7. Report pass/fail automatically

---

## Technologies Used

| Category | Tools / Languages |
|----------|-------------------|
| Verification | SystemVerilog |
| Methodology | UVM |
| Register Verification | UVM RAL |
| Software Reference | C |
| Interface | SystemVerilog DPI-C |
| Protocol | APB |
| Coverage | Functional Coverage |
| Checking | Scoreboard |

---

## Verification Results

- Verified **10,000+ constrained-random AES transactions**
- Achieved automated RTL vs. golden model comparison
- Validated register programming sequences
- Verified reset and initialization behavior
- Tested encryption and decryption functionality
- Exercised protocol corner cases and error conditions
- Coverage-driven verification of configuration space

---

## Repository Structure

```
rtl/
│── aes.v
│── keysched.v
│── subbytes.v
│── sbox.v
│── mixcolum.v
│── word_mixcolum.v
│── byte_mixcolum.v

verification/
│── apb_agent/
│── env/
│── scoreboard/
│── sequences/
│── tests/
│── ral/
│── coverage/

dpi/
│── aes_reference.c

README.md
```

---

## Future Improvements

- Add AES-192 and AES-256 support
- Integrate assertion-based verification (SVA)
- Add fault injection tests
- Improve coverage closure with additional corner cases
- Automate regression using scripting (Tcl/Python)

---

## Resume Highlights

- Verified an AES-128 cryptographic accelerator using a **C-based golden reference model** integrated through **SystemVerilog DPI-C**.
- Automated validation across **10,000+ constrained-random encryption/decryption transactions** with bit-accurate RTL comparison.
- Developed a **UVM Register Abstraction Layer (RAL)** over a custom APB wrapper for register verification.
- Built a **coverage-driven verification environment** including scoreboards, monitors, drivers, sequences, and functional coverage to verify control sequencing, reset handling, and corner-case behavior.
