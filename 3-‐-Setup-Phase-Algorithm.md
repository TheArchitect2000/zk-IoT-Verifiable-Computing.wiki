Setup($$n$$, $$s$$, $$w$$, $$c$$, $$\tau$$, $$p$$, $$g$$): This function outputs $$c$$ sub-lookup tables for each instruction in the RISC-V instruction set and also, proving key $$pk$$ and verifying key $$vk$$ for polynomial commitment schema. These are calculated as following: 

For each instruction with $$w$$-bits inputs and $$id_{instruction}=j$$ ($$j=1,2,..,n$$) in the RISC-V instruction set, there is a lookup table $$T_j$$ with $$2^{2w}$$ rows for logical instructions and $$2^{2w+1}$$ rows for mathematical instructions, where $$n$$ is the number of instructions in the RISC-V instruction set. 

Now, since decomposability is satisfied by all instructions in the RISC-V instruction set. Therefore, corresponding with decomposability of $$T_j$$, there are $$c$$ sub-lookup tables $$T_{j1}$$,..., $$T_{jc}$$  for $$\frac{w}{c}$$-bits inputs with $$2^{2\frac{w}{c}}$$ rows for logical instructions and $$2^{2\frac{w}{c}+1}$$ rows for mathematical instructions. These $$nc$$ sub-lookup tables are outputs of this phase.

Also, in this schema, need to a polynomial commitment schema. If use KZG polynomial commitment schema, then need to  proving key $$pk$$ and verifying key $$vk$$ that are calculated as following:

$$pk=(g,g\tau,g\tau^2,g\tau^3,..,g\tau^s)$$ and $$vk=(g,g\tau)$$ where $$g$$ is a generator of field $$\mathbb{F_p}$$ with prime order $$p>s$$ for a program with $$s$$ lines and $$\tau$$ is a random number of $$\mathbb{F_p}$$. Note that the components in $$pk$$ and $$vk$$ are calculated in modularity $$p$$.

The outputs of this phase are $$c$$ sub-lookup tables for each instruction that are sent to the Prover and the Verifier and $$pk$$ that is sent to the Prover and $$vk$$ that is sent to the Verifier.