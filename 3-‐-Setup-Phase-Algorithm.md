
Since decomposability is satisfied by all instructions in the RISC-V instruction set. Therefore, for each instruction with $$id=i$$ ($$i=1,2,..,n$$) and $$w-$$bits inputs, $$c$$ equal sub-lookup tables $$T_{i1}$$,..., $$T_{ic}$$ with $$2^{2\frac{w}{c}}$$ rows, for $$\frac{w}{c}$$-bits inputs can be constructed, where $$n$$ is the number of instructions. $$T_{i1}$$,..., $$T_{ic}$$ are decomposition of lookup table $$T_i$$ for instruction with $$id=i$$ and $$2^{2w}$$ rows for  $$w$$-bits inputs. For sub-lookup tables corresponding with instruction with $$id=i$$, a merkle tree $$Tree_{sub-Lookup_i}$$ is constructed as following:


1- Each hash of concatenation of entries of each row of sub-lookup table let in a leaf. This means that leaves are $$l_{sub-Lookup_{i_j}}=hash(v_{rs1_j}||v_{rs2_j}||v_{rd_j})$$, where $$v_{rs1_j}$$, $$v_{rs2_j}$$ and $$v_{rd_j}$$ are values of left input, right input and output in $$j^{th}$$ row of sub-lookup table with $$id=i$$, for $$j=1,2..,2^{2\frac{w}{c}}$$. Then, the rest nodes are labled with hash of the lables of two its  child nodes.


2- The root of constructed merkle tree is as commitment to its corresponding sub-lookup table. We show it with $$C_{sub-Lookup_i}$$.