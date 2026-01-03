Verify($$\mathbb{F_p}$$, $$vk$$, $$Com=(Com_0,Com_1)$$, $$\pi$$): This function outputs $$1$$ if

1. $$e(Com_0-[\pi_3]_1,[1]_1)==e(\pi_4,[x-g^r]_1)$$, where $$[x^i]_1=pk(i)=g\tau^i (mod\hspace{2mm}p)$$. Therefore for each $$a\in\mathbb{R}$$, $$[a]_1=[ax^0]_1=a[x^0]_1=a\hspace{1mm}pk(0)=ag$$. This equality is check by using commitment, $$Com_0$$, in blockchain.

2. $$e(Com_1-[\pi_5]_1,[1]_1)==e(\pi_6,[x-g^r]_1)$$, where $$[x-g^r]_1=[x]_1-[g^r]_1=pk(1)-g^rpk(0)$$. This equality is check by using commitment, $$Com_1$$, in blockchain.

3.If $$\pi_5\in\{1,2,3\}$$, then $$e(\pi_1-[\pi_7+...$$ $$+\pi_{3c+6}]_1$$ $$,[1]_1)==e($$  $$\pi 3c+7$$  $$,[x-g^r]_1)$$ 

and if $$\pi_5\in\{4,5\}$$, then $$e(\pi_1-[\pi_7+...$$ $$+\pi_{5c+6}]_1$$ $$,[1]_1)==e($$  $$\pi 5c+7$$  $$,[x-g^r]_1)$$



4. $$v_{R_{l_{rj}}}$$, $$v_{R_{r_{rj}}}$$ and $$v_{R_{o_{rj}}}$$ are in row $$id_j=v_{R_{l_{rj}}}\times 2^{\frac{w}{c}}+v_{R_{r_{rj}}}$$ of sub-lookup table $$T_{id_{instruction_r}j}$$ for $$j=1,2,..,c$$, if $$\pi_5=id_{instruction}\in\{1,2,3\}$$. If $$\pi_5=4$$, then $$v_{R_{l_{rj}}}$$, $$v_{R_{r_{rj}}}$$, $$v_{R_{o_{rj}}}$$, $$carry_{in_{rj}}$$, $$carry_{out_{rj}}$$ and if $$\pi_5=5$$, then $$v_{R_{l_{rj}}}$$, $$v_{R_{r_{rj}}}$$, $$v_{R_{o_{rj}}}$$, $$borrow_{in_{rj}}$$, $$borrow_{out_{rj}}$$ are in row $$id_j=v_{R_{l_{rj}}}\times 2^{\frac{w}{c}+1}+2v_{R_{r_{rj}}}+k$$ of sub-lookup table $$T_{\pi_5j}$$ for $$j=1,2,..,c$$, where $$k$$ is $$carry_{in_{rj}}$$, if $$\pi_5=4$$ and is $$borrow_{in_{rj}}$$ if $$\pi_5=5$$.

5. If $$\pi_5=4$$, then $$poly_{carry_{out}^{(j)}}^{prover}(g^r)==poly_{carry_{in}^{(j)}}^{prover}(g^{r+1})$$, $$j=1,2,..,c$$. If $$\pi_5=5$$, then $$poly_{borrow_{out}^{(j)}}^{prover}(g^r)==poly_{borrow_{in}^{(j)}}^{prover}(g^{r+1})$$, $$j=1,2,..,c$$.

6. $$\pi_2==\sum_{j=1}^{c} 2^{\frac{w}{c}(j-1)} \pi_{2c+6+j}\hspace{2mm}(mod\hspace{1mm}c)$$.