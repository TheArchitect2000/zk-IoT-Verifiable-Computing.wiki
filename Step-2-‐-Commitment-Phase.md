
---
description: >-
  The commitment phase contains two parts; AHP commitment and PFR commitment.
  After reviewing the algorithm, we will provide an example to clarify each
  parts.
---

# 1- For math opcode

Let $`\textit{M}_f`$ be a functional set which contains triple matrices  $`m_f=(A,B,C)\in (\mathbb{F}^{n\times n})^3`$ such that for each input vector $`X`$, there is a unique output vector $`Y`$ as well as a witness (intermediate) $`W`$ where $`Az\hspace{1mm} o\hspace{1mm} Bz=Cz`$ considering $`z=(1,X,W,Y)`$. 

The triplet  $`(A,B,C)\in (\mathbb{F}^{n\times n})^3`$  is a functional set if and only if $`A`$ and $`B`$ are $`t-`$ strictly lower triangular matrices $`(t-SLT)`$ and $`C`$ is $`t-`$ diagonal matrix $`(t-Diag)`$ \[1]. Here, $`t=|X|+1`$. 

The Prover obtains $`t-SLT`$  matrices $`A`$, $`B`$ and  $`t-Diag`$ matrix $`C`$ for the arithmetic circuit that is a directed acyclic graph of gates and wire inputs. Wires carry values from $`\mathbb{F}`$ and gates are add or multiplication. This work is done based on the two steps of the following construction:

* &#x20;Initialize three zero square matrices $`A, B, C`$ over $`\mathbb{F}`$ of order $`n=n_g +n_i + 1`$ where $`n_g`$ is the number of gates and $`n_i`$ is the number of inputs. Rows and columns of matrices are indexed on &lcub; $`0,1,...,n_g+n_i`$ &rcub;. Also, Gate $`i`$ with two left L and right R inputs and a selector S. We show the Gate  $`i`$ with a tuple $`(l_i, r_i, s_i)`$ where $`l_i`$ and $`r_i`$ are the left and right inputs' indexes in $`z`$, respectively.  Note that $`z`$ is indexed on  $`\{0,1,..,n_g+n_i\}`$. Hence,   $`l_i`$ and $`r_i`$ are between $`0`$ and $`n_g+n_i`$. Also, $`s_i`$ is "Addition", "Subtraction", "Multiplication" or "Division".  Note, if the left input is a value $`v`$, then $`l_i=0`$ or if the right input is a value $`v`$, then $`r_i=0`$.
* For $`i=0.., n_g-1:`$\
  &#x20;                 
  &#x20;                     If $`s_i`$ is "Addition" \
                              $`\hspace{1cm}`$ $`a)`$ Set $`C_{1+n_i+i, 1+n_i+i}=1`$\
                               $`\hspace{1cm}`$ $`b)`$\
  &#x20;                         $`\hspace{1.5cm}`$    $`A_{1+n_i+i,\hspace{1mm}0}=1`$\
  &#x20;                         $`\hspace{1.5cm}`$$`B_{1+n_i+i,\hspace{1mm}l_i}=\begin{cases}\text{left input}\hspace{1cm}l_i=0\\1\hspace{2.2cm}\text{otherwise}\end{cases}`$\
  &#x20;                         \
  &#x20;                         \
  &#x20;                         $`\hspace{1.5cm}`$ $`B_{1+n_i+i,\hspace{1mm}r_i}=\begin{cases}\text{right input}\hspace{1cm}r_i=0\\1\hspace{2.2cm}\text{otherwise}\end{cases}`$ \
  &#x20;                     \
  &#x20;                     If $`s_i`$ is "Subtraction" \
                                $`\hspace{1cm}`$ $`a)`$ Set $`C_{1+n_i+i, 1+n_i+i}=1`$\
                                $`\hspace{1cm}`$ $`b)`$\
 &#x20;                          $`\hspace{1.5cm}`$ $`A_{1+n_i+i,\hspace{1mm}0}=1`$\
  &#x20;                         $`\hspace{1.5cm}`$ $`B_{1+n_i+i,\hspace{1mm}l_i}=\begin{cases}\text{left input}\hspace{1cm}l_i=0\\1\hspace{2.2cm}\text{otherwise}\end{cases}`$\
  &#x20;                         \
  &#x20;                         \
  &#x20;                         $`\hspace{1.5cm}`$$`B_{1+n_i+i,\hspace{1mm}r_i}=\begin{cases}(p-1)\times\text{right input}\hspace{1cm}r_i=0\\p-1\hspace{3.6cm}\text{otherwise}\end{cases}`$ \
  &#x20;                     \
  &#x20;                     If $`s_i`$ is "Multiplication" \
                                 $`\hspace{1cm}`$ $`a)`$ Set $`C_{1+n_i+i, 1+n_i+i}=1`$\
                                  $`\hspace{1cm}`$ $`b)`$\
  &#x20;                           $`\hspace{1.5cm}`$$`A_{1+n_i+i,\hspace{1mm}l_i}=\begin{cases}\text{left input}\hspace{1cm}l_i=0\\1\hspace{2.2cm}\text{otherwise}\end{cases}`$\
  &#x20;                         \
  &#x20;                         $`\hspace{1.5cm}`$ $`B_{1+n_i+i,\hspace{1mm}r_i}=\begin{cases}\text{right input}\hspace{1cm}r_i=0\\1\hspace{2.2cm}\text{otherwise}\end{cases}`$\
  &#x20;                     If $`s_i`$ is "Division" \
                                  $`\hspace{1cm}`$ $`a)`$ Set $`C_{1+n_i+i, l_i}=1`$\
                                  $`\hspace{1cm}`$ $`b)`$\
  &#x20;                         $`\hspace{1.5cm}`$$`A_{1+n_i+i,\hspace{1mm}o_i}=1`$\
  &#x20;                         $`\hspace{1.5cm}`$$`B_{1+n_i+i,\hspace{1mm}r_i}=\begin{cases}\text{right input}\hspace{1cm}r_i=0\\1\hspace{2.2cm}\text{otherwise}\end{cases}`$
                               

If our processing machine has 32 registers, then the size of the input vector $`X`$ will be 32. Therefore, $`n_i=32`$ and $`X=(x_1,x_2,...,x_{32})`$ where $`x_i`$ corresponds to $`i^{th}`$ register, $`R_i`$. Also, $`z=(1,x_1,x_2,..x_{32},w_1,..,w_{n_g-n_r},y_1,..,y_{n_r})`$ where $`n_r`$ is the number of registers that change during a program execution. For example, assume the first gate in a computation is the instruction "add $`R_1`$ , $`R_1`$, 5", which means $`R_1^{(2)}=R_1^{(1)}+5`$ . In the above "for" loop in step $`i=0`$, $`s_0`$="Addition", $`l_0=1`$, and $`r_0=0`$, hence $`C_{1+32,\hspace{1mm}1+32}=1`$ , $`A_{1+32,\hspace{1mm}0}=1`$, , and $`B_{{1+32},\hspace{1mm}0}=5`$.

## 2-1- PFR Commitment

PFR aims to prove the target program is a function with mentioned characteristics in $`A, B, C`$. PFR function will be edited later.&#x20;
$`Commit(ck,m_f=(A,B,C)\in \textit{M}_f,s\in R)`$:  This function outputs &#x20;
$`Com_{PFR}=(Com_{PFR}^0,Com_{PFR}^1,Com_{PFR}^2,Com_{PFR}^3,Com_{PFR}^4,Com_{PFR}^5,Com_{PFR}^6,Com_{PFR}^7,Com_{PFR}^8)`$&#x20;

as following:

&#x20;1 - The Prover selects randomness $`s=(s_1,...,s_{s_{AHP}(0)})`$ of randomness space $`R`$.

&#x20; 2- The Prover calculates $`\overrightarrow{O}_{PFR}=Enc(m_f=(A,B,C))`$ as encoded index as following:

The Prover encodes each matrix $`A, B`$ and $`C`$ by three polynomials. The matrix $`N`$, $`N\in\{A, B, C\}`$, is encoded by polynomials $`row_{PFR_N}(x)`$, $`col_{PFR_N}(x)`$ and $`val_{PFR_N}(x)`$ so that $`row_{PFR_N}(\gamma^i)=\omega^{r_i}`$, $`col_{PFR_N}(\gamma^i)=\omega^{c_i}`$ and $`val_{PFR_N}(\gamma^i)=v_i`$ for $`i\in\{0,1,2,..,m-1\}`$ where  $`m=2n_g`$ is maximum of the number of nonzero entries in the  matrix $`N`$, The value of  $`n=n_g+n_i+1`$ is the order of the matrix.  Also, $`\gamma`$ is a generator of  multiplicative subgroup $`\mathbb{K}`$ of  $`\mathbb{F}`$ of order $`m`$ ($`\mathbb{K}=<\gamma>`$ and $`|\mathbb{K}|=m`$) and  $`\omega`$ is a generator of multiplicative subgroup $`\mathbb{H}`$ of $`\mathbb{F}`$ of order $`n`$ ($`\mathbb{H}=<\omega>`$ and $`|\mathbb{H}|=n`$).  Also $`r_i,c_i\in \{0,1,...,n-1\}`$ and $`v_i\in \mathbb{F}`$ are row number, column number and value of $`i^{th}`$ nonzero entry, respectively. Then, lets   $`O_{PFR}=(row_{PFR_{A_0}},....,row_{PFR_{A_{m-1}}},col_{PFR_{A_0}},...,col_{PFR_{A_{m-1}}},val_{PFR_{A_0}},...,val_{PFR_{A_{m-1}}},`$ $`row_{PFR_{B_0}},...,row_{PFR_{B_{m-1}}},col_{PFR_{B_0}},...,col_{PFR_{B_{m-1}}},val_{PFR_{B_0}},....,val_{PFR_{C_{m-1}}},`$ 
$`row_{PFR_{C_0}},...,row_{PFR_{C_{m-1}}},col_{PFR_{C_0}},...col_{PFR_{C_{m-1}}},val_{PFR_{C_0}},...,val_{PFR_{C_{m-1}}})`$

