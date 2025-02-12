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
