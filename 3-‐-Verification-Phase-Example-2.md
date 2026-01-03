Verify($$\mathbb{F_p}$$, $$vk$$, $$Com=(Com_0,Com_1)=(9,9)$$, $$\pi$$): This function outputs $$1$$ if
1. $$e(Com_0-[\pi_3]_1,[1]_1)== e(\pi_4,[x-g^3]_1)$$, 


where

$$e(Com_0-[\pi_3]_1,[1]_1)=e(9-[9]_1,[1]_1)=e(9-9pk(0),pk(0))$$

$$\hspace{7cm}=e(16,3)=e(11\times 3, 1\times 3)=11\times 1 e(3,3)=11e(3,3)$$ 

and

$$e(\pi_4,[x-g^3]_1)=e(6,pk(1)-g^3pk(0))=e(6,8)=e(2 \times 3,14 \times 3)=2 \times 14e(3,3)=11e(3,3)$$. 

Therefore, this equality is true.

2. $$e(Com_1-[\pi_5]_1,[1]_1)==e(\pi_6,[x-g^3]_1)$$, where

$$e(Com_1-[\pi_5]_1,[1]_1)=e(9-5pk(0),pk(0))=e(11,3)=e(15 \times 3, 1\times 3)=15\times 1e(3,3)=15e(3,3)$$

and

$$e(\pi_6,[x-g^3]_1)=e(2,pk(1)-10pk(0))=e(2,8)=e(12 \times 3,14\times 3)=12\times 14e(3,3)=15e(3,3)$$.

Therefore, this equality is true.

3. $$e(\pi_1-[\pi_7+...+\pi_{16}]_1,[1]_1)==e(\pi_17,[x-g^3]_1)$$, where

$$e(\pi_1-[\pi_7+...+\pi_{16}]_1,[1]_1)=e(14-[7]_1,[1]_1)=e(14-7pk(0),pk(0))=e(10,3)=e(9\times 3, 1\times 3)=9\times 1e(3,3)=9e(3,3)$$

and

$$e(\pi_{17},[x-g^3]_1)=e(8,pk(1)-10pk(0))=e(8,8)=e(14\times 3,14\times 3)=14\times 14e(3,3)=9e(3,3)$$.


4. Since, $$\pi_5=5$$, for $$j=1$$, $$v_{R_{l_{31}}}=\pi_7=2$$, $$v_{R_{r_{31}}}=\pi_9=0$$, $$v_{R_{o_{31}}}=\pi_{11}=2$$, $$borrow_{in_{31}}=\pi_{13}=0$$,  are in row $$id_1=v_{R_{l_{31}}}\times 2^3+2v_{R_{r_{31}}}+borrow_{in_{31}}=2\times 2^3+0+0=16$$ of sub-lookup table $$T_{\pi_51}=T_{51}$$. Also, for $$j=2$$, $$v_{R_{l_{32}}}=\pi_8=0$$, $$v_{R_{r_{32}}}=\pi_{10}=2$$, $$v_{R_{o_{32}}}=\pi_{12}=2$$, $$borrow_{in_{32}}=\pi_{14}=0$$,  are in row $$id_2=v_{R_{l_{32}}}\times 2^3+2v_{R_{r_{32}}}+borrow_{in_{32}}=0\times 2^3+4+0=4$$ of sub-lookup table $$T_{\pi_52}=T_{52}$$


5. If $$\pi_5=4$$, then $$poly_{carry_{out}^{(j)}}^{prover}(g^r)==poly_{carry_{in}^{(j)}}^{prover}(g^{r+1})$$, $$j=1,2,..,c$$. If $$\pi_5=5$$, then $$poly_{borrow_{out}^{(j)}}^{prover}(g^r)==poly_{borrow_{in}^{(j)}}^{prover}(g^{r+1})$$, $$j=1,2,..,c$$.


6. $$\pi_2==\sum_{j=1}^{2} 2^{2(j-1)} \pi_{10+j}\hspace{2mm} mod\hspace{2mm}c$$, where $$\pi_2=v=2$$ and $$\sum_{j=1}^{2} 2^{2(j-1)} \pi_{10+j}=\pi_{11}+4\pi_{12}=2+8=10\equiv 2(mod\hspace{2mm}4)$$