where $`row_{PFR_{N_i}}`$, $`col_{PFR_{N_i}}`$ and  $`val_{PFR_{N_i}}`$ are coefficient of $`x^i`$ of polynomials $`row_{PFR_N}(x)`$, $`col_{PFR_N}(x)`$ and $`val_{PFR_N}(x)`$ , respectively. The vector $`O_{PFR}`$ is called as  encoded index.

3- The Prover calculates $`Com_{PFR_T}=PC.Commit(ck,T,d_{AHP}(N,0,i)=m,r_{T})`$ for each polynomial $`T(x)`$. Note that $`T\in\{row_{PFR_N},col_{PFR_N},val_{PFR_N}\hspace{2mm}|\hspace{2mm}N\in \{A,B,C\}\}`$.

For example, if the polynomial commitment scheme $`KZG`$ is used, then \
$`Com_{T}=\sum_{i=0}^{deg_T}a_ig\tau^i=\sum_{i=0}^{deg_T}a_ick(i)`$  where  $`a_i`$ is coefficient of $`x^i`$ in polynomial $`T(x)`$.&#x20;

Size of Commitment: $`|Com_{PFR}|=9`$.

4- The Prover sends $`Com_{PFR}`$ to the Verifier.

CommitmentId= (SHA256(deviceType + deviceIdType + deviceModel + manufacturer + softwareVersion + creationTime))

## 2-2- AHP Commitment &#x20;

As mentioned before AHP phase aims, without revealing any information about function $`f`$, to prove that $`y=f(x)`$ for public $`x`$ and $`y`$. Now, we create a commitment for Algebraic Holographic Proof (AHP), $`AHP\hspace{1mm}Com`$ , in this section.&#x20;

$`Commit(ck',m_f=(A,B,C)\in \textit{M}_f,s\in R)`$: This function outputs 

$`Com_{AHP}=(Com_{AHP}^0,Com_{AHP}^1,Com_{AHP}^2,Com_{AHP}^3,Com_{AHP}^4,Com_{AHP}^5,Com_{AHP}^6,Com_{AHP}^7,Com_{AHP}^8)`$&#x20;
, here $`ck'(i)=ck(i )\hspace{1mm}r'^i`$ with random $`r'`$. &#x20;

&#x20;1 - The Prover selects random $`s=(s_1,...s_{s_{AHP}(0)})`$ from random space $`R`$. Note that $`s_{AHP}(0)=9`$ as explained in the setup phase. &#x20;2- The Prover calculates $`\overrightarrow{O}_{AHP}=Enc(m_f=(A,B,C))`$ as encoded index as following:

* Considering $`\gamma`$ as a generator of  multiplicative subgroup $`\mathbb{K}`$ of $`\mathbb{F}`$ of order $`m`$ (i.e., $`\mathbb{K}=<\gamma>`$ and $`|\mathbb{K}|=m`$), $`\omega`$ as a generator of multiplicative subgroup $`\mathbb{H}`$ of $`\mathbb{F}`$ of order $`n`$ (i.e., $`\mathbb{H}=<\omega>`$ and $`|\mathbb{H}|=n`$), for each matrix $`N\in \{A,B,C\}`$, we generate 3 polynomials $`row_{AHP_N}(x)`$,  $`col_{AHP_N}(x)`$, and  $`val_{AHP_N}(x)`$ as described in the following steps:
* The polynomial $`row_{AHP_N}:\mathbb{K}\to\mathbb{H}`$ is constructed by $`row_{AHP_N}(k=\gamma^i)=\omega^{r_i}`$ for $`0\leq i\leq ||N||-1`$ where $`||N||`$ is the number of nonzero entries in $`N`$, and $`r_i\in \{0,1,...,n-1\}`$ is the row number of  $`i^{th}`$ nonzero entry and otherwise, $`row_{AHP_N}(k)`$ is an arbitrary element in $`\mathbb{H}`$. Note that $`i`$ starts from zero. This step generate 3 polynomials; $`row_{AHP_A}(x)`$, $`row_{AHP_B}(x)`$, $`row_{AHP_C}(x)`$.
* The polynomial $`col_{AHP_N}:\mathbb{K}\to\mathbb{H}`$ is constructed by $`col_{AHP_N}(k=\gamma^i)=\omega^{c_i}`$ for $`0\leq i\leq ||N||-1`$ and $`c_i\in \{0,1,...,n-1\}`$ is column number of  $`i^{th}`$ nonzero entry and otherwise $`col_{AHP_N}(k)`$ returns an arbitrary element in $`\mathbb{H}`$.  This step generate 3 polynomials; $`col_{AHP_A}(x)`$, $`col_{AHP_B}(x)`$, $`col_{AHP_C}(x)`$.
* The polynomial $`val_{AHP_N}:\mathbb{K}\to\mathbb{H}`$ is constructed by $`val_{AHP_N}(k=\gamma^i)=\frac{v_i}{u_{\mathbb{H}}(row_{AHP_N}(k),row_{AHP_N}(k))u_{\mathbb{H}}(col_{AHP_N}(k),col_{AHP_N}(k))}`$ for $`0\leq i\leq ||N||-1`$ where $`v_i`$ is value of  $`i^{th}`$ nonzero entry and otherwise $`val_{AHP_N}(k)`$ returns zero where for each $`x \in \mathbb{H}`$, $`u_{\mathbb{H}}(x,x)=|\mathbb{H}|x^{|\mathbb{H}|-1}`$.

Now, we define $`\hat{row}_{AHP_N}`$, $`\hat{col}_{AHP_N}`$ and $`\hat{val}_{AHP_N}`$ as domain-extend of polynomials $`row_{AHP_N}`$, $`col_{AHP_N}`$ and $`val_{AHP_N}`$ where their domains are extended from subgroup $`\mathbb{K}`$ to filed  $`\mathbb{F}`$. Therefore, $`\forall k \in \mathbb{K}`$, $`row_{AHP_N}(k) = \hat{row}_{AHP_N}(k)`$, $`col_{AHP_N}(k) = \hat{col}_{AHP_N}(k)`$, and $`val_{AHP_N}(k) = \hat{val}_{AHP_N}(k)`$.

$`\overrightarrow{O}_{AHP}`$=  
$`(\hat{row}_{AHP_{A_0}},...,\hat{row}_{AHP_{A_{m-1}}},\hat{col}_{AHP_{A_0}},...,\hat{col}_{AHP_{A_{m-1}}},\hat{val}_{AHP_{A_0}},...,\hat{val}_{AHP_{A_{m-1}}},\hat{row}_{AHP_{B_0}},...,\hat{row}_{AHP_{B_{m-1}}},\hat{col}_{AHP_{B_0}},....`$ 

$`,\hat{col}_{AHP_{B_{m-1}}},\hat{val}_{AHP_{B_0}},...,\hat{val}_{AHP_{B_{m-1}}},\hat{row}_{AHP_{C_0}},...,\hat{row}_{AHP_{C_{m-1}}},\hat{col}_{AHP_{C_0}},...,\hat{col}_{AHP_{C_{m-1}}},\hat{val}_{AHP_{C_0}},....,\hat{val}_{AHP_{C_{m-1}}})`$

where $`\hat{row}_{AHP_{N_i}}`$, $`\hat{col}_{AHP_{N_i}}`$ and $`\hat{val}_{AHP_{N_i}}`$ are coefficient of $`x^i`$ of polynomials $`\hat{row}_{AHP_N}(x)`$, $`\hat{col}_{AHP_N}(x)`$ and $`\hat{val}_{AHP_N}(x)`$, respectively. The vector $`\overrightarrow{O}_{AHP}`$ is called the **encoded index**.&#x20;

3- The Prover calculates commitment for polynomial $`T\in`$ &lcub; $`\hat{row}_{AHP_N},\hat{col}_{AHP_N},\hat{val}_{AHP_N}\hspace{2mm}|\hspace{2mm}N\in\{A,B,C\}`$ &rcub; as $`Com_{AHP_T}=PC.Commit(ck',T,d_{AHP}(N,0,i)=m,s_i)`$.

