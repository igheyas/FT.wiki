The Fourier Transform takes a signal from the time domain (what happens over time) to the frequency domain (what frequencies are inside).

Let’s look at the formula for the Fourier Transform (sometimes called the Fourier distribution in older or more physics-based contexts):
<img width="1658" height="572" alt="image" src="https://github.com/user-attachments/assets/ce12e96e-98da-4dfb-9baf-e555a0da8df4" />
<img width="1508" height="464" alt="image" src="https://github.com/user-attachments/assets/d0b29eb4-4b5d-4642-a659-4d8f1ac42a1e" />
<img width="1604" height="644" alt="image" src="https://github.com/user-attachments/assets/ae374fe9-7cff-4562-a979-586653ca9b47" />
<img width="1750" height="954" alt="image" src="https://github.com/user-attachments/assets/80f14b7d-bbb3-41ad-9636-f1956fd9380e" />

✅ Fourier Transform checks which frequencies are in the signal
✅ And how much each one contributes

We’re turning a signal into a kind of recipe:
"Take a little of 10 Hz, a lot of 60 Hz, some 120 Hz…"

🌟 YES! That’s beautifully said.

<img width="1050" height="190" alt="image" src="https://github.com/user-attachments/assets/e76dbf57-a84d-4f86-88a5-334615f70fd4" />

✅ It checks which frequencies are in the signal
✅ And how much each one contributes

We’re turning a signal into a kind of recipe:
"Take a little of 10 Hz, a lot of 60 Hz, some 120 Hz…"

<img width="1300" height="404" alt="image" src="https://github.com/user-attachments/assets/5463a3ee-c46c-432e-be3c-9e004bf6e367" />

#### Question for you:
Before we take the Fourier Transform — what do you think it will show?
What frequency will it detect?

Let’s predict first. 😊

<img width="1596" height="670" alt="image" src="https://github.com/user-attachments/assets/fe1737de-917d-4162-98c7-0019991a939d" />

<img width="1262" height="180" alt="image" src="https://github.com/user-attachments/assets/69bf5115-dff7-4580-9151-19769ca15480" />
<img width="1254" height="914" alt="image" src="https://github.com/user-attachments/assets/f249bbbe-bcb7-4532-b356-e05534e8e5f3" />
<img width="1358" height="354" alt="image" src="https://github.com/user-attachments/assets/0bbd181f-6914-4014-8d17-034282ae862d" />

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.fft import fft, fftfreq

# Time settings
Fs = 1000  # Samples per second
T = 1 / Fs  # Time step
t = np.arange(0, 1, T)  # 1 second

# Time-domain signal: cosine wave at 5 Hz
x = np.cos(2 * np.pi * 5 * t)

# Fourier Transform
N = len(t)
X = fft(x)
freqs = fftfreq(N, T)

