<img width="1476" height="615" alt="image" src="https://github.com/user-attachments/assets/3fd04134-4136-4c6d-9122-fdac6ddc0720" /># ASK
# Aim
Write a simple Python program for the modulation and demodulation of ASK and FSK.
# Tools required
# Program
```

import numpy as np
import matplotlib.pyplot as plt

# Parameters
fs = 1000
bit_rate = 10
T = 1
f_carrier = 50
f0 = 30
f1 = 60

# Generate time vector
t = np.linspace(0, T, int(fs*T), endpoint=False)

# Generate Binary Message Signal
bits = np.array([1, 0, 1, 1, 0, 1, 0, 0, 1, 0])

bit_duration = fs // bit_rate
message_signal = np.repeat(bits, bit_duration)

# Carrier Signal
carrier = np.sin(2 * np.pi * f_carrier * t)


# ---------------- ASK MODULATION ----------------

# Binary 1 -> Carrier present
# Binary 0 -> No carrier

ask_signal = message_signal * carrier


# ASK DEMODULATION

ask_demodulated = np.zeros(len(bits))

for i in range(len(bits)):
    start = i * bit_duration
    end = start + bit_duration

    segment = ask_signal[start:end]
    reference = carrier[start:end]

    ask_demodulated[i] = np.sum(segment * reference)

decoded_ask = (ask_demodulated > 0).astype(int)


# ---------------- FSK MODULATION ----------------

# Binary 0 -> Frequency f0
# Binary 1 -> Frequency f1

fsk_signal = np.zeros(len(t))

for i in range(len(bits)):
    start = i * bit_duration
    end = start + bit_duration

    fsk_signal[start:end] = np.sin(
        2 * np.pi * (f1 if bits[i] == 1 else f0)
        * t[start:end]
    )


# FSK DEMODULATION

decoded_fsk = []

for i in range(len(bits)):
    start = i * bit_duration
    end = start + bit_duration

    segment = fsk_signal[start:end]

    ref0 = np.sin(2 * np.pi * f0 * t[start:end])
    ref1 = np.sin(2 * np.pi * f1 * t[start:end])

    corr0 = np.sum(segment * ref0)
    corr1 = np.sum(segment * ref1)

    if corr1 > corr0:
        decoded_fsk.append(1)
    else:
        decoded_fsk.append(0)

decoded_fsk = np.array(decoded_fsk)


# Display Results
print("Original Bits:       ", bits)
print("ASK Demodulated Bits: ", decoded_ask)
print("FSK Demodulated Bits: ", decoded_fsk)


# ---------------- PLOTTING ----------------

plt.figure(figsize=(12, 12))

# 1. Message Signal
plt.subplot(5, 1, 1)
plt.plot(t, message_signal, color='blue')
plt.title("Original Message Signal")
plt.ylabel("Amplitude")
plt.grid(True)

# 2. Carrier Signal
plt.subplot(5, 1, 2)
plt.plot(t, carrier, color='green')
plt.title("Carrier Signal")
plt.ylabel("Amplitude")
plt.grid(True)

# 3. ASK Modulated Signal
plt.subplot(5, 1, 3)
plt.plot(t, ask_signal, color='red')
plt.title("ASK Modulated Signal")
plt.ylabel("Amplitude")
plt.grid(True)

# 4. FSK Modulated Signal
plt.subplot(5, 1, 4)
plt.plot(t, fsk_signal, color='purple')
plt.title("FSK Modulated Signal")
plt.ylabel("Amplitude")
plt.grid(True)

# 5. Demodulated Bits
plt.subplot(5, 1, 5)
plt.step(np.arange(len(bits)), decoded_ask,
         label="ASK Decoded", marker='o', where='mid')
plt.step(np.arange(len(bits)), decoded_fsk,
         label="FSK Decoded", marker='x', where='mid')
plt.title("Demodulated Output")
plt.xlabel("Bit Index")
plt.ylabel("Bit Value")
plt.yticks([0, 1])
plt.legend()
plt.grid(True)

plt.tight_layout()
plt.savefig("ASK_FSK_Output.png", dpi=300)
plt.show()

```
# Output Waveform

<img width="1476" height="615" alt="image" src="https://github.com/user-attachments/assets/ac1bc356-2a66-4750-9891-f943a9ea8ac9" />
<img width="1479" height="571" alt="image" src="https://github.com/user-attachments/assets/5175db26-b716-477e-a249-27d9509779e1" />
<img width="1474" height="305" alt="image" src="https://github.com/user-attachments/assets/85c34759-1514-4385-afa8-dddeb92905e2" />

# Results
<img width="446" height="78" alt="image" src="https://github.com/user-attachments/assets/012fd845-066b-415a-a2d0-c1a2a6ee2903" />

```
# Hardware experiment output waveform.
