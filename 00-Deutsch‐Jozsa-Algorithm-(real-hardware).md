# 00_deutsch_jozsa_0_ibm_brisbane
Circuit ops (ISA):  
OrderedDict([('rz', 10), ('sx', 5), ('barrier', 2), ('measure', 2), ('x', 1)])

![image](https://github.com/user-attachments/assets/c67726fc-64d1-4826-a5a4-6496664ffe93)  
Counts for the output register:  
{'00': 99, '01': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[2];
rz(pi/2) q[2];
sx q[2];
rz(pi/2) q[2];
rz(pi/2) q[90];
sx q[90];
rz(pi/2) q[90];
rz(pi/2) q[92];
sx q[92];
rz(-pi/2) q[92];
barrier q[90],q[2],q[92];
x q[92];
barrier q[90],q[2],q[92];
rz(pi/2) q[2];
sx q[2];
rz(pi/2) q[2];
rz(pi/2) q[90];
sx q[90];
rz(pi/2) q[90];
measure q[90] -> c[0];
measure q[2] -> c[1];
`

# 00_deutsch_jozsa_1_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 14), ('sx', 7), ('measure', 3), ('barrier', 2)])

![image](https://github.com/user-attachments/assets/97978bec-46f6-4faf-93a3-a4fd8a633536)  
Counts for the output register:  
{'000': 99, '001': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[3];
rz(pi/2) q[50];
sx q[50];
rz(pi/2) q[50];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
rz(pi/2) q[104];
sx q[104];
rz(-pi/2) q[104];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
barrier q[50],q[81],q[124],q[104];
barrier q[50],q[81],q[124],q[104];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
rz(pi/2) q[50];
sx q[50];
rz(pi/2) q[50];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
measure q[50] -> c[0];
measure q[81] -> c[1];
measure q[124] -> c[2];
`

# 00_deutsch_jozsa_2_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 18), ('sx', 9), ('measure', 4), ('barrier', 2), ('x', 1)])

![image](https://github.com/user-attachments/assets/e330717a-7d5a-40ca-af21-be3aaf2c156f)  
Counts for the output register:  
{'0000': 99, '1000': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[4];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
rz(pi/2) q[82];
sx q[82];
rz(-pi/2) q[82];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
barrier q[104],q[81],q[124],q[113],q[82];
x q[82];
barrier q[104],q[81],q[124],q[113],q[82];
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
measure q[104] -> c[0];
measure q[81] -> c[1];
measure q[124] -> c[2];
measure q[113] -> c[3];
`

# 00_deutsch_jozsa_3_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 22), ('sx', 11), ('measure', 5), ('barrier', 2)])

![image](https://github.com/user-attachments/assets/9a0fc0e6-1c93-45bc-ad2f-692e440d26bc)  
Counts for the output register:  
{'00000': 100}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[5];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
rz(pi/2) q[82];
sx q[82];
rz(-pi/2) q[82];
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
barrier q[104],q[81],q[124],q[113],q[122],q[82];
barrier q[104],q[81],q[124],q[113],q[122],q[82];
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
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
measure q[104] -> c[0];
measure q[81] -> c[1];
measure q[124] -> c[2];
measure q[113] -> c[3];
measure q[122] -> c[4];
`

# 00_deutsch_jozsa_4_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 26), ('sx', 13), ('measure', 6), ('barrier', 2)])

![image](https://github.com/user-attachments/assets/518671f6-ab00-442f-bbd5-203bf346503a)  
Counts for the output register:  
{'000000': 99, '000001': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[6];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
rz(pi/2) q[82];
sx q[82];
rz(-pi/2) q[82];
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
barrier q[124],q[113],q[104],q[74],q[122],q[81],q[82];
barrier q[124],q[113],q[104],q[74],q[122],q[81],q[82];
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
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
measure q[124] -> c[0];
measure q[113] -> c[1];
measure q[104] -> c[2];
measure q[74] -> c[3];
measure q[122] -> c[4];
measure q[81] -> c[5];
`

# 00_deutsch_jozsa_5_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 30), ('sx', 15), ('measure', 7), ('barrier', 2), ('x', 1)])

![image](https://github.com/user-attachments/assets/d0410b80-734c-4aa1-b5f6-3ee00ec46f51)  
Counts for the output register:  
{'0000000': 98, '0010001': 1, '0010000': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[7];
rz(pi/2) q[45];
sx q[45];
rz(pi/2) q[45];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
rz(pi/2) q[82];
sx q[82];
rz(-pi/2) q[82];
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
barrier q[124],q[113],q[104],q[74],q[122],q[81],q[45],q[82];
x q[82];
barrier q[124],q[113],q[104],q[74],q[122],q[81],q[45],q[82];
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
rz(pi/2) q[45];
sx q[45];
rz(pi/2) q[45];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
measure q[124] -> c[0];
measure q[113] -> c[1];
measure q[104] -> c[2];
measure q[74] -> c[3];
measure q[122] -> c[4];
measure q[81] -> c[5];
measure q[45] -> c[6];
`

# 00_deutsch_jozsa_6_ibm_sherbrooke
Circuit ops (ISA):  
OrderedDict([('rz', 34), ('sx', 17), ('measure', 8), ('barrier', 2), ('x', 1)])

![image](https://github.com/user-attachments/assets/53a3dd58-3dec-4792-9550-d9f23d0a0bc2)  
Counts for the output register:  
{'00000000': 98, '00000001': 1, '00001000': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[8];
rz(pi/2) q[45];
sx q[45];
rz(pi/2) q[45];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
rz(pi/2) q[82];
sx q[82];
rz(-pi/2) q[82];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[111];
sx q[111];
rz(pi/2) q[111];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(pi/2) q[122];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
barrier q[124],q[113],q[104],q[74],q[122],q[81],q[45],q[111],q[82];
x q[82];
barrier q[124],q[113],q[104],q[74],q[122],q[81],q[45],q[111],q[82];
rz(pi/2) q[104];
sx q[104];
rz(pi/2) q[104];
rz(pi/2) q[111];
sx q[111];
rz(pi/2) q[111];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[122];
sx q[122];
rz(pi/2) q[122];
rz(pi/2) q[124];
sx q[124];
rz(pi/2) q[124];
rz(pi/2) q[45];
sx q[45];
rz(pi/2) q[45];
rz(pi/2) q[74];
sx q[74];
rz(pi/2) q[74];
rz(pi/2) q[81];
sx q[81];
rz(pi/2) q[81];
measure q[124] -> c[0];
measure q[113] -> c[1];
measure q[104] -> c[2];
measure q[74] -> c[3];
measure q[122] -> c[4];
measure q[81] -> c[5];
measure q[45] -> c[6];
measure q[111] -> c[7];
`

# 00_deutsch_jozsa_7_ibm_brisbane
Circuit ops (ISA):  
OrderedDict([('rz', 38), ('sx', 19), ('measure', 9), ('barrier', 2)])

![image](https://github.com/user-attachments/assets/c9e96412-20f9-4b32-913f-00f933569772)  
Counts for the output register:  
{'000000000': 96, '100000000': 1, '000100000': 1, '000010000': 1, '001000000': 1}

`OPENQASM 2.0;
include "qelib1.inc";
qreg q[127];
creg c[9];
rz(pi/2) q[5];
sx q[5];
rz(pi/2) q[5];
rz(pi/2) q[15];
sx q[15];
rz(pi/2) q[15];
rz(pi/2) q[30];
sx q[30];
rz(pi/2) q[30];
rz(pi/2) q[31];
sx q[31];
rz(pi/2) q[31];
rz(pi/2) q[32];
sx q[32];
rz(pi/2) q[32];
rz(pi/2) q[49];
sx q[49];
rz(pi/2) q[49];
rz(pi/2) q[71];
sx q[71];
rz(pi/2) q[71];
rz(pi/2) q[90];
sx q[90];
rz(pi/2) q[90];
rz(pi/2) q[103];
sx q[103];
rz(-pi/2) q[103];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
barrier q[5],q[113],q[49],q[31],q[30],q[15],q[32],q[90],q[71],q[103];
barrier q[5],q[113],q[49],q[31],q[30],q[15],q[32],q[90],q[71],q[103];
rz(pi/2) q[113];
sx q[113];
rz(pi/2) q[113];
rz(pi/2) q[15];
sx q[15];
rz(pi/2) q[15];
rz(pi/2) q[30];
sx q[30];
rz(pi/2) q[30];
rz(pi/2) q[31];
sx q[31];
rz(pi/2) q[31];
rz(pi/2) q[32];
sx q[32];
rz(pi/2) q[32];
rz(pi/2) q[49];
sx q[49];
rz(pi/2) q[49];
rz(pi/2) q[5];
sx q[5];
rz(pi/2) q[5];
rz(pi/2) q[71];
sx q[71];
rz(pi/2) q[71];
rz(pi/2) q[90];
sx q[90];
rz(pi/2) q[90];
measure q[5] -> c[0];
measure q[113] -> c[1];
measure q[49] -> c[2];
measure q[31] -> c[3];
measure q[30] -> c[4];
measure q[15] -> c[5];
measure q[32] -> c[6];
measure q[90] -> c[7];
measure q[71] -> c[8];
`