For example, if the polynomial commitment scheme $`KZG`$ is used, then\
$`Com_{AHP_T}=\sum_{i=0}^{deg_T}a_ick'(i)`$ where $`a_i`$ is coefficient of $`x^i`$ in polynomial $`T(x)`$ are calculated by the Prover as follows: \
$`Com_{AHP}^0=\sum_{i=0}^{deg_{\hat{row}_{AHP_A}(x)}}\hat{row}_{AHP_{A_i}}\hspace{1.1mm}ck'(i)`$,  \
&#x20;$`Com_{AHP}^1=\sum_{i=0}^{deg_{\hat{col}0_{AHP_A}(x)}}\hat{col}_{AHP_{A_i}}\hspace{1.1mm}ck'(i)`$,  \
&#x20;$`Com_{AHP}^2=\sum_{i=0}^{deg_{\hat{val}_{AHP_A}(x)}}\hat{val}_{AHP_{A_i}}\hspace{1.1mm}ck'(i)`$,\
$`Com_{AHP}^3=\sum_{i=0}^{deg_{\hat{row}_{AHP_B}(x)}}\hat{row}_{AHP_{B_i}}\hspace{1.1mm}ck'(i)`$,  \
$`Com_{AHP}^4=\sum_{i=0}^{deg_{\hat{col}_{AHP_B}}(x)}\hat{col}_{AHP_{B_i}}\hspace{1.1mm}ck'(i)`$,   \
$`Com_{AHP}^5=\sum_{i=0}^{deg_{\hat{val}_{AHP_B}(x)}}\hat{val}_{AHP_{B_i}}\hspace{1.1mm}ck'(i)`$, \
$`Com_{AHP}^6=\sum_{i=0}^{deg_{\hat{row}_{AHP_C}(x)}}\hat{row}_{AHP_{C_i}}\hspace{1.1mm}ck'(i)`$,  \
&#x20;$`Com_{AHP}^7=\sum_{i=0}^{deg_{\hat{col}_{AHP_C}(x)}}\hat{col}_{AHP_{C_i}}\hspace{1.1mm}ck'(i)`$,   \
$`Com_{AHP}^8=\sum_{i=0}^{deg_{\hat{val}_{AHP_C}(x)}}\hat{val}_{AHP_{C_i}}\hspace{1.1mm}ck'(i)`$.

4- The prover send the calculated commitment values to the Verifier.

## 2-3- PFR and AHP Commitment.json File Format
A publicly accessible file to be published on a public repository, such as a blockchain.
```
{
    "commitmentId": String,
    "deviceType": String,
    "deviceIdType": String,
    "deviceModel": String,
    "manufacturer": String,
    "softwareVersion": String,
    "class": 32-bit Integer,
    "m": 64-bit Integer,
    "n": 64-bit Integer,
    "p": 64-bit Integer,
    "g": 64-bit Integer,   
        
    // PFR Commitment   
    "row_PFR_A": 64-bit Array,
    "col_PFR_A": 64-bit Array,
    "val_PFR_A": 64-bit Array,
    "row_PFR_B": 64-bit Array,
    "col_PFR_B": 64-bit Array,
    "val_PFR_B": 64-bit Array,
    "row_PFR_C": 64-bit Array,
    "col_PFR_C": 64-bit Array,
    "val_PFR_C": 64-bit Array,
    
    "Com_PFR0": 64-bit Integer,
    "Com_PFR1": 64-bit Integer,
    "Com_PFR2": 64-bit Integer,
    "Com_PFR3": 64-bit Integer,
    "Com_PFR4": 64-bit Integer,
    "Com_PFR5": 64-bit Integer,
    "Com_PFR6": 64-bit Integer,
    "Com_PFR7": 64-bit Integer,
    "Com_PFR8": 64-bit Integer,   

    // AHP Commitment
    "row_AHP_A": 64-bit Array,
    "col_AHP_A": 64-bit Array,
    "val_AHP_A": 64-bit Array,
    "row_AHP_B": 64-bit Array,
    "col_AHP_B": 64-bit Array,
    "val_AHP_B": 64-bit Array,
    "row_AHP_C": 64-bit Array,
    "col_AHP_C": 64-bit Array,
    "val_AHP_C": 64-bit Array,
    
    "Com_AHP0": 64-bit Integer,
    "Com_AHP1": 64-bit Integer,
    "Com_AHP2": 64-bit Integer,
    "Com_AHP3": 64-bit Integer,
    "Com_AHP4": 64-bit Integer,
    "Com_AHP5": 64-bit Integer,
    "Com_AHP6": 64-bit Integer,
    "Com_AHP7": 64-bit Integer,
    "Com_AHP8": 64-bit Integer,    
    
    "curve": String,
    "polynomialCommitment": String
}
```
* **`commitmentId`**: Unique identifier for the commitment.
* **`deviceType`**: Type of the IoT device (e.g., 'Sensor', 'Actuator', Car).
* **`deviceIdType`**: Type of the device identifier (e.g., 'MAC', 'VIN').
* **`deviceModel`**: Model of the IoT device.
* **`manufacturer`**: Manufacturer of the IoT device (e.g., 'Siemens', 'Tesla').
* **`softwareVersion`**: Software or firmware version of the device.

## Param.json File Format


# 2- For logical opcode "and"





# 3-Example 1 (for math opcode)
Assume the following sample code:\
\
\
mul R1, R1, 5                              => Gate 1,   p=181\
add R1, R1, 11                             => Gate 2,  p=181\
mul  R1, R1, 26                          => Gate 3,  p=181




The constraints are as follows considering $$p=181$$:

&#x20;               \
$$R_1^{(2)}-5R_1^{(1)}=0$$                                 \
$$R_1^{(3)}-R_1^{(2)}-11=0$$                        \
$$R_1^{(4)}-26R_1^{(3)}=0$$


To keep the example simple and understandable, we continue with $$n_g=3$$ and $$n_i=1$$.

The Prover calculates square matrices $$A$$, $$B$$ and $$C$$ of order $$n_g+n_i+1=3+1+1=5$$ based on above construction:

$$
A=\begin{bmatrix} 
0&0&0&0&0\\ 
0&0&0&0&0\\ 
0&1&0&0&0\\ 
1&0&0&0&0\\ 
0&0&0&1&0
\end{bmatrix}
$$

$$
B=\begin{bmatrix}
0&0&0&0&0\\
0&0&0&0&0\\
5&0&0&0&0\\
11&0&1&0&0\\
26&0&0&0&0
\end{bmatrix}
$$

$$
C=\begin{bmatrix}
0&0&0&0&0\\
0&0&0&0&0\\
0&0&1&0&0\\
0&0&0&1&0\\
0&0&0&0&1
\end{bmatrix}
$$

At we see, the matrices $$A$$ and $$B$$ are $$2-SLT$$ and matrix $$C$$ is $$2-Diag$$. Also $$Az\hspace{1mm}o\hspace{1mm}Bz=Cz$$.

We consider multiplicative subgroup $$\mathbb{H}$$ of order $$n=n_g+n_i+1=5$$ with generator\
&#x20;$$\omega=2^{36}\equiv 59 (\textrm{mod}\hspace{1mm}181)$$. Note that if $$g$$ is a generator of field $$\mathbb{F}$$ of order $$p$$, then, $$g^{\frac{p-1}{n}}$$ is a generator of a multiplicative subgroup of it of order $$n$$. Therefore, $$\mathbb{H}=$$ &lcub; $$1,\omega,\omega^2,\omega^3,\omega^4$$ &rcub; = &lcub; $$1,59,42,125,135$$ &rcub;.

Also, consider multiplicative subgroup $$\mathbb{K}$$ of order $$m=2n_g=6$$ where $$t=n_i+1=2$$ with generator $$\gamma=g^{\frac{p-1}{m}}=2^{30}\equiv49(\textrm{mod}\hspace{1mm}181)$$. Therefore, $$\mathbb{K}=$$ &lcub; $$1,\gamma,\gamma^2,...,\gamma^5$$ &rcub; = &lcub; $$1,49,48,180,132,133$$ &rcub; .

### &#x20;PFR Commitment

$$Commit(ck=(2,66,83,91,96,24,2,66,83),m_f=(A,B,C),s\in R)$$:&#x20;

1-  The Prover Selects  $$s=(s_1,...,s_{s_{AHP}(0)})$$ of random space $$R$$.

2- The Prover calculates $$\overrightarrow{O}=Enc(m_f=(A,B,C))$$ as encoded index as following:.

First, calculates the polynomial $$row_{PFR_A}(x)$$. Since matrix $$A$$ has  three non-zero entries that the first of them is in the second row, so $$c_0=2$$ and $$row_{PFR_A}(\gamma^0)=\omega^2$$ , note that rows numbered of zero, the second is in the third row, so $$c_1=3$$ and $$row_{PFR_A}(\gamma^1)=\omega^3$$ and the third is in the fourth row, so $$c_2=4$$ and  $$row_{PFR_A}(\gamma^2)=\omega^4$$.  Note that to construct all three polynomials, we read the entries in the matrix in row or column order. Here they are read in row order.

