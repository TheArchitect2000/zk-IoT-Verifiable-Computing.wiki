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

and

$$T_{31}=T_{32}=\begin{pmatrix} 
0 & 0 & 0 & 0 & 0 & 0\\ 
0 & 0 & 0 & 1 & 0 & 1\\
 0&0&1&0&1&0\\
 0&0&1&1&1&1\\
 0&1&0&0&0&1\\
 0&1&0&1&0&0\\ 
0&1&1&0&1&1\\
 0&1&1&1&1&0 \\
1&0&0&0&1&0\\
1&0&0&1&1&1\\
1&0&1&0&0&0\\
1&0&1&1&0&1\\
1&1&0&0&1&1\\
1&1&0&1&1&0\\
1&1&1&0&0&1\\
1&1&1&1&0&0
\end{pmatrix}$$

Here, $$s=4$$. Assume, $$p=7$$ and $$g=3$$ is a generator of $$\mathbb{F}_p=\mathbb{F}_7$$. Also, assume $$\tau=2$$ a random number of $$\mathbb{F}_7$$. Therefore, $$pk=(g,g\tau,g\tau^2,g\tau^3,g\tau^4)=(3,6,5,3,6)$$ and $$vk=(g,g\tau)=(3,6)$$ are proving key and verifying key for KZG polynomial commitment schema.