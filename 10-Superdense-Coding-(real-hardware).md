# 10_superdense_coding_0_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 9), ('sx', 4), ('barrier', 3), ('ecr', 2), ('measure', 2), ('x', 1)])

![image](https://github.com/user-attachments/assets/71b69ed7-e2ea-4fce-8725-4f0194c5a6c1)  
Counts for the output register:  
{'01': 99, '00': 1}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[2];
rz(-pi) q[124];
sx q[124];
rz(-pi) q[124];
rz(pi/2) q[125];
sx q[125];
ecr q[125],q[124];
x q[125];
barrier q[125],q[124];
rz(pi) q[124];
barrier q[125],q[124];
rz(-pi/2) q[125];
rz(-pi) q[124];
sx q[124];
rz(-pi) q[124];
ecr q[125],q[124];
rz(pi/2) q[125];
sx q[125];
rz(-pi/2) q[125];
barrier q[125],q[124];
measure q[125] -> meas[0];
measure q[124] -> meas[1];
`

# 10_superdense_coding_1_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 30), ('sx', 16), ('ecr', 4), ('barrier', 3), ('measure', 3), ('x', 2)])

![image](https://github.com/user-attachments/assets/ffbf8304-4436-47f3-98e6-459fefaa89e8)  
Counts for the output register:  
{'011': 97, '001': 1, '010': 1, '111': 1}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[3];
rz(-pi/2) q[49];
sx q[49];
rz(-3.049985375386086) q[49];
rz(pi/2) q[50];
sx q[50];
rz(-1.0794343100525268) q[50];
sx q[50];
rz(-pi/2) q[50];
ecr q[49],q[50];
rz(-1.47918904859119) q[49];
sx q[49];
rz(-2.6859367159037664) q[49];
sx q[49];
rz(pi/2) q[49];
rz(-pi/2) q[50];
sx q[50];
rz(-2.0621583435372655) q[50];
rz(-pi/2) q[55];
sx q[55];
rz(-0.6517913534703528) q[55];
ecr q[55],q[49];
rz(-2.2225876802652493) q[55];
sx q[55];
rz(pi/2) q[55];
rz(-pi/2) q[49];
sx q[49];
rz(0.4556559376860254) q[49];
barrier q[50],q[49],q[55];
x q[49];
x q[55];
rz(pi) q[55];
barrier q[50],q[49],q[55];
rz(pi/2) q[55];
sx q[55];
rz(-2.626020678354209) q[55];
rz(-pi/2) q[49];
sx q[49];
rz(pi/2) q[49];
ecr q[55],q[49];
rz(-1.0552243515593163) q[55];
sx q[55];
rz(-pi/2) q[55];
rz(-pi) q[49];
sx q[49];
rz(-pi/2) q[49];
rz(-pi/2) q[50];
sx q[50];
rz(-pi/2) q[50];
ecr q[49],q[50];
rz(pi/2) q[49];
sx q[49];
rz(pi/2) q[49];
rz(-pi) q[50];
sx q[50];
barrier q[50],q[49],q[55];
measure q[50] -> meas[0];
measure q[49] -> meas[1];
measure q[55] -> meas[2];
`

# 10_superdense_coding_2_ibm_brisbane
Circuit ops (ISA):  
OrderedDict([('rz', 16), ('sx', 8), ('ecr', 6), ('x', 4), ('measure', 4), ('barrier', 3)])

![image](https://github.com/user-attachments/assets/34f18cf2-8709-43ea-a50d-6927719a3da2)  
Counts for the output register:  
{'0100': 4, '1111': 1, '1100': 88, '1110': 2, '1101': 3, '1000': 1, '1001': 1}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[4];
rz(pi/2) q[31];
sx q[31];
rz(-pi) q[32];
sx q[32];
rz(-pi) q[32];
ecr q[31],q[32];
x q[31];
rz(-pi/2) q[32];
rz(-pi) q[36];
sx q[36];
rz(-pi) q[36];
ecr q[32],q[36];
x q[32];
rz(-pi/2) q[36];
rz(-pi) q[51];
sx q[51];
rz(-pi) q[51];
ecr q[36],q[51];
x q[36];
barrier q[31],q[32],q[36],q[51];
x q[36];
barrier q[31],q[32],q[36],q[51];
rz(-pi/2) q[36];
rz(-pi/2) q[32];
rz(-pi/2) q[31];
rz(-pi) q[51];
sx q[51];
rz(-pi) q[51];
ecr q[36],q[51];
sx q[36];
ecr q[32],q[36];
sx q[32];
ecr q[31],q[32];
rz(pi/2) q[31];
sx q[31];
rz(-pi/2) q[31];
barrier q[31],q[32],q[36],q[51];
measure q[31] -> meas[0];
measure q[32] -> meas[1];
measure q[36] -> meas[2];
measure q[51] -> meas[3];
`

# 10_superdense_coding_3_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 32), ('sx', 16), ('ecr', 8), ('x', 5), ('measure', 5), ('barrier', 3)])

![image](https://github.com/user-attachments/assets/e76c1ade-3a14-471d-a8d7-9d60002bbdee)  
Counts for the output register:  
{'01001': 2, '11011': 77, '01011': 9, '10011': 1, '11000': 2, '11001': 2, '11010': 4, '11111': 2, '11101': 1}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[5];
rz(-pi/2) q[96];
sx q[96];
rz(-2.643071693628162) q[96];
sx q[96];
rz(pi/2) q[96];
rz(-pi/2) q[97];
sx q[97];
rz(-0.6517913534703528) q[97];
rz(-pi) q[109];
sx q[109];
rz(-pi) q[109];
rz(pi/2) q[113];
sx q[113];
rz(-pi) q[114];
sx q[114];
rz(-pi) q[114];
ecr q[113],q[114];
x q[113];
rz(-pi/2) q[114];
ecr q[114],q[109];
x q[114];
rz(-pi/2) q[109];
x q[109];
ecr q[109],q[96];
rz(-0.2301543055369395) q[96];
sx q[96];
rz(-1.9676224677460503) q[96];
sx q[96];
rz(-1.025803914424321) q[96];
ecr q[97],q[96];
rz(-2.2225876802652493) q[97];
sx q[97];
rz(pi/2) q[97];
rz(-pi/2) q[96];
sx q[96];
rz(0.4556559376860254) q[96];
barrier q[113],q[114],q[109],q[96],q[97];
x q[113];
x q[96];
rz(pi) q[96];
barrier q[113],q[114],q[109],q[96],q[97];
rz(-pi/2) q[97];
sx q[97];
rz(-1.9684651172242296) q[97];
rz(-pi/2) q[96];
sx q[96];
rz(pi/2) q[96];
ecr q[97],q[96];
rz(-0.3976687904293321) q[97];
sx q[97];
rz(pi/2) q[97];
rz(pi/2) q[96];
rz(-pi/2) q[109];
rz(-pi/2) q[114];
rz(-pi/2) q[113];
ecr q[109],q[96];
sx q[109];
ecr q[114],q[109];
sx q[114];
ecr q[113],q[114];
rz(pi/2) q[113];
sx q[113];
rz(-pi/2) q[113];
barrier q[113],q[114],q[109],q[96],q[97];
measure q[113] -> meas[0];
measure q[114] -> meas[1];
measure q[109] -> meas[2];
measure q[96] -> meas[3];
measure q[97] -> meas[4];
`

# 10_superdense_coding_4_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 38), ('sx', 21), ('ecr', 10), ('x', 7), ('measure', 6), ('barrier', 3)])

![image](https://github.com/user-attachments/assets/327ce604-4d11-4409-b5b5-9586b580ce3b)  
Counts for the output register:  
{'100001': 37, '000001': 5, '100000': 31, '010001': 4, '101101': 1, '101001': 3, '100011': 1, '100111': 1, '100010': 2, '110000': 1, '010011': 1, '111000': 2, '000000': 3, '001001': 2, '101000': 1, '010000': 3, '111001': 2}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[6];
rz(-pi/2) q[96];
sx q[96];
rz(-2.643071693628162) q[96];
sx q[96];
rz(pi/2) q[96];
rz(pi/2) q[97];
sx q[97];
rz(-0.944093066717052) q[97];
rz(-pi) q[98];
sx q[98];
rz(-pi) q[98];
rz(-pi) q[109];
sx q[109];
rz(-pi) q[109];
rz(pi/2) q[113];
sx q[113];
rz(-pi) q[114];
sx q[114];
rz(-pi) q[114];
ecr q[113],q[114];
x q[113];
rz(-pi/2) q[114];
ecr q[114],q[109];
x q[114];
rz(-pi/2) q[109];
x q[109];
ecr q[109],q[96];
rz(2.3813884761627975) q[96];
sx q[96];
rz(-0.6686303114646837) q[96];
sx q[96];
rz(-2.4516497246102933) q[96];
ecr q[97],q[96];
rz(0.6267032600778428) q[97];
sx q[97];
rz(-pi) q[97];
rz(pi/2) q[96];
sx q[96];
rz(-2.0367188685821134) q[96];
ecr q[97],q[98];
x q[97];
barrier q[113],q[114],q[109],q[96],q[97],q[98];
x q[98];
barrier q[113],q[114],q[109],q[96],q[97],q[98];
rz(-pi/2) q[96];
sx q[96];
rz(-pi/2) q[96];
rz(-pi/2) q[109];
rz(-pi/2) q[114];
rz(-pi/2) q[113];
x q[97];
rz(pi/2) q[98];
sx q[98];
rz(-3.138490089581989) q[98];
sx q[98];
rz(pi/2) q[98];
ecr q[97],q[98];
sx q[97];
rz(-pi) q[97];
ecr q[97],q[96];
rz(pi/2) q[97];
sx q[97];
rz(pi/2) q[97];
x q[96];
rz(-pi/2) q[96];
ecr q[109],q[96];
sx q[109];
ecr q[114],q[109];
sx q[114];
ecr q[113],q[114];
rz(pi/2) q[113];
sx q[113];
rz(-pi/2) q[113];
rz(pi/2) q[98];
sx q[98];
rz(-1.5738988908026998) q[98];
sx q[98];
rz(pi/2) q[98];
barrier q[113],q[114],q[109],q[96],q[97],q[98];
measure q[113] -> meas[0];
measure q[114] -> meas[1];
measure q[109] -> meas[2];
measure q[96] -> meas[3];
measure q[97] -> meas[4];
measure q[98] -> meas[5];
`

# 10_superdense_coding_5_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 71), ('sx', 44), ('ecr', 12), ('measure', 7), ('barrier', 3), ('x', 2)])

![image](https://github.com/user-attachments/assets/2112e851-5099-4b71-ab3d-805bdb934bd0)  
Counts for the output register:  
{'1110000': 18, '1010001': 7, '1111000': 2, '1111101': 2, '1110001': 9, '1010000': 19, '1101011': 1, '0010001': 1, '1101111': 1, '1111100': 3, '1010110': 1, '1110011': 3, '1010011': 2, '1011011': 2, '1000010': 2, '0010000': 2, '1110010': 1, '1100011': 1, '1010010': 1, '0111101': 1, '1011110': 1, '1110101': 1, '1100110': 1, '1010100': 2, '1011101': 5, '1101000': 1, '1011100': 4, '1001000': 1, '1111001': 1, '0011110': 1, '1011000': 1, '1001101': 1, '1011001': 1}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[7];
rz(-pi/2) q[41];
sx q[41];
rz(-0.6517913534703528) q[41];
rz(-pi/2) q[53];
sx q[53];
rz(-2.924282245962962) q[53];
rz(-pi/2) q[58];
sx q[58];
rz(-2.643071693628162) q[58];
sx q[58];
rz(pi/2) q[58];
rz(pi/2) q[59];
sx q[59];
rz(-0.944093066717052) q[59];
rz(-pi/2) q[60];
sx q[60];
rz(-2.643071693628162) q[60];
sx q[60];
rz(pi/2) q[60];
rz(-pi/2) q[71];
sx q[71];
rz(-2.830394861355467) q[71];
rz(-pi/2) q[77];
sx q[77];
rz(-2.812864082595837) q[77];
sx q[77];
rz(-pi/2) q[77];
ecr q[71],q[77];
rz(1.8819941190292226) q[71];
sx q[71];
rz(-pi) q[71];
ecr q[71],q[58];
rz(2.3813884761627975) q[58];
sx q[58];
rz(-0.6686303114646837) q[58];
sx q[58];
rz(-2.4516497246102933) q[58];
ecr q[59],q[58];
rz(pi/2) q[58];
sx q[58];
rz(-2.0367188685821134) q[58];
rz(-2.5148893935119503) q[59];
sx q[59];
ecr q[59],q[60];
rz(-1.7619199166743984) q[60];
sx q[60];
rz(-2.635316504180839) q[60];
sx q[60];
rz(0.1676258862635116) q[60];
ecr q[53],q[60];
rz(-1.3534859191680653) q[53];
sx q[53];
rz(-2.6859367159037664) q[53];
sx q[53];
rz(pi/2) q[53];
ecr q[41],q[53];
rz(-2.2225876802652493) q[41];
sx q[41];
rz(pi/2) q[41];
rz(-pi/2) q[53];
sx q[53];
rz(0.4556559376860254) q[53];
rz(-pi/2) q[60];
sx q[60];
rz(1.663044289048793) q[60];
rz(pi/2) q[77];
sx q[77];
rz(-2.812864082595837) q[77];
barrier q[77],q[71],q[58],q[59],q[60],q[53],q[41];
x q[53];
rz(pi) q[53];
x q[60];
barrier q[77],q[71],q[58],q[59],q[60],q[53],q[41];
rz(-pi/2) q[58];
sx q[58];
rz(-pi/2) q[58];
rz(pi/2) q[41];
sx q[41];
rz(-2.626020678354209) q[41];
rz(-pi/2) q[53];
sx q[53];
rz(pi/2) q[53];
ecr q[41],q[53];
rz(-1.0552243515593163) q[41];
sx q[41];
rz(-pi/2) q[41];
rz(-pi) q[53];
sx q[53];
rz(-pi/2) q[53];
rz(-pi/2) q[60];
sx q[60];
rz(-pi/2) q[60];
ecr q[53],q[60];
rz(pi/2) q[53];
sx q[53];
rz(pi/2) q[53];
sx q[60];
rz(0.9308111138988746) q[60];
sx q[60];
rz(-pi/2) q[60];
ecr q[59],q[60];
sx q[59];
ecr q[59],q[58];
rz(pi/2) q[59];
sx q[59];
rz(pi/2) q[59];
sx q[58];
rz(0.9308111138988746) q[58];
sx q[58];
rz(-pi/2) q[58];
ecr q[71],q[58];
sx q[71];
rz(pi/2) q[58];
sx q[58];
rz(-2.2107815396909185) q[58];
sx q[58];
rz(pi/2) q[58];
rz(pi/2) q[60];
sx q[60];
rz(-2.2107815396909185) q[60];
sx q[60];
rz(pi/2) q[60];
rz(-pi/2) q[77];
sx q[77];
rz(-pi/2) q[77];
ecr q[71],q[77];
rz(pi/2) q[71];
sx q[71];
rz(pi/2) q[71];
rz(-pi) q[77];
sx q[77];
barrier q[77],q[71],q[58],q[59],q[60],q[53],q[41];
measure q[77] -> meas[0];
measure q[71] -> meas[1];
measure q[58] -> meas[2];
measure q[59] -> meas[3];
measure q[60] -> meas[4];
measure q[53] -> meas[5];
measure q[41] -> meas[6];
`

# 10_superdense_coding_6_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 61), ('sx', 35), ('ecr', 14), ('x', 8), ('measure', 8), ('barrier', 3)])

![image](https://github.com/user-attachments/assets/98a864dd-e96e-4cfd-baac-5347d912bc07)  
Counts for the output register:  
{'11110111': 14, '10110110': 2, '11111010': 5, '11100101': 1, '11000110': 3, '10110111': 6, '11111011': 4, '11110101': 1, '11001011': 1, '11011011': 2, '00110000': 1, '10011110': 2, '10111010': 1, '11011010': 3, '11110001': 1, '10111000': 1, '10001010': 1, '10111001': 1, '11010111': 7, '10100110': 1, '10111111': 1, '11010110': 4, '11111111': 2, '10111011': 2, '11011000': 1, '11100110': 3, '00111011': 1, '11010101': 1, '10010101': 1, '10011010': 2, '11110110': 2, '10010110': 2, '11111000': 1, '11001001': 1, '10101111': 1, '11010011': 2, '11011001': 1, '10010010': 1, '10001011': 1, '10111110': 1, '10000111': 1, '11011111': 1, '11011110': 1, '11000111': 2, '00110111': 1, '11101011': 1, '11010010': 1, '10000101': 1, '11100111': 1, '10011111': 1}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[8];
rz(pi/2) q[41];
sx q[41];
rz(-pi) q[53];
sx q[53];
rz(-pi) q[53];
ecr q[41],q[53];
x q[41];
rz(-pi/2) q[53];
x q[53];
rz(-pi/2) q[58];
sx q[58];
rz(-2.643071693628162) q[58];
sx q[58];
rz(pi/2) q[58];
rz(pi/2) q[59];
sx q[59];
rz(-0.944093066717052) q[59];
rz(-pi/2) q[60];
sx q[60];
rz(-2.643071693628162) q[60];
sx q[60];
rz(pi/2) q[60];
ecr q[53],q[60];
rz(2.3813884761627975) q[60];
sx q[60];
rz(-0.6686303114646837) q[60];
sx q[60];
rz(-2.4516497246102933) q[60];
ecr q[59],q[60];
rz(-2.5148893935119503) q[59];
sx q[59];
ecr q[59],q[58];
rz(2.3813884761627975) q[58];
sx q[58];
rz(-0.6686303114646837) q[58];
sx q[58];
rz(-2.4516497246102933) q[58];
rz(pi/2) q[60];
sx q[60];
rz(-2.0367188685821134) q[60];
rz(pi/2) q[71];
sx q[71];
rz(-0.944093066717052) q[71];
ecr q[71],q[58];
rz(0.6267032600778428) q[71];
sx q[71];
rz(-pi) q[71];
rz(pi/2) q[58];
sx q[58];
rz(-2.0367188685821134) q[58];
rz(-pi) q[76];
sx q[76];
rz(-pi) q[76];
rz(-pi) q[77];
sx q[77];
rz(-pi) q[77];
ecr q[71],q[77];
x q[71];
rz(-pi/2) q[77];
ecr q[77],q[76];
x q[77];
barrier q[41],q[53],q[60],q[59],q[58],q[71],q[77],q[76];
x q[53];
rz(pi) q[53];
x q[58];
rz(pi) q[58];
x q[77];
barrier q[41],q[53],q[60],q[59],q[58],q[71],q[77],q[76];
rz(-pi/2) q[58];
sx q[58];
rz(-pi/2) q[58];
rz(-pi/2) q[77];
rz(-pi/2) q[53];
rz(-pi/2) q[41];
rz(-pi/2) q[60];
sx q[60];
rz(-pi/2) q[60];
rz(-pi) q[76];
sx q[76];
rz(-pi) q[76];
ecr q[77],q[76];
rz(pi/2) q[77];
sx q[77];
rz(-2.501607440693771) q[77];
sx q[77];
rz(pi/2) q[77];
ecr q[71],q[77];
sx q[71];
ecr q[71],q[58];
rz(pi/2) q[71];
sx q[71];
rz(pi/2) q[71];
sx q[58];
rz(0.9308111138988746) q[58];
sx q[58];
rz(-pi/2) q[58];
ecr q[59],q[58];
sx q[59];
rz(pi/2) q[58];
sx q[58];
rz(-2.2107815396909185) q[58];
sx q[58];
rz(pi/2) q[58];
ecr q[59],q[60];
rz(pi/2) q[59];
sx q[59];
rz(pi/2) q[59];
x q[60];
rz(-pi/2) q[60];
ecr q[53],q[60];
sx q[53];
ecr q[41],q[53];
rz(pi/2) q[41];
sx q[41];
rz(-pi/2) q[41];
rz(pi/2) q[77];
sx q[77];
rz(-2.2107815396909185) q[77];
sx q[77];
rz(pi/2) q[77];
barrier q[41],q[53],q[60],q[59],q[58],q[71],q[77],q[76];
measure q[41] -> meas[0];
measure q[53] -> meas[1];
measure q[60] -> meas[2];
measure q[59] -> meas[3];
measure q[58] -> meas[4];
measure q[71] -> meas[5];
measure q[77] -> meas[6];
measure q[76] -> meas[7];
`

# 10_superdense_coding_7_ibm_brisbane
Circuit ops (ISA):  
OrderedDict([('rz', 83), ('sx', 47), ('ecr', 16), ('measure', 9), ('x', 8), ('barrier', 3)])

![image](https://github.com/user-attachments/assets/60116082-f3b8-43a0-a092-2c8de6163191)  
Counts for the output register:  
{'100101011': 1, '100010000': 1, '100101100': 1, '011100101': 1, '001111010': 1, '111011100': 1, '001101101': 1, '101011100': 2, '001110011': 1, '111111001': 2, '010101001': 1, '111101101': 3, '001111001': 1, '110010010': 1, '101100100': 1, '010111001': 1, '011010110': 1, '010100001': 1, '111110010': 2, '110100000': 1, '110011000': 1, '010100010': 1, '010110111': 1, '101011011': 1, '011010001': 1, '011000111': 1, '100001001': 1, '000101010': 1, '111111000': 1, '101000100': 2, '100011010': 1, '101110101': 1, '101110100': 1, '111101000': 1, '011100100': 1, '110100001': 1, '111001100': 1, '101110010': 1, '000001101': 3, '101101101': 2, '101111100': 2, '111110011': 1, '111000000': 1, '000000100': 1, '000110100': 1, '011111100': 1, '101010101': 3, '000110101': 1, '111011110': 1, '111010100': 1, '111110100': 1, '110011100': 1, '101001000': 3, '000101101': 1, '110111000': 1, '001000100': 1, '101010000': 2, '000000101': 1, '001100001': 1, '010011001': 1, '101000011': 1, '100110011': 1, '101110001': 2, '101111001': 2, '000111010': 1, '010111110': 1, '000011011': 1, '000111001': 1, '101101111': 1, '110000001': 1, '111111101': 1, '100011001': 1, '110111001': 1, '101100101': 1, '111011001': 1, '011011000': 1, '000100001': 1, '101001100': 1, '000100000': 1, '111011000': 1, '111111100': 1, '101100000': 1, '111010000': 1}

`OPENQASM 2.0;
include "qelib1.inc";
gate rzx(param0) q0,q1 { h q1; cx q0,q1; rz(param0) q1; cx q0,q1; h q1; }
gate ecr q0,q1 { rzx(pi/4) q0,q1; x q0; rzx(-pi/4) q0,q1; }
qreg q[127];
creg meas[9];
rz(-pi) q[37];
sx q[37];
rz(-pi) q[37];
rz(pi/2) q[41];
sx q[41];
rz(pi/2) q[52];
sx q[52];
rz(-0.944093066717052) q[52];
rz(-pi) q[53];
sx q[53];
rz(-pi) q[53];
ecr q[41],q[53];
x q[41];
rz(-pi/2) q[53];
x q[53];
rz(-pi/2) q[56];
sx q[56];
rz(-2.924282245962962) q[56];
rz(-pi/2) q[57];
sx q[57];
rz(-2.924282245962962) q[57];
rz(-pi/2) q[58];
sx q[58];
rz(-2.924282245962962) q[58];
rz(-pi/2) q[59];
sx q[59];
rz(-2.924282245962962) q[59];
rz(-pi/2) q[60];
sx q[60];
rz(-2.643071693628162) q[60];
sx q[60];
rz(pi/2) q[60];
ecr q[53],q[60];
rz(-1.7619199166743984) q[60];
sx q[60];
rz(-2.635316504180839) q[60];
sx q[60];
rz(0.1676258862635116) q[60];
ecr q[59],q[60];
rz(-1.3534859191680653) q[59];
sx q[59];
rz(-1.478548364541) q[59];
sx q[59];
rz(pi/2) q[59];
ecr q[58],q[59];
rz(-1.3534859191680653) q[58];
sx q[58];
rz(-1.478548364541) q[58];
sx q[58];
rz(pi/2) q[58];
ecr q[57],q[58];
rz(-1.3534859191680653) q[57];
sx q[57];
rz(-1.478548364541) q[57];
sx q[57];
rz(pi/2) q[57];
ecr q[56],q[57];
rz(1.7881067344217279) q[56];
sx q[56];
rz(-1.1048737850076797) q[56];
sx q[56];
rz(pi/2) q[56];
ecr q[52],q[56];
rz(0.6267032600778428) q[52];
sx q[52];
rz(-pi) q[52];
ecr q[52],q[37];
x q[52];
rz(pi/2) q[56];
sx q[56];
rz(-2.0367188685821134) q[56];
rz(-pi/2) q[57];
sx q[57];
rz(1.663044289048793) q[57];
rz(-pi/2) q[58];
sx q[58];
rz(1.663044289048793) q[58];
rz(-pi/2) q[59];
sx q[59];
rz(1.663044289048793) q[59];
rz(-pi/2) q[60];
sx q[60];
rz(1.663044289048793) q[60];
barrier q[41],q[53],q[60],q[59],q[58],q[57],q[56],q[52],q[37];
x q[37];
x q[57];
rz(pi) q[57];
x q[59];
barrier q[41],q[53],q[60],q[59],q[58],q[57],q[56],q[52],q[37];
x q[52];
rz(pi/2) q[37];
sx q[37];
rz(-3.138490089581989) q[37];
sx q[37];
rz(pi/2) q[37];
ecr q[52],q[37];
sx q[52];
rz(-pi) q[52];
rz(pi/2) q[37];
sx q[37];
rz(-1.5738988908026998) q[37];
sx q[37];
rz(pi/2) q[37];
rz(-pi/2) q[53];
rz(-pi/2) q[41];
rz(-pi/2) q[56];
sx q[56];
rz(-pi/2) q[56];
ecr q[52],q[56];
rz(pi/2) q[52];
sx q[52];
rz(pi/2) q[52];
sx q[56];
rz(-pi/2) q[56];
rz(-pi/2) q[57];
sx q[57];
rz(-pi/2) q[57];
ecr q[56],q[57];
rz(pi/2) q[56];
sx q[56];
rz(pi/2) q[56];
sx q[57];
rz(-pi/2) q[57];
rz(-pi/2) q[58];
sx q[58];
rz(-pi/2) q[58];
ecr q[57],q[58];
rz(pi/2) q[57];
sx q[57];
rz(pi/2) q[57];
sx q[58];
rz(-pi/2) q[58];
rz(-pi/2) q[59];
sx q[59];
rz(-pi/2) q[59];
ecr q[58],q[59];
rz(pi/2) q[58];
sx q[58];
rz(pi/2) q[58];
sx q[59];
rz(-pi/2) q[59];
rz(-pi/2) q[60];
sx q[60];
rz(-pi/2) q[60];
ecr q[59],q[60];
rz(pi/2) q[59];
sx q[59];
rz(pi/2) q[59];
x q[60];
rz(-pi/2) q[60];
ecr q[53],q[60];
sx q[53];
ecr q[41],q[53];
rz(pi/2) q[41];
sx q[41];
rz(-pi/2) q[41];
barrier q[41],q[53],q[60],q[59],q[58],q[57],q[56],q[52],q[37];
measure q[41] -> meas[0];
measure q[53] -> meas[1];
measure q[60] -> meas[2];
measure q[59] -> meas[3];
measure q[58] -> meas[4];
measure q[57] -> meas[5];
measure q[56] -> meas[6];
measure q[52] -> meas[7];
measure q[37] -> meas[8];
`