According to the values ​​defined for $$\gamma$$ and $$\omega$$, we have $$row_{PFR_A}(1)=42$$, $$row_{PFR_A}(43)=125$$ and $$row_{PFR_A}(39)=135$$. Therefore based on Lagrange polynomials, have $$row_{PFR_A}(x)=\sum_{i=1}^{3}y_iL_i(x)$$, so $$row_{PFR_A}(x)=42L_1(x)+125L_2(x)+135L_3(x)$$, where $$L_1(x)=\frac{(x-43)(x-39)}{(1-43)(1-39)}=\frac{(x-43)(x-39)}{(-42)(-38)}$$. Now, since $$-42\equiv139\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$, $$-38\equiv143\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$, $$-43\equiv138\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ and $$-39\equiv142\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ ,  therefore $$L_1(x)=\frac{(x+138)(x+142)}{(139)(143)}$$ and since $$(139)(143)\equiv 148\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ and $$148^{-1}\equiv 170\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ , have $$L_1(x)=170(x+138)(x+142)=170x^2+178x+15$$ .  We get in a similar way that $$L_2(x)=167x^2+17x+178$$ and $$L_3(x)=25x^2+167x+170$$ . Therefore $$row_{PFR_A}(x)=77x^2+109x+37$$ .

Now,  calculates $$col_{PFR_A}(x)$$. Since  matrix $$A$$ has  three non-zero entries that the first of them is in the first column, so $$r_0=1$$ and $$col_{PFR_A}(\gamma^0)=\omega^1$$ , note that columns numbered of zero, the second is in the zero column, so $$r_1=0$$ and $$col_{PFR_A}(\gamma^1)=\omega^0$$ and the third is in the third column, so $$r_2=3$$ and  $$col_{PFR_A}(\gamma^2)=\omega^3$$.  Therefore $$col_{PFR_A}(1)=59$$, $$col_{PFR_A}(43)=1$$ and $$col_{PFR_A}(39)=125$$. So $$col_{PFR_A}(x)=59L_1(x)+L_2(x)+125L_3(x)=109x^2+81x+50$$.&#x20;

Now, calculates $$val_{PFR_A}(x)$$. Since matrix $$A$$ has  three non-zero entries such that the value of all of them is one, therefore $$v_0=v_1=v_2=1$$. So, $$val_{PFR_A}(x)=L_1(x)+L_2(x)+L_3(x)=1$$.

Therefore, the matrix $$A$$ is encoded by   $$row_{PFR_A}(x)=77x^2+109x+37$$, $$col_{PFR_A}(x)=109x^2+81x+50$$ and $$val_{PFR_A}(x)=1$$.

Now,  encodes the matrix $$B$$. First, calculates the polynomial $$row_{PFR_B}(x)$$. Since matrix $$B$$ has four non-zero entries such that the first of them is in the second row, so $$c_0=2$$ and $$row_{PFR_B}(\gamma^0)=\omega^2$$ . The second and the third are in the third row, so $$c_1=c_2=3$$ and $$row_{PFR_B}(\gamma^1)=row_{PFR_B}(\gamma^2)=\omega^3$$ and the fourth is in the fourth row, so $$c_3=4$$ and  $$row_{PFR_B}(\gamma^3)=\omega^4$$.  Therefore, $$row_{PFR_B}(1)=42$$, $$row_{PFR_B}(43)=125$$, $$row_{PFR_B}(39)=125$$ and $$row_{PFR_B}(48)=135$$. So $$row_{PFR_B}(x)=42L_1(x)+125L_2(x)+125L_3(x)+135L_4(x)$$ where $$L_1(x)=\frac{(x-43)(x-39)(x-48)}{(1-43)(1-39)(1-48)}=\frac{(x+138)(x+142)(x+133)}{(139)(143)(134)}=\frac{(x+138)(x+142)(x+133)}{103}$$. Since $$103^{-1}\equiv58\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$, so $$L_1(x)=58(x+138)(x+142)(x+133)=58x^3+62x^2+116x+127$$. We get in a similar way that $$L_2(x)=39x^3+7x^2+19x+116$$, $$L_3(x)=138x^3+155x^2+7x+62$$ and $$L_4(x)=127x^3+138x^2+39x+58$$. Therefore $$row_{PFR_B}(x)=76x^3+35x^2+174x+119$$.

Now, calculates $$col_{PFR_B}(x)$$. Since  matrix $$B$$ has  four non-zero entries that the first, second and fourth of them are in zero column, so $$r_0=r_1=r_3=0$$ and $$col_{PFR_B}(\gamma^0)=col_{PFR_B}(\gamma^1)=col_{PFR_B}(\gamma^3)=\omega^0$$ and the third is in the second column, so $$r_2=2$$ and $$col_{PFR_B}(\gamma^2)=\omega^2$$ .  Therefore $$col_{PFR_B}(1)=1$$, $$col_{PFR_B}(43)=1$$, $$col_{PFR_B}(39)=42$$ and $$col_{PFR_B}(48)=1$$. So $$col_{PFR_B}(x)=L_1(x)+L_2(x)+42L_3(x)+L_4(x)=47x^3+20x^2+106x+9$$.

Now, calculates $$val_{PFR_B}(x)$$. Since matrix $$B$$ has four non-zero entries that value of them are $$5$$, $$11$$, $$1$$ and $$26$$, respectively. Therefore $$v_0=v_1=v_2=1$$ $$val_{PFR_B}(\gamma^0)=5$$, $$val_{PFR_B}(\gamma^1)=11$$, $$val_{PFR_B}(\gamma^2)=1$$ and $$val_{PFR_B}(\gamma^3)=26$$. So,  $$val_{PFR_B}(1)=5$$, $$val_{PFR_B}(43)=11$$, $$val_{PFR_B}(39)=1$$ and $$val_{PFR_B}(48)=26$$. Therefore,  $$val_{PFR_B}(x)=5L_1(x)+11L_2(x)+L_3(x)+26L_4(x)=177x^3+148x^2+42$$.

Therefore, the matrix $$B$$ is encoded by $$row_{PFR_B}(x)=76x^3+35x^2+174x+119$$, $$col_{PFR_B}(x)=47x^3+20x^2+106x+9$$ and  $$val_{PFR_B}(x)=177x^3+148x^2+42$$.

Now, calculates polynomial $$row_{PFR_C}(x)$$.  In a similar way, Since  matrix $$C$$ has  three non-zero entries that are in the third, fourth and fifth rows, therefore  $$row_{PFR_C}(\gamma^0)=\omega^2$$ ,  $$row_{PFR_C}(\gamma^1)=\omega^3$$ and  $$row_{PFR_C}(\gamma^2)=\omega^4$$.  Then  $$row_{PFR_C}(1)=42$$ ,  $$row_{PFR_C}(43)=125$$ and  $$row_{PFR_C}(39)=135$$. So  $$row_{PFR_C}(x)=42L_1(x)+125L_2(x)+135L_3(x)$$, therefore $$row_{PFR_C}(x)=77x^2+109x+37$$.

Now, since $$C$$ is a diagonal matrix, polynomials $$row_{PFR_C}(x)$$ and $$col_{PFR_C}(x)$$ are equal. Also, since the matrix $$C$$ has  three non-zero entries such that the value of all of them is one, therefore $$v_0=v_1=v_2=1$$. So, $$val_{PFR_C}(x)=L_1(x)+L_2(x)+L_3(x)=1$$.

Therefore, the matrix $$C$$ is encoded by  $$row_{PFR_C}(x)=77x^2+109x+37$$, $$col_{PFR_C}(x)=77x^2+109x+37$$ and $$val_{PFR_C}(x)=1$$. Therefore, encoding of $$m_f=(A,B,C)$$ calculates as following: $$\overrightarrow{O}_{PFR}=(37,109,77,0,0,0,0,0,0,50,81,109,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,119,174,35,76,0,0,0,0,0,9,106,20,47,0,0,0,0,0,42,0,148,177,0,0,0,0,0,37,109,77,0,0,0,0,0,0,37,109,77,0,0,0,0,0,0,37,109,77,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0)$$

3- The Prover calculates commitment by using of KZG commitment scheme  as following:

$$Com_{T}=\sum_{i=0}^{deg_T}a_ig\tau^i=\sum_{i=0}^{deg_T}a_ick(i)$$  where  $$a_i$$ is coefficient of $$x^i$$ in polynomial  $$T(x)$$.

Therefore&#x20;

$$Com_{PFR}^0=\sum_{i=0}^{2}row_{PFR_{A_i}}(g\tau^i)=\sum_{i=0}^{2}row_{PFR_{A_i}}ck(i)=37ck(0)+109ck(1)+77ck(2)=37\times2+109\times 57+77\times 86\equiv\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$

$$Com_{PFR}^1=$$

\
$$Com_{PFR}^2=$$

and similarly

$$Com_{PFR}^3=$$, $$Com_{PFR}^4=$$, $$Com_{PFR}^5=$$, $$Com_{PFR}^6=$$, $$Com_{PFR}^7=$$ and $$Com_{PFR}^8=$$.

4- The Prover sends $$Com_{PFR}=$$ to the Verifier.

### &#x20;AHP Commitment

$$Commit(ck,m_f=(A,B,C),s\in R)$$:&#x20;

1 -  The Prover Selects  $$s=(s_1,...,s_{s_{AHP}(0)})$$ of random space $$R$$.\
&#x20; 2- The Prover calculates $$\overrightarrow{O}_{AHP}=Enc(m_f=(A,B,C))$$ as encoded index as following:

