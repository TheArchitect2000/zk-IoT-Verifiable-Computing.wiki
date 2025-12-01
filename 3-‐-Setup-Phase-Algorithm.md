Setup($$n$$, $$s$$, $$w$$, $$c$$, $$\tau$$, $$p$$, $$g$$): This function outputs $$nc$$ sub-lookup tables, proving key $$pk$$ and verifying key $$vk$$, that are calculated as following: 

Since decomposability is satisfied by all instructions in the RISC-V instruction set. Therefore, for each instruction with $$id_{instruction}=j$$ ($$j=1,2,..,n$$) and $$w$$-bits inputs, $$c$$ equal sub-lookup tables $$T_{j1}$$,..., $$T_{jc}$$ with $$2^{2\frac{w}{c}}$$ rows for logical instructions and $$2^{2\frac{w}{c}+1}$$ rows for mathematical instructions, for $$\frac{w}{c}$$-bits inputs can be constructed, where $$n$$ is the number of instructions in the RISC-V instruction set. $$T_{j1}$$,..., $$T_{jc}$$ are decomposition of lookup table $$T_j$$ for instruction with $$id_{instruction}=j$$ that has $$2^{2w}$$ rows for logical instructions and $$2^{2w+1}$$ rows for mathematical instructions for $$w$$-bits inputs.

Also, in this schema, need to a polynomial commitment schema. If use KZG polynomial commitment schema, then need to  proving key $$pk$$ and verifying key $$vk$$ that are calculated as following:

$$pk=(g,g\tau,g\tau^2,g\tau^3,..,g\tau^s)$$ and $$vk=(g,g\tau)$$ where $$g$$ is a generator of field $$\mathbb{F_p}$$ with order $$p>s$$ for a program with $$s$$ lines and $$\tau$$ is a random number of $$\mathbb{F_p}$$.

The outputs of this phase are sub-lookup tables for instructions that are sent to the Prover and the Verifier and $$pk$$ that is sent to the Prover and $$vk$$ that is sent to the Verifier.