
Since decomposability is satisfied by all instructions in the RISC-V instruction set. Therefore, for each instruction with $$id=i$$, $$c$$ sub-lookup tables $$T_{i1}$$,..., $$T_{ic}$$ with size $$2^{2\frac{w}{c}}$$, $$i=1,2,..,n$$ for $$\frac{w}{c}$$-bits inputs can be constructed, where $$n$$ is the number of instructions. $$T_{i1}$$,..., $$T_{ic}$$ are decomposition of lookup table $$T_i$$ for instruction with $$id=i$$ and size $$2^{2w}$$ for  $$w$$-bits inputs. For each sub-lookup table, a merkle tree is constructed as following:


1- Each hash of concatenation of entries of each row of sub-lookup table let in a leaf. Therefore, there are $$2^{2\frac{w}{c}}$$ leaves. Then, the rest nodes are labled with hash of the lables of two its  child nodes.


2- The root of constructed merkle tree is as commitment to its corresponding sub-lookup table.