The polynomial $$row_{AHP_A}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; with $$row_{AHP_A}(k=\gamma^i)=\omega^{r_i}$$ for $$1\leq i\leq ||A||$$ , and otherwise $$row_{AHP_A}(k)$$ returns an arbitrary element in $$\mathbb{H}$$. \
So $$row_{AHP_A}(k)$$ on $$\mathbb{K}$$ is a polynomial so that $$row_{AHP_A}(1)=42$$ , $$row_{AHP_A}(49)=125$$, $$row_{AHP_A}(48)=135$$ and otherwise $$row_{AHP_A}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example $$row_{AHP_A}(180)=125$$, $$AHProw_A(132)=135$$, $$AHProw_A(133)=1$$ . Therefore, $$row_{AHP_A}(x)=\sum_{i=1}^{6}y_iL_i(x)=162x^5+62x^4+161x^3+169x^2+88x+124$$.

Also,  $$col_{AHP_A}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; with $$col_{AHP_A}(k=\gamma^i)=\omega^{c_i}$$ for $$1\leq i\leq ||A||$$ and otherwise $$col_{AHP_A}(k)$$ returns an arbitrary element in $$\mathbb{H}$$. \
So $$col_{AHP_A}(k)$$ on $$\mathbb{K}$$ is a polynomial so that $$col_{AHP_A}(1)=59$$ , $$col_{AHP_A}(49)=1$$, $$col_{AHP_A}(48)=125$$ and otherwise  $$col_{AHP_A}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example $$col_{AHP_A}(180)=125$$, $$col_{AHP_A}(132)=135$$ and $$col_{AHP_A}(133)=1$$. Therefore, $$col_{AHP_A}(x)=\sum_{i=1}^{6}y_iL_i(x)=128x^5+150x^4+32x^3+109x^2+169x+14$$

and ,  $$val_{AHP_A}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; with $$val_{AHP_A}(k=\gamma^i)=\frac{v_i}{u_{\mathbb{H}}(row_{AHP_A}(k),row_{AHP_A}(k))u_{\mathbb{H}}(col_{AHP_A}(k),col_{AHP_A}(k))}$$ for $$1\leq i\leq ||A||$$ where $$v_i$$ is value of  $$i^{th}$$ nonzero entry and otherwise $$val_{AHP_A}(k)$$ returns zero. Note that based on definition of $$u_{\mathbb{H}}(x,y)$$, for each $$x \in \mathbb{H}$$, $$u_{\mathbb{H}}(x,x)=|\mathbb{H}|x^{|\mathbb{H}|-1}=5x^4$$. So $$val_{AHP_A}(1)=\frac{1}{(5row_{AHP_A}^4(1))(5col_{AHP_A}^4(1))}=\frac{1}{5\times 42^4\times5\times59^4}=\frac{1}{145}\equiv 5\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$, $$val_{AHP_A}(49)=\frac{1}{(5row_{AHP_A}^4(49))(5col_{AHP_A}^4(49))}=\frac{1}{5\times 125^4\times5\times1^4}=\frac{1}{145}\equiv 5\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ , $$val_{AHP_A}(48)=\frac{1}{(5row_{AHP_A}^4(48))(5col_{AHP_A}^4(48))}=\frac{1}{5\times 135^4\times5\times 125^4}=\frac{1}{48}\equiv 132\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ and $$val_{AHP_A}(k)=0$$ for $$k\in \mathbb{K}-$$ &lcub; $$1,49,48$$ &rcub;. Therefore $$val_{AHP_A}(x)=\sum_{i=1}^{6}y_iL_i(x)=72x^5+79x^4+22x^3+111x^2+180x+84$$.

Now, $$\hat{row_{AHP_A}}$$, $$\hat{col_{AHP_A}}$$ and $$\hat{val_{AHP_A}}$$ are extensions of $$row_{AHP_A}$$, $$col_{AHP_A}$$ and $$val_{AHP_A}$$ so that are agree on $$\mathbb{K}$$.&#x20;

Similarly, $$row_{AHP_B}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; so that  $$row_{AHP_B}(1)=42$$, $$row_{AHP_B}(49)=125$$,  $$row_{AHP_B}(48)=125$$, $$row_{AHP_B}(180)=135$$ and for the rest values of $$\mathbb{K}$$,  $$row_{AHP_B}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example  $$row_{AHP_B}(132)=135$$ and $$row_{AHP_B}(133)=1$$. Therefore $$row_{AHP_B}(x)=\sum_{i=1}^{6}y_iL_i(x)=20x^5+85x^4+37x^3+151x^2+168x+124$$.

Also,  $$col_{AHP_B}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; so that $$col_{AHP_B}(1)=1$$ , $$col_{AHP_B}(49)=1$$, $$col_{AHP_B}(48)=42$$, $$col_{AHP_B}(180)=1$$ and for the rest values of $$\mathbb{K}$$ , $$col_{AHP_B}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example  $$col_{AHP_B}(132)=135$$ and $$col_{AHP_B}(133)=1$$. Therefore $$col_{AHP_B}(x)=\sum_{i=1}^{6}y_iL_i(x)=18x^5+164x^4+180x^3+18x^2+164x$$

and ,  $$val_{AHP_B}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; so that  $$val_{AHP_B}(1)=\frac{5}{(5row_{AHP_B}^4(1))(5col_{AHP_B}^4(1))}=\frac{5}{5\times 42^4\times5\times1^4}=\frac{5}{48}\equiv 117\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$, $$val_{AHP_B}(49)=\frac{11}{(5row_{AHP_B}^4(49))(5col_{AHP_B}^4(49))}=\frac{11}{5\times 125^4\times5\times1^4}=\frac{11}{145}\equiv 55\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ , $$val_{AHP_B}(48)=\frac{1}{(5row_{AHP_B}^4(48))(5col_{AHP_B}^4(48))}=\frac{1}{5\times 125^4\times5\times 42^4}=\frac{1}{25}\equiv 29\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ , $$val_{AHP_B}(180)=\frac{26}{(5row_{AHP_B}^4(180))(5col_{AHP_B}^4(180))}=\frac{26}{5\times 135^4\times5\times 1^4}=\frac{26}{27}\equiv 68\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ and $$val_{AHP_B}(k)=0$$ for $$k\in \mathbb{K}-\{1,49,48,180\}$$. Therefore $$val_{AHP_B}(x)=\sum_{i=1}^{6}y_iL_i(x)=86x^5+53x^4+34x^3+55x^2+176x+75$$.

Now, $$\hat{row_{AHP_B}}$$, $$\hat{col_{AHP_B}}$$ and $$\hat{val_{AHP_B}}$$ are extensions of $$row_{AHP_B}$$, $$col_{AHP_B}$$ and $$val_{AHP_B}$$ so that are agree on $$\mathbb{K}$$.&#x20;

Similarly, $$row_{AHP_C}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; so that  $$row_{AHP_C}(1)=42$$, $$row_{AHP_C}(49)=125$$,  $$row_{AHP_C}(48)=135$$ and for the rest values of $$\mathbb{K}$$,  $$row_{AHP_C}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example  $$row_{AHP_C}(180)=125$$, $$row_{AHP_C}(132)=135$$ and $$row_{AHP_C}(133)=1$$. Therefore $$row_{AHP_C}(x)=\sum_{i=1}^{6}y_iL_i(x)=162x^5+62x^4+161x^3+169x^2+88x+124$$.

Also,  $$col_{AHP_C}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub;so that $$col_{AHP_C}(1)=42$$ , $$col_{AHP_C}(49)=125$$, $$col_{AHP_C}(48)=135$$, $$col_{AHP_C}(180)=125$$ and for the rest values of $$\mathbb{K}$$ , $$col_{AHP_C}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example  $$col_{AHP_C}(132)=135$$ and $$col_{AHP_C}(133)=1$$. Therefore $$col_{AHP_C}(x)=\sum_{i=1}^{6}y_iL_i(x)=162x^5+62x^4+161x^3+169x^2+88x+124$$.

and ,  $$val_{AHP_C}:\mathbb{K}=$$ &lcub; $$1,49,48,180,132,133$$ &rcub; $$\to\mathbb{H}=$$ &lcub; $$1,59,42,125,135$$ &rcub; so that  $$val_{AHP_C}(1)=\frac{1}{(5row_{AHP_C}^4(1))(5col_{AHP_C}^4(1))}=\frac{1}{5\times 42^4\times5\times42^4}=\frac{1}{27}\equiv 114\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$, $$val_{AHP_C}(49)=\frac{1}{(5row_{AHP_C}^4(49))(5col_{AHP_C}^4(49))}=\frac{1}{5\times 125^4\times5\times125^4}=\frac{1}{117}\equiv 82\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ , $$val_{AHP_C}(48)=\frac{1}{(5row_{AHP_C}^4(48))(5col_{AHP_C}^4(48))}=\frac{1}{5\times 135^4\times5\times135 ^4}=\frac{1}{145}\equiv 5\hspace{1mm}(\textrm{mod}\hspace{1mm}181)$$ and $$val_{AHP_C}(k)=0$$ for $$k\in \mathbb{K}-\{1,49,48\}$$. Therefore $$val_{AHP_C}(x)=\sum_{i=1}^{6}y_iL_i(x)=65x^5+61x^4+157x^3+53x^2+16x+124$$.

