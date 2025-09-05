## System Architecture

### Transmitter
1. Bit Generator → Random bit sequence
2. QPSK Modulator → Map bits to constellation
3. IFFT → Convert to time domain
4. Cyclic Prefix Addition → Prevent ISI
5. Parallel-to-Serial → Output OFDM symbols

### Receiver
1. Serial-to-Parallel → Group samples
2. Cyclic Prefix Removal → Clean symbol
3. FFT → Back to frequency domain
4. QPSK Demodulator → Recover bits
5. BER Checker → Compare transmitted vs received bits
