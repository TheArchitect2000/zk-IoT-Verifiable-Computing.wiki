 A merkle tree $$Tree_{prog}$$ using program is constructed as following:


1- Corresponding with each line $$j$$ of program, a leaf $$l_{prog_{j}}=hash(instruction\hspace{1mm}id_j||rs1_j||rs2_j||rd_j)$$, where  $$instruction\hspace{1mm}id_j$$ is $$id$$ of instruction, $$rs1_j$$, $$rs2_j$$ and $$rd_j$$ are register number of left input, right input and output in $$j^{th}$$ line, for $$j=1,2..,s$$. Then, the rest nodes are labled with hash of the lables of two its  child nodes.


2- The root of constructed merkle tree is as commitment to program. We show it with $$C_{prog}$$.