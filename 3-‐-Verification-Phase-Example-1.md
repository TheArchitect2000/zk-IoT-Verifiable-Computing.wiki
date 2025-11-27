Verify($$\mathbb{F}$$, $$Com=(Com_0=6,Com_1=6)$$, $$\pi=(3,2,2,5,2,2,2,0,3,0,3,0,4)$$): This function outputs $$1$$ if

1. $$e(Com_0-[num_{R_{l_r}}+num_{R_{r_r}}+num_{R_{o_r}}]_1,[1]_1)==e(\pi_0^{kzg},[x-g^r]_1)$$, where $$[x^i]_1=pk(i)=g\tau^i (mod\hspace{2mm}p)$$. Therefore for each $$a\in\mathbb{R}$$, $$[a]_1=[ax^0]_1=a[x^0]_1=a\hspace{1mm}pk(0)=ag$$. This equality is check by using commitment in blockchain.

2. $$e(Com_1^{kzg}-[id_{opcode_r}]_1,[1]_1)==e(\pi_1^{kzg},[x-g^r]_1)$$, where $$[x-g^r]_1=[x]_1-[g^r]_1=pk(1)-g^rpk(0)$$. This equality is check by using commitment in blockchain.

3. $$e(Com_2^{kzg}-[v_{R_{l_{r_1}}}+v_{R_{l_{r_2}}}+...+v_{R_{o_{r_c}}}]_1,[1]_1)==e(\pi_2^{kzg},[x-g^r]_1)$$. This equality is check by using commitment to execution sent by the Prover.

4. $$v_{R_{l_{r_j}}}$$, $$v_{R_{r_{r_j}}}$$ and $$v_{R_{o_{r_j}}}$$ are in row $$idx=v_{R_{l_j}}\times 2^{\frac{w}{c}}+v_{R_{r_j}}$$ of sub-lookup table $$T_{j_{id_{opcode_r}}}$$.

5. $$v==\sum_{j=1}^{c} 2^{\frac{w}{c}(j-1)} v_{R_{o_{r_j}}}$$