Now, $`\hat{row}_{AHP_C}`$, $`\hat{col}_{AHP_C}`$ and $`\hat{val}_{AHP_C}`$ are extensions of $$row_{AHP_C}$$, $$col_{AHP_C}$$ and $$val_{AHP_C}$$ so that are agree on $$\mathbb{K}$$.&#x20;

Therefore, $$\overrightarrow{O}_{AHP}=(124,88,169,161,62,162,14,169,109,32,150,128,84,180,111,22,79,$$\
$$72,124,168,151,37,85,20,0,164,18,180,164,18,75,176,55,34,53,86,124,88,169,$$\
$$161,62,162,124,88,169,161,62,162,124,16,53,157,61,65)$$.

3- The Prover calculates commitment by using of $$KZG$$ commitment scheme as following:

$$Com_{T}=\sum_{i=0}^{deg_T}a_ig\tau^i=\sum_{i=0}^{deg_T}a_ick(i)$$  where  $$a_i$$ is coefficient of $$x^i$$ in polynomial  $$T(x)$$.

4- The Prover sends


$`Com_{AHP}^0=\sum_{i=0}^{5}\hat{row}_{AHP_{A_i}}\hspace{1.1mm}ck(i)=124ck(0)+88ck(1)+169ck(2)+161ck(3)+62ck(4)+162ck(5) \equiv 166\hspace{1mm}(\textrm{mod}\hspace{1mm} 181)`$

and similarly

$$Com_{AHP}^1=36$$, $$Com_{AHP}^2=108$$, $$Com_{AHP}^3=58$$, $$Com_{AHP}^4=73$$, $$Com_{AHP}^5=157$$, $$Com_{AHP}^6=166$$, $$Com_{AHP}^7=166$$ and $$Com_{AHP}^8=36$$.

## &#x20;AHP Commitment JSON File Example 1

IoT\_Manufacturer\_Name = "zkIoT"\
IoT\_Device\_Name = "MultiSensor"\
Device\_Hardware\_Version = "1.0"\
Firmware\_Version = "1.0"\
Device Picture= <>\
Lines = \[200, 350, 4000-4010]

```
{
    "commitmentId": String,
    "deviceType": String,
    "deviceIdType": String,
    "deviceModel": String,
    "manufacturer": String,
    "softwareVersion": String,
    "class": 32-bit Integer,
    "m": 6,
    "n": 5,
    "p": 181,
    "g": 2,   
        
    // PFR Commitment   
    "row_PFR_A": 64-bit Array,
    "col_PFR_A": 64-bit Array,
    "val_PFR_A": 64-bit Array,
    "row_PFR_B": 64-bit Array,
    "col_PFR_B": 64-bit Array,
    "val_PFR_B": 64-bit Array,
    "row_PFR_C": 64-bit Array,
    "col_PFR_C": 64-bit Array,
    "val_PFR_C": 64-bit Array,
    
    "Com_PFR0": 64-bit Integer,
    "Com_PFR1": 64-bit Integer,
    "Com_PFR2": 64-bit Integer,
    "Com_PFR3": 64-bit Integer,
    "Com_PFR4": 64-bit Integer,
    "Com_PFR5": 64-bit Integer,
    "Com_PFR6": 64-bit Integer,
    "Com_PFR7": 64-bit Integer,
    "Com_PFR8": 64-bit Integer,   

    // AHP Commitment       
    "row_AHP_A":[124,88,169,161,62,162],
    "col_AHP_A":[14,169,109,32,150,128],
    "val_AHP_A":[84,180,111,22,79,72],
    "row_AHP_B":[124,168,151,37,85,20],
    "col_AHP_B":[0,164,18,180,164,18],
    "val_AHP_B":[75,176,55,34,53,86],
    "row_AHP_C":[124,88,169,161,62,162],
    "col_AHP_C":[124,88,169,161,62,162],
    "val_AHP_C":[124,16,53,157,61,65],
    
    "Com_AHP0":166,
    "Com_AHP1":36,
    "Com_AHP2":108,
    "Com_AHP3":58,
    "Com_AHP4":73,
    "Com_AHP5":157,
    "Com_AHP6":166,
    "Com_AHP7":166,
    "Com_AHP8":36,
    
    "curve": "bn128",
    "polynomialCommitment": "KZG"
}
```

#4- Example 1 (for logical opcode "and")

#5-  Example 2 (for math opcode)
Assume the following sample code:\
\
\
$$add\hspace{2mm} R_1, R_1, 5$$                              => Gate 1\
$$mul\hspace{2mm} R_2, R_2, R_{10}$$                        => Gate 2\
$$add\hspace{2mm} R_2,R_2,10$$                            => Gate 3\
$$mul\hspace{2mm} R_1,R_1,R_{19}$$                         => Gate 4


The constraints are as follows considering $$p= 1678321$$:

&#x20;              \
$$R_1^{(2)}=R_1^{(1)}+5$$                                 \
$$R_2^{(2)}=R_2^{(1)}\times R_{10}^{(1)}$$ \
$$R_2^{(3)}=R_2^{(2)}+10$$     \
$$R_1^{(3)}=R_1^{(2)}\times R_{19}^{(1)}$$                


We continue with $$n_g=4$$ and $$n_i=32$$.

The Prover calculates square matrices $$A$$, $$B$$ and $$C$$ of order $$n_g+n_i+1=4+32+1=37$$ based on above construction:

$$
A=\begin{bmatrix}
0&0&0&...&0&0&0&0\\
0&0&0&...&0&0&0&0\\
.&.&.&...&.&.&.&.\\
.&.&.&...&.&.&.&.\\
.&.&.&...&.&.&.&.\\
.&.&.&...&.&.&.&.\\
1&0&0&...&0&0&0&0\\
0&0&1&...&0&0&0&0\\
1&0&0&...&0&0&0&0\\
0&0&0&...&1&0&0&0
\end{bmatrix}
$$, 
$$
B=\begin{bmatrix}
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&...&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&...&0&0&0&0\\
.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&...&.&.&.&.\\
.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&...&.&.&.&.\\
.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&...&.&.&.&.\\
.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&.&...&.&.&.&.\\
5&1&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&...&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&1&0&0&0&0&0&0&0&0&0&..&0&0&0&0\\
10&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&...&0&1&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&1&...&0&0&0&0
\end{bmatrix}
$$ , 
$$
C=\begin{bmatrix}
0&0&...&0&0&0&0\\
0&0&...&0&0&0&0\\
.&.&...&.&.&.&.\\
.&.&...&.&.&.&.\\
.&.&...&.&.&.&.\\
.&.&...&.&.&.&.\\
0&0&...&1&0&0&0\\
0&0&...&0&1&0&0\\
0&0&...&0&0&1&0\\
0&0&...&0&0&0&1
\end{bmatrix}
$$

At we see, the matrices $$A$$ and $$B$$ are $$33-SLT$$ and matrix $$C$$ is $$33-Diag$$. Also $$Az\hspace{1mm}o\hspace{1mm}Bz=Cz$$.

We consider multiplicative subgroup $$\mathbb{H}$$ of order $$n=n_g+n_i+1=37$$ with generator\
&#x20;$$\omega=11^{\frac{p-1}{37}}\equiv 1101389 (\textrm{mod}\hspace{1mm}p)$$.  Therefore, $$\mathbb{H}=$$ &lcub; $$1,\omega,\omega^2,\omega^3,\omega^4,...,\omega^{36}$$ &rcub; = &lcub; $$1, 1101389, 876941, 1253722, 373750, 668759, 747302, 1444226, 727349, 1364683, 1298322, 1224122, 644775, 127745, 1610054, 257937,$$\
$$1257144, 1496263, 722913, 1195510, 1536124,1669124, 870923, 784349, 1262357, 1500979, 469942, 1466322, 1364193, 358753, 1173208,$$

$$586481, 1605555, 1190739, 1632256, 159545, 899305$$ &rcub;

Note that based on construction for matrices $$A$$, $$B$$ and $$C$$, we can conclude that the most number nonzero entries in $$A$$ and $$C$$ is $$n_g$$ and in $$B$$ is $$2n_g$$, therefore we can consider $$m=2n_g$$.\
Therefore, consider multiplicative subgroup $$\mathbb{K}$$ of order $$m=2n_g=8$$ with generator $$\gamma=11^{\frac{p-1}{8}}\equiv  216  (\textrm{mod}\hspace{1mm}p)$$. Therefore, $$\mathbb{K}=\{1,\gamma,\gamma^2,...,\gamma^{7}\}=\{1,216, 46656, 7770, 1678320, 1678105, 1631665, 1670551 \}$$.

### &#x20;AHP Commitment

$$Commit(ck,m_f=(A,B,C),s\in R)$$:&#x20;

1 -  The Prover Selects  $$s=(s_1,...,s_{s_{AHP}(0)})$$ of random space $$R$$.\
&#x20; 2- The Prover calculates $$\overrightarrow{O}_{AHP}=Enc(m_f=(A,B,C))$$ as encoded index as following:

