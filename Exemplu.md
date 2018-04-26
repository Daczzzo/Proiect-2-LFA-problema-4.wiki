7 //numarul de tranzitii
S //starea initiala
a //litera cu care ma duc in urmatoarea stare
A //Starea in care ajung din S prin litera a 
A
a
S
A
a
B
B
b
C
B
# //B se duce in B cu # reprezinta faptul ca din B putem merge in lambda, adica B este stare finala.
B
C
b
D
D
b
B.
Fie cuvantul introdus:aabbb. Programul va intra din starea initiala S cu litera a in starea A, cuvantul devenind abbb. Din A, va merge cu a in S iar cuvantul va deveni bbb. In acest moment, programul observa ca din S nu pot merge in nicio stare cu litera b, asa ca se intoarce in starea A unde va merge cu litera a in starea B.Din B va merge cu b in C, cuvantul devenind bb. Apoi, din C va continua sa mearga in D cu litera b, cuvantul devenind b. Si, la final, din D va merge cu b in B, care este stare finala deoarece B poate merge in lambda, astfel cuvantul ajunge NULL, punandu-se valoarea "1" in vectorul global. Deci cuvantul "aabbb" este cuvant acceptat.