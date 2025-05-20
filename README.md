# RoadRunneR-Block-Cipher
_**Project Goals**_

The main objective of this project is the implementation of RoadRunneR, a bitslice block cipher designed for 8-bit CPUs. RoadRunneR distinguishes itself through its efficiency, low memory usage, and high security against differential and linear attacks.

Key features that make it exceptional:

**1)** Bitslice implementation: Minimizes memory usage by avoiding look-up tables and improves performance.

**2)** Proven security: The algorithm features a high number of active S-boxes, ensuring resistance to cryptographic attacks.

**3)** Efficiency: RoadRunneR is lightweight and efficient, making it ideal for resource-constrained applications.

_**RoadRunneR Design**_

RoadRunneR is a Feistel-type block cipher with a 64-bit block size and 128-bit key length. The encryption is based on a 4-round SPN structure and includes initial and final whitening, enhancing the system's security. The design follows the hierarchy described below.

![image](https://github.com/user-attachments/assets/31f2c567-46b3-44d6-b79f-8c938f86d0de)

_**S-Box Layer**_

The S-Box (Substitution Box) is a critical component in cryptographic algorithms, responsible for introducing non-linearity and confusion into the ciphertext. The S-Box takes a 4-bit input and converts it to a 4-bit output based on a predefined substitution table shown below:

![image](https://github.com/user-attachments/assets/05cecb10-212f-4640-b156-3c619aa562ea)

_**Diffusion Layer**_
