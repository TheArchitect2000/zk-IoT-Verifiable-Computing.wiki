Consider the following example:


$$and\hspace{3mm}R_1,\hspace{1mm}R_2,\hspace{1mm}R_3$$
$$or\hspace{3mm}R_2,\hspace{1mm}R_3,\hspace{1mm}R_4$$
$$and\hspace{3mm}R_3,\hspace{1mm}R_1,\hspace{1mm}R_5$$
$$xor\hspace{3mm}R_4,\hspace{1mm}R_2,\hspace{1mm}R_5$$

Assume, $$w=4$$ and $$c=2$$. Therefore, have $$2$$ equal sub-lookup tables $$T_{j1}$$ and $$T_{j2}$$ with $$2^4=16$$ rows for instruction with $$id_{instruction}=j$$. 

Assume, $$id_{and}=1$$, $$id_{or}=2$$ and $$id_{xor}=3$$. Therefore, have

$$T_{11}=T_{12}=\begin{pmatrix} 0 & 0 & 0 & 0 & 0 & 0\\ 
0 & 0 & 0 & 1 & 0 & 0\\
 0&0&1&0&0&0\\
 0&0&1&1&0&0\\
 0&1&0&0&0&0\\
 0&1&0&1&0&1\\ 
0&1&1&0&0&0\\
 0&1&1&1&0&1 \\
1&0&0&0&0&0\\
1&0&0&1&0&0\\
1&0&1&0&1&0\\
1&0&1&1&1&0\\
1&1&0&0&0&0\\
1&1&0&1&0&1\\
1&1&1&0&1&0\\
1&1&1&1&1&1
\end{pmatrix}$$

and

$$T_{21}=T_{22}=\begin{pmatrix} 
0 & 0 & 0 & 0 & 0 & 0\\ 
0 & 0 & 0 & 1 & 0 & 1\\
 0&0&1&0&1&0\\
 0&0&1&1&1&1\\
 0&1&0&0&0&1\\
 0&1&0&1&0&1\\ 
0&1&1&0&1&1\\
 0&1&1&1&1&1 \\
1&0&0&0&1&0\\
1&0&0&1&1&1\\
1&0&1&0&1&0\\
1&0&1&1&1&1\\
1&1&0&0&1&1\\
1&1&0&1&1&1\\
1&1&1&0&1&1\\
1&1&1&1&1&1
\end{pmatrix}$$