The polynomial $$row_{AHP_A}:\mathbb{K}\to\mathbb{H}$$ with $$row_{AHP_A}(k=\gamma^i)=\omega^{r_i}$$ for $$1\leq i\leq ||A||$$ , and otherwise $$row_{AHP_A}(k)$$ returns an arbitrary element in $$\mathbb{H}$$. \
So $$row_{AHP_A}(k)$$ on $$\mathbb{K}$$ is a polynomial so that $$row_{AHP_A}(1)=\omega^{33}$$ , $$row_{AHP_A}(\gamma)=\omega^{34}$$, $$row_{AHP_A}(\gamma^2)=\omega^{35}$$ , $$row_{AHP_A}(\gamma^3)=\omega^{36}$$  and otherwise $$row_{AHP_A}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example $$row_{AHP_A}(\gamma^i)=\omega^i$$ for $$4\leq i\leq 7$$. Therefore,&#x20;

$$row_{AHP_A}(x)=\sum_{i=1}^{8}y_iL_i(x)=739930x^7 + 100821x^6 + 664621x^5 + 147929x^4 + 1066695x^3 + 902750x^2 + 454730x + 469905$$

Also,  $$col_{AHP_A}:\mathbb{K}\to\mathbb{H}$$ with $$col_{AHP_A}(k=\gamma^i)=\omega^{c_i}$$ for $$1\leq i\leq ||A||$$ and otherwise $$col_{AHP_A}(k)$$ returns an arbitrary element in $$\mathbb{H}$$. \
So, $$col_{AHP_A(}k)$$ on $$\mathbb{K}$$ is a polynomial so that $$col_{AHP_A}(1)=1$$ , $$col_{AHP_A}(\gamma)=\omega^2$$, $$col_{AHP_A}(\gamma^2)=1$$ , $$col_{AHP_A}(\gamma^3)=\omega^{33}$$  and  otherwise  $$col_{AHP_A}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example $$col_{AHP_A}(\gamma^i)=\omega^i$$ for $$4\leq i\leq 7$$. Therefore, $$col_{AHP_A}(x)=\sum_{i=1}^{8}y_iL_i(x)=344425x^7 + 1483132x^6 + 490249x^5 + 246919x^4 + 662128x^3 + 101801x^2 + 833805x + 872505$$

and ,  $$val_{AHP_A}:\mathbb{K}\to\mathbb{H}$$ with $$val_{AHP_A}(k=\gamma^i)=\frac{v_i}{u_{\mathbb{H}}(row_{AHP_A}(k),row_{AHP_A}(k))u_{\mathbb{H}}(col_{AHP_A}(k),col_{AHP_A}(k))}$$ for $$1\leq i\leq ||A||=4$$ where $$v_i$$ is value of  $$i^{th}$$ nonzero entry and otherwise $$val_{AHP_A}(k)$$ returns zero. Note that based on definition of $$u_{\mathbb{H}}(x,y)$$, for each $$x \in \mathbb{H}$$, $$u_{\mathbb{H}}(x,x)=|\mathbb{H}|x^{|\mathbb{H}|-1}=37x^{36}$$. So $$val_{AHP_A}(1)=\frac{1}{(37row_{AHP_A}^{36}(1))(37col_{AHP_A}^{36}(1))}=\frac{1}{37\times (\omega^{33})^{36}\times37\times1}$$, $$val_{AHP_A}(\gamma)=\frac{2}{(37row_{AHP_A}^{36}(\gamma))(37col_{AHP_A}^{36}(\gamma))}=\frac{2}{37\times (\omega^{34})^{36}\times37\times(\omega^2)^{36}}$$ , $$val_{AHP_A}(\gamma^2)=\frac{1}{(37row_{AHP_A}^{36}(\gamma^2))(37col_{AHP_A}^{36}(\gamma^2))}=\frac{1}{37\times (\omega^{35})^{36}\times37\times1}$$, $$val_{AHP_A}(\gamma^3)=\frac{7}{(37row_{AHP_A}^{36}(\gamma^3))(37col_{AHP_A}^{36}(\gamma^3))}=\frac{7}{37\times (\omega^{36})^{36}\times37\times(\omega^{33})^{36}}$$ ,\
&#x20;and $$val_{AHP_A}(k)=0$$ for $$k\in \mathbb{K}-\{1,\gamma,\gamma^2,\gamma^3\}$$. Therefore $$val_{AHP_A}(x)=\sum_{i=1}^{8}y_iL_i(x)=1349736x^7 + 870027x^6 + 189189x^5 + 1024786x^4 + 201373x^3 + 194896x^2 + 1568354x + 1218943$$

Now, $`\hat{row}_{AHP_A}`$, $`\hat{col}_{AHP_A}`$ and $`\hat{val}_{AHP_A}`$ are extensions of $`row_{AHP_A}`$, $`col_{AHP_A}`$ and $`val_{AHP_A}`$ so that are agree on $`\mathbb{K}`$.&#x20;

Similarly, $$row_{AHP_B}:\mathbb{K}\to\mathbb{H}$$ so that  $$row_{AHP_B}(1)=\omega^{33}$$, $$row_{AHP_B}(\gamma)=\omega^{33}$$,  $$row_{AHP_B}(\gamma^2)=\omega^{34}$$ ,   $$row_{AHP_B}(\gamma^3)=\omega^{35}$$, $$row_{AHP_B}(\gamma^4)=\omega^{35}$$,  $$row_{AHP_B}(\gamma^5)=\omega^{36}$$ and for the rest values of $$\mathbb{K}$$,  $$row_{AHP_B}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example  $$row_{AHP_B}(\gamma^i)=\omega^i$$ for $$6\leq i\leq 7$$.  Therefore $$row_{AHP_B}(x)=\sum_{i=1}^{8}y_iL_i(x)=745068x^7 + 1550888x^6 + 311204x^5 + 1053454x^4 + 781197x^3 + 709275x^2 + 356449x + 718167$$

Also,  $$col_{AHP_B}:\mathbb{K}\to\mathbb{H}$$ so that $$col_{AHP_B}(1)=1$$ , $$col_{AHP_B}(\gamma)=\omega$$, $$col_{AHP_B}(\gamma^2)=\omega^{10}$$,  $$col_{AHP_B}(\gamma^3)=1$$ , $$col_{AHP_B}(\gamma^4)=\omega^{34}$$, $$col_{AHP_B}(\gamma^5)=1$$  and for the rest values of $$\mathbb{K}$$ , $$col_{AHP_B}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example, $$col_{AHP_B}(\gamma^i)=\omega^i$$ for $$6\leq i\leq 7$$.  Therefore $$col_{AHP_B}(x)=\sum_{i=1}^{8}y_iL_i(x)=757883x^7 + 1334841x^6 + 941775x^5 + 1041045x^4 + 898965x^3 + 1498879x^2 + 781052x + 1137166$$

and ,  $$val_{AHP_B}:\mathbb{K}\to\mathbb{H}$$ so that  $$val_{AHP_B}(1)=\frac{5}{(37row_{AHP_B}^{36}(1))(37col_{AHP_B}^{36}(1))}=\frac{5}{37\times (\omega^{33})^{36}\times37\times1}=$$, $$val_{AHP_B}(\gamma)=\frac{1}{(37row_{AHP_B}^{36}(\gamma))(37col_{AHP_B}^{36}(\gamma))}=\frac{1}{37\times (\omega^{33})^{36}\times37\times(\omega)^{36}}$$ , \
$$val_{AHP_B}(\gamma^2)=\frac{1}{(37row_{AHP_B}^{36}(\gamma^2))(37col_{AHP_B}^{36}(\gamma^2))}=\frac{1}{37\times (\omega^{34})^{36}\times37\times1}$$ , $$val_{AHP_B}(\gamma^3)=\frac{10}{(37row_{AHP_B}^{36}(\gamma^3))(37col_{AHP_B}^{36}(\gamma^3))}=\frac{10}{37\times (\omega^{35})^{36}\times37\times1}$$, $$val_{AHP_B}(\gamma^4)=\frac{1}{(37row_{AHP_B}^{36}(\gamma^4))(37col_{AHP_B}^{36}(\gamma^4))}=\frac{1}{37\times (\omega^{35})^{36}\times37\times(\omega^{34})^{36}}$$ , $$val_{AHP_B}(\gamma^5)=\frac{1}{(37row_{AHP_B}^{36}(\gamma^5))(37col_{AHP_B}^{36}(\gamma^5))}=\frac{1}{37\times (\omega^{36})^{36}\times37\times1}$$ , \
and $$val_{AHP_B}(k)=0$$ for $$k\in \mathbb{K}-\{1,\gamma,\gamma^2,\gamma^3,\gamma^4,\gamma^5\}$$. Therefore $$val_{AHP_B}(x)=\sum_{i=1}^{8}y_iL_i(x)=1592245x^7 + 169676x^6 + 1573426x^5 + 1612428x^4 + 256156x^3 + 1249861x^2 + 995621x + 462292$$

Now, $`\hat{row}_{AHP_B}`$, $`\hat{col}_{AHP_B}`$ and $`\hat{val}_{AHP_B}`$ are extensions of $`row_{AHP_B}`$, $`col_{AHP_B}`$ and $`val_{AHP_B}`$ so that are agree on $`\mathbb{K}`$.&#x20;

