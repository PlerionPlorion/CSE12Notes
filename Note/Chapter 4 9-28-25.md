#ucsc #note #cse12 
### CMOS Tech
- CMOS uses pMOS and nMOS transistors to implement digital circuits
- nMOS transistor: conducts when control input is 1
- pMOS transistor: conducts when control input is 0
- "C" in CMOS refers to nMOS and pMOS being complementary
### Gates
- NOR gate inverts
- AND gate only outputs 1 if all inputs are 1
- OR gate outputs 1 if either inputs are 1
![[Pasted image 20250928151518.png]]
### Boolean Algebra and Equations
- Boolean expressions: NOT evaluated first. AND is evaluated before OR
![[Pasted image 20250928153053.png]]
### Equations to/from Circuits
- Circuit that is determined solely by present *combination* of input values is called **combinational**
- Circuit depends on past *sequence* of input values is **sequential**
### Circuit Drawing
![[Pasted image 20250928162357.png]]
### Properties of Boolean Alg
![[Pasted image 20250928165549.png]]
### Sum-of-minterms
![[Pasted image 20250929010636.png]]
### Product-of-sums form and maxterms
- **sum term** is an ORing of one or more vars (a + b' +c) sum term sometimes called a term
- expression in **product of sums** (POS) form consists solely of sum terms joined by AND
- **maxterm**: opposite of minterm in truthtable