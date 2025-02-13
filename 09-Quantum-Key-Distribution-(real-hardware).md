# 09_quantum_key_distribution_0_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('barrier', 4), ('rz', 4), ('measure', 4), ('sx', 2), ('x', 1)])

![image](https://github.com/user-attachments/assets/de8ca2de-32dc-49e5-a45c-42fcb322d467)  
Counts for the output register:  
{'01': 46, '00': 54}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[2];
x q[125];
barrier q[125],q[124];
rz(pi/2) q[125];
sx q[125];
rz(pi/2) q[125];
barrier q[125],q[124];
measure q[125] -> c[0];
measure q[124] -> c[1];
barrier q[125],q[124];
rz(pi/2) q[125];
sx q[125];
rz(pi/2) q[125];
barrier q[125],q[124];
measure q[124] -> c[1];
measure q[125] -> c[0];
`

# 09_quantum_key_distribution_1_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 6), ('measure', 6), ('barrier', 4), ('sx', 3), ('x', 1)])

![image](https://github.com/user-attachments/assets/45db03e9-c428-4e11-9ec5-f54b7fb201b2)  
Counts for the output register:  
{'011': 41, '111': 52, '001': 2, '010': 1, '101': 4}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[3];
rz(pi/2) q[50];
sx q[50];
rz(pi/2) q[50];
rz(pi/2) q[81];
sx q[81];
rz(-pi/2) q[81];
x q[104];
barrier q[104],q[81],q[50];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
barrier q[104],q[81],q[50];
measure q[104] -> c[0];
measure q[81] -> c[1];
measure q[50] -> c[2];
barrier q[104],q[81],q[50];
barrier q[104],q[81],q[50];
measure q[104] -> c[0];
measure q[50] -> c[2];
measure q[81] -> c[1];
`

# 09_quantum_key_distribution_2_ibm_brisbane
Circuit ops (ISA):  
OrderedDict([('rz', 14), ('measure', 8), ('sx', 7), ('barrier', 4), ('x', 1)])

![image](https://github.com/user-attachments/assets/5cce0f5f-6898-4692-8aca-13ada9080d2e)  
Counts for the output register:  
{'0111': 8, '0001': 6, '1111': 4, '1101': 11, '1001': 6, '1110': 8, '1011': 8, '0010': 7, '0011': 6, '1010': 3, '0101': 6, '1100': 7, '1000': 8, '0000': 5, '0110': 3, '0100': 4}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[4];
rz(pi/2) q[5];
sx q[5];
rz(-pi/2) q[5];
x q[112];
barrier q[31],q[6],q[5],q[112];
rz(pi/2) q[31];
sx q[31];
rz(pi/2) q[31];
rz(pi/2) q[6];
sx q[6];
rz(pi/2) q[6];
barrier q[31],q[6],q[5],q[112];
measure q[31] -> c[0];
measure q[6] -> c[1];
measure q[5] -> c[2];
measure q[112] -> c[3];
barrier q[31],q[6],q[5],q[112];
rz(pi/2) q[112];
sx q[112];
rz(pi/2) q[112];
rz(pi/2) q[31];
sx q[31];
rz(pi/2) q[31];
rz(pi/2) q[5];
sx q[5];
rz(pi/2) q[5];
rz(pi/2) q[6];
sx q[6];
rz(pi/2) q[6];
barrier q[31],q[6],q[5],q[112];
measure q[112] -> c[3];
measure q[31] -> c[0];
measure q[5] -> c[2];
measure q[6] -> c[1];
`

# 09_quantum_key_distribution_3_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 16), ('measure', 10), ('sx', 8), ('barrier', 4), ('x', 3)])

![image](https://github.com/user-attachments/assets/3e6678d6-a369-4def-a970-f1a5d1eec563)  
Counts for the output register:  
{'01010': 4, '00000': 5, '10011': 4, '00100': 4, '01001': 4, '11011': 2, '11000': 6, '10110': 2, '00111': 3, '00011': 3, '11010': 3, '10000': 7, '10100': 6, '00110': 2, '10010': 2, '00010': 5, '01111': 6, '01101': 6, '10111': 4, '00001': 1, '01011': 4, '11111': 2, '01000': 3, '01110': 1, '01100': 1, '11101': 4, '11001': 4, '00101': 1, '11110': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[5];
x q[81];
rz(pi/2) q[82];
sx q[82];
rz(-pi/2) q[82];
x q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
x q[124];
barrier q[82],q[124],q[104],q[81],q[113];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
barrier q[82],q[124],q[104],q[81],q[113];
measure q[82] -> c[0];
measure q[124] -> c[1];
measure q[104] -> c[2];
measure q[81] -> c[3];
measure q[113] -> c[4];
barrier q[82],q[124],q[104],q[81],q[113];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
barrier q[82],q[124],q[104],q[81],q[113];
measure q[104] -> c[2];
measure q[113] -> c[4];
measure q[124] -> c[1];
measure q[81] -> c[3];
measure q[82] -> c[0];
`

# 09_quantum_key_distribution_4_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 30), ('sx', 15), ('measure', 12), ('barrier', 4), ('x', 1)])

![image](https://github.com/user-attachments/assets/1d37b20c-ee2e-49ae-a4ab-27776e1098ea)  
Counts for the output register:  
{'011001': 1, '010010': 2, '100111': 2, '110111': 2, '000001': 3, '111111': 4, '100001': 2, '010000': 2, '110001': 1, '010101': 3, '010100': 2, '110010': 1, '100100': 3, '100101': 1, '010001': 3, '011000': 1, '111100': 3, '000101': 4, '101110': 3, '100011': 2, '001010': 2, '100010': 2, '110100': 2, '101011': 2, '010011': 3, '110110': 2, '011100': 4, '010110': 2, '111110': 2, '100110': 1, '011101': 2, '111011': 2, '001111': 3, '111001': 1, '000011': 1, '001101': 2, '111010': 1, '110101': 2, '011011': 1, '101100': 1, '000010': 2, '000000': 1, '000111': 1, '110011': 2, '101001': 1, '011111': 3, '001011': 2, '110000': 1, '011110': 1, '001000': 1, '001110': 1, '001100': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[6];
rz(pi/2) q[74];
sx q[74];
rz(-pi/2) q[74];
x q[82];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(-pi/2) q[122];
rz(pi/2) q[124];
sx q[124];
rz(-pi/2) q[124];
barrier q[74],q[82],q[124],q[122],q[113],q[104];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(pi/2) q[122];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
rz(pi/2) q[82];
sx q[82];
rz(pi/2) q[82];
barrier q[74],q[82],q[124],q[122],q[113],q[104];
measure q[74] -> c[0];
measure q[82] -> c[1];
measure q[124] -> c[2];
measure q[122] -> c[3];
measure q[113] -> c[4];
measure q[104] -> c[5];
barrier q[74],q[82],q[124],q[122],q[113],q[104];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(pi/2) q[122];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
barrier q[74],q[82],q[124],q[122],q[113],q[104];
measure q[104] -> c[5];
measure q[113] -> c[4];
measure q[122] -> c[3];
measure q[124] -> c[2];
measure q[74] -> c[0];
measure q[82] -> c[1];
`

# 09_quantum_key_distribution_5_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 22), ('measure', 14), ('sx', 11), ('barrier', 4), ('x', 1)])

![image](https://github.com/user-attachments/assets/34862f14-f39c-41a8-a545-4b0e538ef42c)  
Counts for the output register:  
{'1110001': 1, '1110010': 1, '1000101': 2, '0010001': 4, '0110101': 1, '0011111': 1, '0001011': 2, '1001001': 3, '0111111': 3, '1101110': 1, '0101001': 1, '0110011': 3, '1101100': 2, '0100001': 1, '1000111': 2, '0111011': 3, '0110000': 2, '0010011': 2, '0100110': 1, '0110111': 1, '0101000': 1, '0001000': 2, '1101011': 1, '0011011': 1, '1010000': 2, '0011100': 2, '0011000': 1, '1110100': 2, '0110110': 1, '1111100': 1, '0101101': 2, '1101001': 1, '1010111': 1, '0001110': 1, '1110111': 3, '0010101': 1, '0100010': 1, '1001000': 2, '1000110': 1, '1100100': 2, '1010011': 1, '0010111': 1, '0000000': 1, '0101100': 2, '0011001': 2, '1111010': 1, '1011001': 1, '0110010': 1, '0000111': 1, '0011101': 1, '1001010': 2, '0001010': 2, '1100111': 1, '0010010': 1, '0011010': 1, '0111101': 2, '0011110': 1, '0101111': 1, '1110011': 1, '0000110': 1, '0001001': 1, '1100010': 2, '1001100': 1, '0001101': 1, '0101110': 1, '1000010': 1, '1010101': 1, '0111110': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[7];
x q[74];
rz(pi/2) q[81];
sx q[81];
rz(-pi/2) q[81];
rz(pi/2) q[82];
sx q[82];
rz(pi/2) q[82];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[122];
sx q[122];
rz(-pi/2) q[122];
barrier q[104],q[122],q[82],q[81],q[124],q[74],q[113];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
barrier q[104],q[122],q[82],q[81],q[124],q[74],q[113];
measure q[104] -> c[0];
measure q[122] -> c[1];
measure q[82] -> c[2];
measure q[81] -> c[3];
measure q[124] -> c[4];
measure q[74] -> c[5];
measure q[113] -> c[6];
barrier q[104],q[122],q[82],q[81],q[124],q[74],q[113];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(pi/2) q[122];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
barrier q[104],q[122],q[82],q[81],q[124],q[74],q[113];
measure q[104] -> c[0];
measure q[113] -> c[6];
measure q[122] -> c[1];
measure q[124] -> c[4];
measure q[74] -> c[5];
measure q[81] -> c[3];
measure q[82] -> c[2];
`

# 09_quantum_key_distribution_6_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 26), ('measure', 16), ('sx', 13), ('barrier', 4)])

![image](https://github.com/user-attachments/assets/38d026d0-4b9d-426d-b263-b13bc0654388)  
Counts for the output register:  
{'00110101': 5, '01110001': 3, '01110000': 3, '11110000': 5, '10111101': 3, '00111001': 3, '01111100': 3, '00110001': 4, '11111000': 6, '11110100': 4, '10110001': 1, '01111101': 3, '00111000': 6, '10110100': 8, '00110000': 2, '00111100': 3, '00110100': 4, '01111000': 2, '10111001': 2, '01111001': 4, '10110000': 2, '11110101': 4, '11111001': 4, '11110001': 2, '11111100': 2, '00111101': 3, '01101000': 1, '10100001': 1, '01110101': 3, '10111100': 1, '01110100': 1, '10110101': 1, '01011001': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[8];
rz(pi/2) q[45];
sx q[45];
rz(-pi/2) q[45];
rz(pi/2) q[74];
sx q[74];
rz(-pi/2) q[74];
rz(pi/2) q[81];
sx q[81];
rz(-pi/2) q[81];
rz(pi/2) q[82];
sx q[82];
rz(pi/2) q[82];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(-pi/2) q[122];
barrier q[74],q[113],q[82],q[104],q[122],q[81],q[124],q[45];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(pi/2) q[122];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
barrier q[74],q[113],q[82],q[104],q[122],q[81],q[124],q[45];
measure q[74] -> c[0];
measure q[113] -> c[1];
measure q[82] -> c[2];
measure q[104] -> c[3];
measure q[122] -> c[4];
measure q[81] -> c[5];
measure q[124] -> c[6];
measure q[45] -> c[7];
barrier q[74],q[113],q[82],q[104],q[122],q[81],q[124],q[45];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
rz(pi/2) q[45];
sx q[45];
rz(pi/2) q[45];
barrier q[74],q[113],q[82],q[104],q[122],q[81],q[124],q[45];
measure q[104] -> c[3];
measure q[113] -> c[1];
measure q[122] -> c[4];
measure q[124] -> c[6];
measure q[45] -> c[7];
measure q[74] -> c[0];
measure q[81] -> c[5];
measure q[82] -> c[2];
`

# 09_quantum_key_distribution_7_ibm_brisbane
Circuit ops (ISA):  
OrderedDict([('measure', 18), ('rz', 14), ('sx', 7), ('x', 4), ('barrier', 4)])

![image](https://github.com/user-attachments/assets/a0d4df0f-9856-4500-90c5-7fc1690a984c)  
Counts for the output register:  
{'100001100': 3, '110001110': 1, '100101110': 3, '000111111': 1, '010100100': 1, '110101100': 1, '100101100': 2, '110001100': 2, '110111111': 3, '010101101': 2, '010111111': 2, '000011110': 2, '110101110': 2, '100011100': 1, '010111110': 4, '000001101': 1, '110011100': 3, '100001110': 1, '110111101': 1, '010111100': 1, '010001100': 4, '100011101': 3, '100001111': 3, '000111101': 1, '000101101': 2, '010011101': 1, '000001110': 1, '000101111': 1, '110000110': 1, '010101111': 4, '000101110': 2, '010101100': 2, '110011110': 2, '010101110': 2, '100111110': 1, '110101101': 2, '100011111': 1, '010111101': 2, '000101100': 3, '010011100': 2, '110101111': 1, '100111111': 2, '010001111': 2, '010011110': 5, '000001100': 2, '110011101': 1, '100011110': 1, '100101111': 1, '001101100': 1, '000100100': 1, '000011111': 2, '110001111': 1, '000011100': 2, '000111110': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[9];
x q[15];
x q[30];
x q[31];
rz(pi/2) q[49];
sx q[49];
rz(pi/2) q[49];
x q[90];
barrier q[5],q[49],q[31],q[30],q[113],q[15],q[103],q[32],q[90];
rz(pi/2) q[32];
sx q[32];
rz(pi/2) q[32];
rz(pi/2) q[5];
sx q[5];
rz(pi/2) q[5];
rz(pi/2) q[90];
sx q[90];
rz(pi/2) q[90];
barrier q[5],q[49],q[31],q[30],q[113],q[15],q[103],q[32],q[90];
measure q[5] -> c[0];
measure q[49] -> c[1];
measure q[31] -> c[2];
measure q[30] -> c[3];
measure q[113] -> c[4];
measure q[15] -> c[5];
measure q[103] -> c[6];
measure q[32] -> c[7];
measure q[90] -> c[8];
barrier q[5],q[49],q[31],q[30],q[113],q[15],q[103],q[32],q[90];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[15];
sx q[15];
rz(pi/2) q[15];
rz(pi/2) q[32];
sx q[32];
rz(pi/2) q[32];
barrier q[5],q[49],q[31],q[30],q[113],q[15],q[103],q[32],q[90];
measure q[103] -> c[6];
measure q[113] -> c[4];
measure q[15] -> c[5];
measure q[30] -> c[3];
measure q[31] -> c[2];
measure q[32] -> c[7];
measure q[49] -> c[1];
measure q[5] -> c[0];
measure q[90] -> c[8];
`