Similarly, $$row_{AHP_C}:\mathbb{K}\to\mathbb{H}$$ so that  $$row_{AHP_C}(1)=\omega^{33}$$, $$row_{AHP_C}(\gamma)=\omega^{34}$$,  $$row_{AHP_C}(\gamma^2)=\omega^{35}$$, $$row_{AHP_C}(\gamma^3)=\omega^{36}$$ and for the rest values of $$\mathbb{K}$$,  $$row_{AHP_C}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example  $$row_{AHP_C}(\gamma^i)=\omega^{i}$$ for $$4\leq i\leq 7$$. Therefore $$row_{AHP_C}(x)=\sum_{i=1}^{8}y_iL_i(x)=739930x^7 + 100821x^6 + 664621x^5 + 147929x^4 + 1066695x^3 + 902750x^2 + 454730x + 469905$$

Also,  $$col_{AHP_C}:\mathbb{K}\to\mathbb{H}$$ so that $$col_{AHP_C}(1)=\omega^{33}$$ , $$col_{AHP_C}(\gamma)=\omega^{34}$$,  $$col_{AHP_C}(\gamma^2)=\omega^{35}$$, $$col_{AHP_C}(\gamma^3)=\omega^{36}$$  and for the rest values of $$\mathbb{K}$$ , $$col_{AHP_C}(k)$$ returns arbitrary elements of $$\mathbb{H}$$, for example  $$col_{AHP_C}(\gamma^i)=\omega^i$$ for $$4\leq i\leq 7$$. Therefore $$col_{AHP_C}(x)=\sum_{i=1}^{8}y_iL_i(x)=739930x^7 + 100821x^6 + 664621x^5 + 147929x^4 + 1066695x^3 + 902750x^2 + 454730x + 469905$$

and ,  $`val_{AHP_C}:\mathbb{K}\to\mathbb{H}`$ so that \
&#x20;$`val_{AHP_C}(1)=\frac{1}{(37row_{AHP_C}^{36}(1))(37col_{AHP_C}^{36}(1))}=\frac{1}{37\times (\omega^{33})^{36}\times37\times(\omega^{33})^{36}}`$, $`val_{AHP_C}(\gamma)=\frac{1}{(37row_{AHP_C}^{36}(\gamma))(37col_{AHP_C}^{36}(\gamma))}=\frac{1}{37\times (\omega^{34})^{36}\times37\times(\omega^{34})^{36}}`$, $`val_{AHP_C}(\gamma^2)=\frac{1}{(37row_{AHP_C}^{36}(\gamma^2))(37col_{AHP_C}^{36}(\gamma^2))}=\frac{1}{37\times (\omega^{35})^{36}\times37\times(\omega^{35})^{36}}`$, $`val_{AHP_C}(\gamma^3)=\frac{1}{(37row_{AHP_C}^{36}(\gamma^3))(37col_{AHP_C}^{36}(\gamma^3))}=\frac{1}{37\times (\omega^{36})^{36}\times37\times(\omega^{36})^{36}}`$ 

&#x20;and $`val_{AHP_C}(k)=0`$ for $`k`$ in $`\mathbb{K}-\{1,\gamma,\gamma^2,\gamma^3\}`$. Therefore $`val_{AHP_C}(x)=\sum_{i=1}^{8}y_iL_i(x)=435354x^7 + 1188860x^6 + 1158417x^5 + 525698x^4 + 1126753x^3 + 467855x^2 + 544916x + 1083027`$

Now, $`\hat{row}_{AHP_C}`$, $`\hat{col}_{AHP_C}`$ and $`\hat{val}_{AHP_C}`$ are extensions of $`row_{AHP_C}`$, $`col_{AHP_C}`$ and $`val_{AHP_C}`$ so that are agree on $`\mathbb{K}`$.&#x20;

Therefore,&#x20;

$$\overrightarrow{O}_{AHP}=469905,  454730, 902750, 1066695,  147929, 664621, 100821, 739930,872505 ,$$\
$$833805, 101801, 662128,246919, 490249, 1483132, 344425,1218943,1568354, 194896$$\
$$201373, 1024786, 189189,870027, 1349736,718167,356449, 709275, 781197,1053454,$$\
$$311204,1550888,745068, 1137166,  781052,  1498879, 898965, 1041045, 941775, 1334841,$$\
$$757883,462292, 995621, 1249861,256156, 1612428, 1573426, 169676,1592245,469905,$$\
$$454730,902750, 1066695,147929,664621,100821,739930,469905,454730, 902750,$$\
$$1066695, 147929,664621,100821, 739930, 1083027, 544916,467855,1126753,525698,$$\
$$1158417,1188860,435354)$$

3- The Prover calculates commitment by using of $$KZG$$ commitment scheme as following:

$$Com_{T}=\sum_{i=0}^{deg_T}a_ig\tau^i=\sum_{i=0}^{deg_T}a_ick(i)$$  where  $$a_i$$ is coefficient of $$x^i$$ in polynomial  $$T(x)$$.

4- The Prover sends
$`Com_{AHP}^0=\sum_{i=0}^{5}\hat{row}_{AHP_{A_i}}\hspace{1.1mm}ck(i)=`$


and similarly

$$Com_{AHP}^1=$$, $$Com_{AHP}^2=$$, $$Com_{AHP}^3=$$, $$Com_{AHP}^4=$$, $$Com_{AHP}^5=$$, $$Com_{AHP}^6=$$, $$Com_{AHP}^7=$$ and $$Com_{AHP}^8=$$.

## 2-3- PFR and AHP Commitment.json File Format

```
{
    "commitmentId": String,
    "deviceType": String,
    "deviceIdType": String,
    "deviceModel": String,
    "manufacturer": String,
    "softwareVersion": String,
    "class":2,
    "m": 8,
    "n": 37,
    "p": 1678321,
    "g": 11,   
        
    // PFR Commitment   
    "row_PFR_A": 64-bit Array,
    "col_PFR_A": 64-bit Array,
    "val_PFR_A": 64-bit Array,
    "row_PFR_B": 64-bit Array,
    "col_PFR_B": 64-bit Array,
    "val_PFR_B": 64-bit Array,
    "row_PFR_C": 64-bit Array,
    "col_PFR_C": 64-bit Array,
    "val_PFR_C": 64-bit Array,
    
    "Com_PFR0": 64-bit Integer,
    "Com_PFR1": 64-bit Integer,
    "Com_PFR2": 64-bit Integer,
    "Com_PFR3": 64-bit Integer,
    "Com_PFR4": 64-bit Integer,
    "Com_PFR5": 64-bit Integer,
    "Com_PFR6": 64-bit Integer,
    "Com_PFR7": 64-bit Integer,
    "Com_PFR8": 64-bit Integer,   

    // AHP Commitment
    "row_AHP_A": [469905, 454730, 902750, 1066695, 147929, 664621, 100821, 739930]
    "col_AHP_A": [ 872505, 833805, 101801, 662128,246919, 490249, 1483132, 344425]
    "val_AHP_A": [1218943,1568354, 194896,201373, 1024786, 189189,870027, 1349736]
    "row_AHP_B": [718167,356449, 709275, 781197,1053454, 311204,1550888,745068]
    "col_AHP_B": [1137166, 781052, 1498879, 898965, 1041045, 941775, 1334841,757883]
    "val_AHP_B": [462292, 995621, 1249861,256156, 1612428, 1573426, 169676,1592245]
    "row_AHP_C": [469905, 454730,902750, 1066695,147929,664621,100821,739930]
    "col_AHP_C": [469905,454730, 902750,1066695, 147929,664621,100821, 739930]
    "val_AHP_C": [1083027, 544916,467855,1126753,525698, 1158417,1188860,435354]
    "Com_AHP0": 64-bit Integer,
    "Com_AHP1": 64-bit Integer,
    "Com_AHP2": 64-bit Integer,
    "Com_AHP3": 64-bit Integer,
    "Com_AHP4": 64-bit Integer,
    "Com_AHP5": 64-bit Integer,
    "Com_AHP6": 64-bit Integer,
    "Com_AHP7": 64-bit Integer,
    "Com_AHP8": 64-bit Integer,    
    
    "curve": String,
    "polynomialCommitment": String
}
#6- Example 2 (for logical opcode "and")
### [Algorithm - Math opcodes](https://github.com/TheArchitect2000/Fides-Innova-WiKi/blob/main/fides-zero-knowledge-proof-zkp-algorithm/2-commitment-phase/2-1-commitment-generation-algorithm.md)
### [Algorithm - Logical opcodes] ()
### [Example 1 - Math opcodes](https://github.com/TheArchitect2000/Fides-Innova-WiKi/blob/main/fides-zero-knowledge-proof-zkp-algorithm/2-commitment-phase/2-2-example-1.md)
### [Example 1 - Logical opcodes]()
### [Example 2 - Math opcodes](https://github.com/TheArchitect2000/Fides-Innova-WiKi/blob/main/fides-zero-knowledge-proof-zkp-algorithm/2-commitment-phase/2-3-example-2.md)
### [Example 2 - Logical opcodes]()