# Use only positive frequencies
X_mag = 2.0 / N * np.abs(X[:N // 2])
freqs_pos = freqs[:N // 2]

# Plot time domain
plt.figure(figsize=(12, 4))
plt.subplot(1, 2, 1)
plt.plot(t, x)
plt.title("Time Domain")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")

# Plot frequency domain
plt.subplot(1, 2, 2)
plt.stem(freqs_pos, X_mag, basefmt=" ")
plt.title("Frequency Domain")
plt.xlabel("Frequency (Hz)")
plt.ylabel("Magnitude")
plt.xlim(0, 20)

plt.tight_layout()
plt.show()

```
This will show:

📈 A cosine wave in the time domain.

🎯 Two spikes in the frequency domain at 5 Hz and -5 Hz (mirrored, but we show just the positive half).


<img width="1254" height="736" alt="image" src="https://github.com/user-attachments/assets/e0af5629-d797-45b4-b198-249d8fdf468a" />

Great question! 🤔 The array you're seeing looks like it has 4 columns, but that’s just how it's displayed — not how the data is actually stored.

### What’s going on?
Python (specifically NumPy) is printing a 1D array (just a single list of values), but to make it easier to read, it wraps the output into columns that fit on your screen.

👉 So even though it looks like 4 columns, it’s still just:


x=[1.0, 0.9995, 0.9980, …]
—a long row of values representing the cosine wave sampled over time.

If you want to check the actual shape of the array, you can run:

```python
x.shape
```
<img width="360" height="134" alt="image" src="https://github.com/user-attachments/assets/f2a7010c-1bfd-47f7-bb24-f1f7692c3ee7" />

<img width="1120" height="704" alt="image" src="https://github.com/user-attachments/assets/4ff831fc-6d27-4961-ae7c-122e8e1a5bd4" />

Great! 🎯 You’re looking at the array of frequencies that match each part of the Fourier Transform result.

Let’s explain what’s happening:

### What is freqs?
It’s an array of frequency values (in Hz) that line up with the Fourier coefficients in the FFT result.

So if:

- You sampled the signal at 1000 samples/sec (which you did ✅),

- And you collected 1000 samples (1 second of data),

Then the FFT gives you 1000 values back — each one representing a different frequency component.

<img width="1622" height="562" alt="image" src="https://github.com/user-attachments/assets/65f3f215-7db8-4272-9496-82cf61120594" />

⚠️ Important Note:
Some of these frequencies are negative (like −1 Hz, −2 Hz, …), but they’re not shown here yet. FFT puts them in the second half of the array. You’d see them if you didn’t slice the FFT.

That’s why we usually only look at the positive half for real signals.

💯 YES — you're absolutely right!

This freqs array just tells you:

🔢 Which frequencies each FFT output value corresponds to

But to know:

🎚️ How much of each frequency is present in the signal

—you need to look at the magnitude of the FFT values.

So we need both:
freqs: tells us the labels (like 0 Hz, 1 Hz, 2 Hz, …)

|X| or np.abs(X): tells us the strength of each frequency

##### Let’s say:

```python
X = fft(x)
mag = np.abs(X)

```

<img width="1220" height="774" alt="image" src="https://github.com/user-attachments/assets/2a77fe11-00ab-479a-9091-ff464eb6a478" />

<img width="1316" height="616" alt="image" src="https://github.com/user-attachments/assets/ade6916e-9b9c-45d8-bd5d-d8c903ffe07a" />

## Why do we see nonzero values elsewhere?
Because:

- Computers use floating-point math, and can't represent zero exactly all the time

- Even though the true answer has only 5 Hz, you still get tiny wiggles elsewhere — just numerical noise

<img width="2230" height="730" alt="image" src="https://github.com/user-attachments/assets/df55bdce-3d10-4c32-967c-c138f41ecb01" />

<img width="1330" height="918" alt="image" src="https://github.com/user-attachments/assets/71bf8bbd-4d07-426f-9956-2521157b1b2c" />
<img width="1148" height="686" alt="image" src="https://github.com/user-attachments/assets/1107e764-d0bb-4784-95d8-93df46159eae" />
<img width="1512" height="814" alt="image" src="https://github.com/user-attachments/assets/b1627b6d-2871-4811-9fa3-5bbc622c2bdd" />
<img width="1342" height="534" alt="image" src="https://github.com/user-attachments/assets/c7a50c84-2c74-487f-84f1-f70bf6ce3f3c" />

---
<img width="1774" height="952" alt="image" src="https://github.com/user-attachments/assets/34b26a65-ae30-419e-bec3-ca67bdef0ac5" />
<img width="1192" height="798" alt="image" src="https://github.com/user-attachments/assets/3d4fd75c-a1f9-4707-a787-6036edab8163" />
<img width="1570" height="846" alt="image" src="https://github.com/user-attachments/assets/b648a623-c368-4377-829c-5466700e1e96" />
<img width="976" height="744" alt="image" src="https://github.com/user-attachments/assets/655a3ba4-afaf-4c63-a30f-291248fb81d3" />
<img width="1182" height="284" alt="image" src="https://github.com/user-attachments/assets/3fd2cf85-970d-43d6-9331-0cf80282e1dd" />
<img width="1110" height="906" alt="image" src="https://github.com/user-attachments/assets/53ad37cc-9c9b-4abe-a4f8-e4d29abb12a4" />

# STFT
Yes! 🎉 The Short-Time Fourier Transform (STFT) is the next level — perfect for signals that change over time, like speech or music.

Let’s build the idea together.

You already know:
Fourier Transform tells us what frequencies are in the signal

But it loses when they happen

🤔 Why is that a problem?
Imagine hearing this sound:

🎵 “Low note… pause… high note!”

The regular Fourier Transform would just say:

“There’s low and high frequency” — but not when each happened!

STFT idea:
🪟 “Look at a small window of the signal, then take the Fourier Transform.”

We slide a window along the signal, step by step, and get a new Fourier Transform each time. This shows:

🕒 Time vs Frequency — like a little movie of changing frequencies.

<img width="1364" height="958" alt="image" src="https://github.com/user-attachments/assets/5ce41f83-e4a4-4e37-8c3c-c54353f9d504" />
<img width="1652" height="702" alt="image" src="https://github.com/user-attachments/assets/bc899d90-5f1c-4dd1-b440-521a77013a32" />
<img width="1110" height="718" alt="image" src="https://github.com/user-attachments/assets/96816236-a0a7-4ed0-a05d-0b4b5cf19364" />

## Want to see it in Python now? I’ll walk you through it!
We'll:

- Make a signal that changes over time

- Slide a window

- Take FFTs

- Plot a spectrogram (that’s the STFT picture!)
--
<img width="1310" height="822" alt="image" src="https://github.com/user-attachments/assets/a6ecc98e-42d1-435e-8c9a-5ac0f662766a" />
<img width="1592" height="1046" alt="image" src="https://github.com/user-attachments/assets/93c683f5-193c-4e2a-8294-c7b89bf40b63" />
<img width="1696" height="170" alt="image" src="https://github.com/user-attachments/assets/85aca4ec-81c5-463a-b922-4248c03f02cc" />

---
Here’s the full code:
- Make a signal that changes over time

- Slide a window

- Take FFTs

- Plot a spectrogram (that’s the STFT picture!)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import stft

# Sampling settings
fs = 1000  # Samples per second
T = 2      # Total time in seconds
t = np.linspace(0, T, int(fs*T), endpoint=False)

# A signal that changes: 5 Hz sine, then 20 Hz sine
x = np.concatenate([
    np.sin(2 * np.pi * 5 * t[:len(t)//2]),
    np.sin(2 * np.pi * 20 * t[len(t)//2:])
])

# STFT
f, time_bins, Zxx = stft(x, fs=fs, nperseg=256, noverlap=128)
Z_magnitude = np.abs(Zxx)

# Plot spectrogram
plt.figure(figsize=(10, 4))
plt.pcolormesh(time_bins, f, Z_magnitude, shading='gouraud')
plt.title('STFT Spectrogram')
plt.ylabel('Frequency [Hz]')
plt.xlabel('Time [sec]')
plt.colorbar(label='Magnitude')
plt.tight_layout()
plt.show()

```

🔍 This will show:

- Low frequencies at first (5 Hz)

- Then a switch to higher frequencies (20 Hz)

- You’ll see the change over time — that’s what makes STFT special.

## Output

<img width="1198" height="954" alt="image" src="https://github.com/user-attachments/assets/0a9c14a4-017d-4c08-b05f-0fff59d24912" />

<img width="1536" height="740" alt="image" src="https://github.com/user-attachments/assets/7a4f87eb-3a6a-47b4-9ad8-be600e546ee0" />

<img width="1438" height="698" alt="image" src="https://github.com/user-attachments/assets/9cf0396f-8604-4f75-88f1-a06f675259ee" />

💡 What is a Fourier coefficient?
It’s a number that tells you:

🧠 How much of a certain frequency is in the signal?
🎛️ And what phase (shift) that frequency has?

It’s the result of projecting your signal onto a sine/cosine (or complex exponential) of a certain frequency.

Example:
If your signal has a 5 Hz wave inside it, and you take the Fourier Transform:

The Fourier coefficient at 5 Hz will be big (like 300 + 0j)

It means: this signal has strong 5 Hz energy

If the coefficient is small (like 0.00001 + 0j), the signal barely contains that frequency.

The coefficient is complex:

Magnitude → how strong

Angle (phase) → how shifted in time

<img width="1296" height="662" alt="image" src="https://github.com/user-attachments/assets/2f4a0643-ea80-4703-9c54-25cc44c3f5c8" />
<img width="1060" height="690" alt="image" src="https://github.com/user-attachments/assets/2c41c304-cd96-4617-853d-a0b59c62a88a" />
<img width="1186" height="722" alt="image" src="https://github.com/user-attachments/assets/39381195-8071-44cd-9fb7-f72f6f3f3a07" />
<img width="1624" height="612" alt="image" src="https://github.com/user-attachments/assets/883b4f5b-ca05-44e8-9f5f-ab637ace5192" />
<img width="970" height="408" alt="image" src="https://github.com/user-attachments/assets/afe72e72-5e5f-42c9-9e16-2ea9c415165a" />
<img width="1006" height="98" alt="image" src="https://github.com/user-attachments/assets/af628a54-43a9-4c02-83ce-efb871ec741b" />
<img width="1212" height="658" alt="image" src="https://github.com/user-attachments/assets/692e59f2-225e-45de-ae22-6c74973895df" />
<img width="1854" height="714" alt="image" src="https://github.com/user-attachments/assets/62cdbc43-c46e-4f85-b4d1-d69035ac9c15" />
<img width="1100" height="636" alt="image" src="https://github.com/user-attachments/assets/5c378588-34ba-4fbe-a9a6-2b864132b259" />
<img width="1382" height="362" alt="image" src="https://github.com/user-attachments/assets/cffb35c1-f571-43ba-8a33-f340b2d83f06" />

```python
#Import math Library
import math

#fReturn the arc tangent of different numbers
print (math.atan(0/-1))
```

<img width="694" height="260" alt="image" src="https://github.com/user-attachments/assets/c5a522bd-7b1d-485d-b43d-b95e63184930" />
<img width="1680" height="820" alt="image" src="https://github.com/user-attachments/assets/8a9dfb8a-5422-484b-a64f-c31d688b091c" />
<img width="1608" height="762" alt="image" src="https://github.com/user-attachments/assets/49e2fcae-f1b5-4bfc-861f-10f614556ecd" />

```python
#Import math Library
import math

#fReturn the arc tangent of different numbers
print (math.atan2(0,-1))
```

<img width="736" height="268" alt="image" src="https://github.com/user-attachments/assets/d866f545-d3ab-4181-a990-9819c759cca6" />

<img width="1650" height="1054" alt="image" src="https://github.com/user-attachments/assets/b999d21f-4689-42f1-be43-6aed86e13a1f" />
<img width="1202" height="834" alt="image" src="https://github.com/user-attachments/assets/d77dfec8-576e-43f0-bf7a-e5b2bd6eab21" />
<img width="1370" height="608" alt="image" src="https://github.com/user-attachments/assets/509f7ae9-283a-4305-839c-03e7e5612ad4" />

# Other Outputs of STFT
<img width="974" height="538" alt="image" src="https://github.com/user-attachments/assets/b3820545-95f1-4963-af83-8be67ce0ff27" />

<img width="1334" height="834" alt="image" src="https://github.com/user-attachments/assets/9574cb3a-efe6-470f-ad1b-b65efa978218" />
<img width="1112" height="712" alt="image" src="https://github.com/user-attachments/assets/0e268d20-0fe3-4fc6-ae7d-a2bfc2e020c3" />
<img width="900" height="184" alt="image" src="https://github.com/user-attachments/assets/0d16f984-2ba0-4efc-8314-7917ba014c9d" />

```python
f, t, Zxx = stft(x, fs=1000, nperseg=256)

```
<img width="1264" height="520" alt="image" src="https://github.com/user-attachments/assets/4de548ac-2651-4b53-aff3-003104ad650a" />
<img width="1204" height="526" alt="image" src="https://github.com/user-attachments/assets/9c3eb566-03b3-4178-89fc-eeb9b42a5389" />
<img width="1050" height="190" alt="image" src="https://github.com/user-attachments/assets/fe399dcd-3fc4-4f49-b278-b5f96db83f64" />
📍 Why isn’t t = 0, 1, 2, 3…?
That’s because t is showing time in seconds, not sample number.

You sampled at:

```python
fs = 1000  # samples per second

```
<img width="1224" height="594" alt="image" src="https://github.com/user-attachments/assets/5709aaf0-79da-484c-a671-745d866f1240" />

✅ Code to check the size of any array:

```python
print(x.shape)    # shape of x (time signal)
print(f.shape)    # number of frequency bins
print(t.shape)    # number of time steps in STFT
print(Zxx.shape)  # rows = frequencies, cols = time steps

```

<img width="718" height="122" alt="image" src="https://github.com/user-attachments/assets/596c6f3a-6bd1-4cc2-9b5e-a33b92e02c69" />
<img width="1428" height="696" alt="image" src="https://github.com/user-attachments/assets/3f9b7d16-b466-43c6-97fc-dfc1f1abc7cd" />
<img width="1430" height="918" alt="image" src="https://github.com/user-attachments/assets/b0a71d0e-e40a-48fb-9eaf-8d670698618f" />
<img width="1358" height="806" alt="image" src="https://github.com/user-attachments/assets/c1b66026-0c78-4093-a0cb-dfbc04c0074a" />

<img width="1864" height="782" alt="image" src="https://github.com/user-attachments/assets/a7dd53d9-324e-4db7-9855-8a1c448cb574" />
