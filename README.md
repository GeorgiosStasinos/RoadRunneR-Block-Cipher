# RoadRunneR-Block-Cipher
This is an independent implementation of the **RoadRunneR** block cipher, based on the paper:  
["RoadRunneR: A Small And Fast Bitslice Block Cipher for Low Cost 8-bit Processors"](https://eprint.iacr.org/2015/906.pdf)

⚠️ **Note 1:** This is a research implementation. For commercial use, verify patent status. 

⚠️ **Note 2:** The code is not working properly,something is off. 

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

In the code implementation, the input is a 4-bit vector and the output is also a 4-bit vector. The mapping is done using a case statement, where each possible 4-bit input value is mapped to the corresponding value in the table. For example, the input "0000" maps to "0000", "0001" maps to "1000", and so on, up to "1111" which maps to "1010". The S-Box is designed to be efficient and secure, ensuring the ciphertext resists cryptographic attacks.

_**Diffusion Layer**_

The Diffusion Layer in RoadRunneR is another critical component that ensures small changes in the input propagate throughout the entire state, strengthening the cipher's resistance to differential and linear attacks. Its main function is to mix bits within each byte, increasing the complexity of the encryption process. The Diffusion Layer applies a bitwise XOR operation to three adjacent bits, effectively spreading changes to multiple positions. This design ensures a high branching number (BN = 4), meaning each bit affects at least four others, making cryptanalysis significantly harder. By ensuring that each active bit affects multiple others throughout the rounds, the Diffusion Layer enhances security while maintaining low computational overhead, making it ideal for lightweight cryptography applications. The implementation of the Diffusion Layer takes an 8-bit input and converts it to an 8-bit output. The process involves performing XOR operations between successive outputs within a process statement to produce the final result.

_**Feistel Round**_

The Feistel Round is a fundamental component of RoadRunneR, responsible for applying confusion and diffusion in each encryption round. The round operation consists of three main steps: the S-Box Layer, the Diffusion Layer, and the key mixing step, all contributing to enhanced security against cryptanalysis. The S-Box Layer provides non-linearity by replacing 4-bit blocks of the right half of the input with predefined values, increasing resistance to differential and linear attacks. Next, the Diffusion Layer spreads bit changes throughout the byte using simple XOR operations, ensuring each bit affects multiple positions within the state. Finally, the round key is XORed with the transformed right half to introduce round-dependent randomness. The Feistel structure swaps the left and right halves in each round, ensuring that after multiple rounds, every input bit affects the entire state. Designed for lightweight cryptography, this structure allows RoadRunneR to maintain strong security properties while remaining efficient for hardware implementation. The Feistel Round entity consists of inputs: left_in and right_in, which are 32-bit and split the 64-bit input in half, as well as the round key which is used for encryption. The outputs are left_out and right_out, representing the final code results.

_**Control Unit**_

The ControlUnit manages the encryption process in the RoadRunneR cryptographic algorithm. It operates as a Finite State Machine (FSM) that controls the Feistel rounds, manages the key schedule, and determines when the encryption process is complete. Its inputs include clk, reset, start, and any other components needed for the Feistel to function. Essentially, the Control Unit implements the timing of each Feistel Round. Similar to previous components, a testbench has been created to provide clear results for correct code implementation.

_**Key Schedule**_

The Key Schedule in RoadRunneR is responsible for generating round keys from a 128-bit master key. Each encryption round requires a unique 32-bit round key, which is produced through XOR-based transformations. This design ensures that different encryption rounds use different keys, improving security by preventing key predictability. The Key Schedule follows a lightweight design optimized for efficiency while ensuring strong key mixing. The approach used in this implementation involves bitwise XOR operations for key generation, similar to key expansion in other lightweight cryptographic algorithms. The input is the 128-bit master key, and the output is 384-bit round keys, consisting of 12 32-bit keys to be used in higher-level code.

_**RoadRunneR Implementation**_

The RoadRunneR_Top module serves as the top of the hierarchy and completes the RoadRunneR algorithm, combining the key schedule and control unit to perform encryption. The encryption process consists of a Feistel structure with 12 rounds, where each round applies confusion (S-Box Layer), diffusion (bit mixing), and key mixing (XOR with the round key). The Key Schedule generates the necessary round keys from the 128-bit master key, while the control unit executes the Feistel rounds sequentially. Below are the results from a testbench created to present the outputs.

_**Conclusions**_

The implementation of RoadRunneR demonstrated that a lightweight block cipher can offer high security and efficiency, making it ideal for constrained computing environments. With proper design of the S-Box Layer, Diffusion Layer, and Key Schedule, the algorithm maintains strong resistance to cryptanalytic attacks.
