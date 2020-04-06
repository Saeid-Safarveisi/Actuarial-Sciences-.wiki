Welcome to the Actuarial-Sciences- wiki!
\documentclass[12pt, a4paper]{article} 
\usepackage[svgnames]{xcolor}
\usepackage{listings}
\lstset{language=R,
    basicstyle=\small\ttfamily,
    stringstyle=\color{DarkGreen},
    otherkeywords={0,1,2,3,4,5,6,7,8,9},
    morekeywords={TRUE,FALSE},
    deletekeywords={data,frame,length,as,character},
    keywordstyle=\color{blue},
    commentstyle=\color{DarkGreen},
}
\usepackage{xcolor}
\usepackage{multicol}
\usepackage{lipsum}
\usepackage{mwe}
\usepackage{titlesec}
\usepackage[margin=0.75in]{geometry}
\usepackage{fontspec}
\usepackage{amsmath, amssymb}
\usepackage{enumitem}
\setmainfont{Arial}
\usepackage[utf8]{inputenc}
\usepackage[english]{babel}
\usepackage{amsthm}
\usepackage{hyperref}
\usepackage{tikz}
\newtheorem{definition}{Definition}
%\usepackage{xcolor}
%\usepackage{titlesec}
%\usepackage{pifont}
%\usepackage{float}
%\usepackage{wasysym}
%\usepackage{marvosym}
\usepackage{color}
\newcommand*{\sectioncolor}{blue}
\newcommand*{\sectionformat}{\centering\color{\sectioncolor}}
\titleformat*{\section}{\LARGE\bfseries}
\titleformat*{\subsection}{\Large\bfseries}
\titleformat*{\subsubsection}{\large\bfseries}
\titleformat*{\paragraph}{\large\bfseries}
\titleformat*{\subparagraph}{\large\bfseries}
\author{ \\ [1cm]{Financial Engineering}}
\title{{\huge{Option Pricing in R}} \\ {\Large{Saeid Safarveisi}}}
\setlength\parskip{1ex}
\newcommand*\circled[1]{\tikz[baseline=(char.base)]{
            \node[shape=circle,draw,inner sep=2pt] (char) {#1};}}
\begin{document}
\maketitle
\noindent In this note we aim to introduce different pricing models and algorithms to find the value of options in the financial markets. 

\section{Definition}  
What is Call and Put Options? 
\begin{itemize}
\item Call Option: is a financial instrument that gives holder right to buy an underlying asset for an agreed strike price $K$ at time of maturity $T$, and its payoff is given by:
\begin{eqnarray*}
P_{Call}(T, K) = max(S_T-K, 0)=(S_T- K)_{+} =\left \{\begin{array}{lr}
S_{T}-K & \text{if} \, S_T-K>0 \\
0 & \text{if} \, S_T-K \leq 0
\end{array}\right. 
\end{eqnarray*}
where $S_T$ is the underlying asset price at time $T$. This payoff function determines the value of Call option at time $T$, and is utilized to find the price of Call Option at time zero. The price of a Call Option at time zero refers to the premium paid by the holder to own one Call Option contract. One Call Option contact can cover a few number of shares linked to the underlying asset. To better understand how it works in practice, consider a call option contact covering 100 shares of the stock of a company. If the contract costs 3 Euro per share, then the holder should pay 300 Euro for each call option contact.
\item Pall Option: is a financial instrument that gives holder right to sell an underlying asset for an agreed strike price $K$ at time of maturity $T$, and its payoff is given by:
\begin{eqnarray*}
P_{Put}(T, K) = max(K-S_T, 0)=(K-S_T)_{+} =\left \{\begin{array}{lr}
K-S_{T} & \text{if} \, K-S_T>0 \\
0 & \text{if} \, K-S_T \leq 0
\end{array}\right. 
\end{eqnarray*}
\end{itemize}
\section{ Call and Put Option Pricing}
The price of Call and Put Options at time $t$ with maturity time $T$, and strike price $K$ under some risk-neutral measure $Q$ is defines as:
\begin{eqnarray*}
Call : C(S_t, t, K) = e^{-r(T-t)}\mathbb{E}^{Q}[max(S_T-K, 0)]\\
Put : P(S_t, t, K) = e^{-r(T-t)}\mathbb{E}^{Q}[max(K-S_T, 0)]
\end{eqnarray*}
So, the price at time $t=0$, or today's price of the Call Option, is equal to 
\begin{eqnarray*}
Call : C(S_0, 0,K) = e^{-rT}\mathbb{E}^{Q}[max(S_T-K, 0)]\\
Put : P(S_0, 0, K) = e^{-rT}\mathbb{E}^{Q}[max(K-S_T, 0)]
\end{eqnarray*}
where $r$ is the risk-free interest rate, $T$ is the time in which option expires, and $S_T$ is the asset price at time $T$. In other words, based on the fundamental theory of option pricing, today's price of an option is equal to the expected future payoff of the underlying asset multiply by discounted factor. 
\section{Black-Scholes model}  
In order to explain how the price of an asset move over time, we need to define a stochastic process $\{S_t, t\geq 0\}$ on a probability space $(\Omega , \mathcal{F} , Q)$ with $\sigma$-algebra $\mathcal{F}$ over the sample space $\Omega$ and the unique risk-neutral measure (or martingale measure). Stochastic differential equation of Black-Scholes model is defines as 
\begin{eqnarray}\label{ref9}
dS_t = (r-d)S_tdt+ \sigma S_t dW_t
\end{eqnarray}    
where the interest rate $r$, the dividend yield $d$, and volatility $\sigma$ are assumed to be constant. Additionally, $S_0 \in (0, +\infty)$, $t \in [0, T]$, and $W_t$ is Brownian Motion stochastic process with following properties:  
\begin{itemize}
\item starts at zero
\item independent distributed increments 
\item stationary distributed increments  
\item normally distributed increments : $W_{t+s}-W_{t}\sim Normal(0,s)$
\item continuous sample paths
\end{itemize} 
Another representation of Black-Scholes model is Geometric form which defined as 
\begin{eqnarray}\label{ref1}
S_t = S_0 \exp\left\{(r-d-\frac{\sigma^2}{2})t+\sigma W_t\right\}
\end{eqnarray}
One of the advantages of Black-Scholes model is that there is a closed formula for Call and Put Options Prices. That is, 
\begin{eqnarray*}
C(S_t, t, K) &=& \Phi(d_1)S_t e^{-d(T-t)}-\Phi(d_2)Ke^{-r(T-t)}\\
P(S_t, t, K) &=& -\Phi(-d_1)S_t e^{-d(T-t)}+\Phi(-d_2)Ke^{-r(T-t)} 
\end{eqnarray*}
where $\Phi(.)$ denotes the standard Normal cumulative distribution function, and $d_1$ and $d_2$ are as follows:
\begin{eqnarray*}
d_1 &=& \frac{log(S_0/K)+(r-d+\sigma^2/2)(T-t)}{\sigma\sqrt{T-t}}\\
d_2 &=& d1-\sigma\sqrt{T-t}
\end{eqnarray*}
For more advanced pricing models (Heston model), such an analytical formula for option pricing does not exist. Therefore, it is essential to use numerical methods. There are plenty of methods which among them are Binomial method, Monte-Carlo method, Finite difference method, Radial basis function method,Finite element method, and Fourier method. 

\noindent In the sequel, we put our attention on the Call Option Pricing. 
\section{Monte-Carlo Simulation}
Monte-Carlo Simulation apply the law of large number to approximate the today's price Call Option. That is, 
\begin{eqnarray}
Call : C(S_0, 0,K) = e^{-rT}\mathbb{E}^{Q}[max(S_T-K, 0)]
\end{eqnarray}
Our goal is to obtain the Call Option price according to the exact formula and Monte-Carlo method under Black-scholes model. We intend to compare these two values to realize how much Monte-Carlo method is able to approximate Call Option price.\\ 

\noindent The algorithm of Monte-Carlo method can follow by few steps:
\begin{itemize}
\item Generate a sample of size N from normal distribution with mean $0$ and variance $T$. Because $W_T = W_{T+0}-W_0 \sim Normal(0,T)$. 
\item For each generated sample, compute the asset price according to the formula in (\ref{ref1}). That is, $S_T^{(r)} = S_0 \exp\left\{(r-d-\frac{\sigma^2}{2})T+\sigma W_T^{(r)}\right\}$, where superscript $(r)$, $r=1, 2, \cdots, N$, represent the rth realization for asset price and Brownian motion process.  
\item Compute $max(S_T^{(r)}-K,0)$, for $r = 1, 2, \cdots , N$. 
\item Take mean and multiply it by discounted factor, i.e., $e^{-rT}$. 
\item End
\end{itemize}
\subsection{R Codes}
\begin{lstlisting}
----------------------------------------------------------------------
### Time-0 Value of Call-Option based on Monte-Carlo Simulation

### Generating 100000 samples of the underlying asset

Monte_Value_Of_Call = function(N, r, d, S0, K, Sig, t){
  # N is sample size
  # r is interest rate
  # d is devidend yield 
  # S0 is asset price at time t=0
  # K is Strike price
  # Sig is volatility 
  # t is the time to maturity  
  Call_Option = numeric(N)
  S=numeric(N)
  W = rnorm(N , 0, t)
  for(i in 1:N){
  S[i] = S0*exp((r-d-(Sig^2/2))*t+Sig*W[i])
  Call_Option[i] = max(S[i]-K , 0)
  }
  Monte_Value<<- exp(-r*t)*mean(Call_Option)
  return(Monte_Value)
}
Monte_Value_Of_Call(100000, 0.03, 0, 100, 90, 0.2, 1)
----------------------------------------------------------------------
###Time-0 Value of Call-Option Based on exact formula:

Exact_Value_Of_Call= function(r,d,S0, K, Sig, t){
  
  d1= (log(S0/K)+(r-d+((Sig^2)/2))*t)/(Sig*sqrt(t))
  d2= d1-Sig*sqrt(t)
  
  Call_Value <<- S0*exp(-q*t)*pnorm(d1)-exp(-r*t)*K*pnorm(d2)
  
  return(Call_Value)
}
Exact_Value_Of_Call(0.03, 0, 100, 90, 0.2, 1)
----------------------------------------------------------------------
\end{lstlisting}
By setting $N=100000$, $r=0.03$, $d=0$, $K=90$, $S0= 100$, and $t=T=1$, we get the following results 
\begin{eqnarray*}
\begin{tabular}{|c|c|}
\hline
Method & Call Option Price \\
\hline \hline
Monte-Carlo Simulation &  15.38391\\
\hline
Exact Formula & 15.42923\\
\hline
\end{tabular}
\end{eqnarray*}
We can also observe the Call Option price changes for different values of the underlying asset. 
\begin{lstlisting}
----------------------------------------------------------------------
L1=seq(0:350)
Exact_Price = numeric(length(L1))
for(j in 1:length(L1)){
Exact_Price[j] = Exact_Value_Of_Call(0.03,0,L1[j] , 90, 0.2, 1) 
}
L2=seq(0:350)
Monte_Price = numeric(length(L2))
for(j in 1:length(L2)){
  Monte_Price[j] = Monte_Value_Of_Call(1e+02, 0.03, 0, L2[j], 90, 0.2, 1)
}
plot(L1,Exact_Price ,main="Call-Option", xlab = "Stock Price", 
ylab= "Option Price", type ="l" , col = 4) 
lines(Monte_Price, type="l", col =2)
legend("topleft",c("Exact Price",
"Approximated Price"),fill=c("blue","red"),col= 2)
----------------------------------------------------------------------
\end{lstlisting}
\begin{figure}[h!]
\includegraphics[width=.3\textwidth]{Rplot02}\hfill
\includegraphics[width=.3\textwidth]{Rplot03}\hfill
\includegraphics[width=.3\textwidth]{Rplot04}
\end{figure}
Note that in R software, we can also use BS\textunderscore EC() and BS\textunderscore EP() functions in package OptionPricing in order to compute the European Call option and Put option, respectively. 
\begin{lstlisting}
-----------------------------------------------------------------------
BS_EC( T = 1, K = 90, r = 0.03, sigma = 0.2, S0 = 100 )
  price         delta       gamma 
15.42922724  0.78136237  0.03906812 
-----------------------------------------------------------------------
\end{lstlisting}
There is another function called GBSOption() in package fOption that do the same thing. 
\begin{lstlisting}
-----------------------------------------------------------------------
GBSOption(TypeFlag = "c" , S = 100, X = 90, Time=1, r = 0.03, 
sigma= 0.2, b= 0.03 )

Title:
 Black Scholes Option Valuation 

Call:
GBSOption(TypeFlag = "c", S = 100, X = 90, Time = 1, r = 0.03, 
b = 0.03, sigma = 0.2)

Parameters:
          Value:
 TypeFlag c     
 S        100   
 X        90    
 Time     1     
 r        0.03  
 b        0.03  
 sigma    0.2   

Option Price:
 15.42923 

Description:
 Sat Mar 21 19:51:21 2020 
-----------------------------------------------------------------------
\end{lstlisting}

\section{Fourier Method}
As we know, Carr-Madan formula is useful in the case our pricing model is more complicated than Black-Scholes model, then Call Option price can be obtained by the following relation
\begin{eqnarray}
C(K,T) = \frac{exp\{-\alpha log(K)\}}{\pi}\int_{0}^{+\infty}exp\{-ivlog(K)\}\rho(v)dv
\end{eqnarray}
where $\rho(v)$ is equal to 
\begin{eqnarray}
\rho(v) = \frac{exp(-rT)E[i(v-(\alpha +1)i)log(S_T)]}{\alpha^2 +\alpha+ -v^2+i(2\alpha+1)v}
\end{eqnarray}
It is seen that the $\rho(v)$ is connected to the characteristic function of $log(S_T)$ at point $v-(\alpha+1)i$, and this fact enable us to find the price of Call Option even under complex models because the characteristic function of $log(S_T)$ always exist. By choosing $k=log(K)$ and $\Psi_{log(S_T)}(v-(\alpha+1)i)$ as characteristic function, we conclude that 
\begin{eqnarray}\label{ref5}
C(k,T) = \frac{exp\{-\alpha k\}}{\pi}\int_{0}^{+\infty}exp\{-ivk\}\rho(v)dv
\end{eqnarray}
and 
\begin{eqnarray}\label{ref7}
\rho(v) = \frac{exp(-rT)\Psi_{log(S_T)}(v-(\alpha+1)i)}{\alpha^2 +\alpha+ -v^2+i(2\alpha+1)v}
\end{eqnarray}
In order to compute the relation (\ref{ref5}), Fast Fourier Transform (FFT) is used. This algorithm compute a transform of a vector $(\alpha_n , n=1,2,\cdots , N)$ into a vector $(\beta_n, n = 1,2, \cdots, N)$, where 
\begin{eqnarray}
\beta_n = \sum_{j=1}^{N}exp\left(-\frac{i2\pi(j-1)(n-1)}{N}\right)\alpha_j
\end{eqnarray}
By applying FFT for the Carr-Madan formula of Call Option price, we have two approximations which one is based on rectangular rule and another one is based on Simpson's rule. That is, 
\begin{itemize}
\item  Rectangular Rule: 
\end{itemize}
\begin{eqnarray}
C(k_n , T)\approx \frac{exp(-\alpha k_n)}{\pi}\underbrace{\sum_{j=1}^{N}exp\left(-\frac{i2\pi(j-1)(n-1)}{N}\right)exp(iv_jb)\rho(v_j)\eta}_{\text{FFT of vector}\quad \bigg(exp(ibv_j)\rho(v_j)\eta ;\, j=1,2,\cdots, N\bigg)} 
\end{eqnarray}
\begin{itemize}
\item Simpson's Rule:
\end{itemize}
\begin{eqnarray}\label{ref6}
C(k_n , T)\approx \frac{exp(-\alpha k_n)}{\pi}\underbrace{\sum_{j=1}^{N}exp\left(-\frac{i2\pi(j-1)(n-1)}{N}\right)exp(ibv_j)\rho(v_j)\eta \left[\frac{3+(-1)^j-\delta_{j-1}}{3}\right]}_{\text{FFT of vector}\quad \left(exp(ibv_j)\rho(v_j)\eta \left[\frac{3+(-1)^j-\delta_{j-1}}{3}\right] ;\, j=1,2,\cdots, N\right) }
\end{eqnarray}
where 
\begin{itemize}
\item $v_j = \eta (j-1),\quad j= 1, 2, \cdots, N$
\item $\delta_{j-1} = 1$ for $j=1$ and $\delta_j=0$ for $j=2,3,\cdots, N$. 
\item $k_n = -b +\lambda(n-1), \quad n =1,2,\cdots , N$
\item $\lambda = \frac{2b}{N}\Rightarrow b = \frac{\lambda N}{2}$
\item $\lambda \eta = \frac{2\pi}{N}\Rightarrow \lambda = \frac{2\pi}{N\eta}$
\end{itemize}
Note that $k_n$ calculate the values for the whole range of strikes. In practice, we use an polynomial interpolation technique called Cubic Splines to approximate relation (\ref{ref6}). \\ 

\noindent The algorithm of FFT to compute the Call Option Price under Black-Scholes model by using Simpson's rule is as follows
\begin{itemize}
\item Obtain the characteristic function of $log(S_T)$. To do so, you need to know the distribution of $log(S_T)$. 
\item compute $v_j$ for $j=1,2, \cdots, N$.
\item Compute $\rho(v_j)$ based on (\ref{ref7}). 
\item Compute $k_n$, and then $exp(k_n)$ for $n=1,2,\cdots, N$. The reason behind that is $k=log(K)$, and the interpolation is done according to Strike values. 
\item Compute FFT of vector $\left(y_j=exp(ibv_j)\rho(v_j)\eta \left[\frac{3+(-1)^j-\delta_{j-1}}{3}\right] ;\, j=1,2,\cdots, N\right)$.  
\item Split out the imaginary part of complex vector $(y_j ; j=1,2,\cdots, N)$. The reason is that the interpolation is done only for the real part of $y_j$. Note that the imaginary part comes from $exp(ibv_j)$ which is a representation of complex number $a+bi$ with $a=0$ and $b=bv_j$ for $j=1,2, \cdots, N$. 
\item Obtain interpolation function by interpolating pairs of $\big\{(exp(k_n), y_j); j=1,2, \cdots, N \big\}$.   
\item Compute the interpolated function at Strike point $K$. 
\item End
\end{itemize}
Note: The same thing is implemented according to the rectangular rule except that we need to compute the The FTT vector of $\bigg(y_j=exp(ibv_j)\rho(v_j)\eta ;\, j=1,2,\cdots, N\bigg)$.\\

\noindent Hint: For Computing characteristic function of $log(S_T)$ under Black-Scholes model, we can use Geometric formula for Black-Scholes model given by (\ref{ref1}). In other words, we have that 
\begin{eqnarray*}
S_T &=& S_0 \exp\left\{(r-d-\frac{\sigma^2}{2})T+\sigma W_T\right\} \\
log(S_T) &=& log(S_0)+(r-d-\frac{\sigma^2}{2})T+\sigma W_T; \quad W_T\sim Normal(0,T)\\
\Rightarrow &&log(S_T)\sim Normal\bigg(E(log(S_T)), Var(log(S_T))\bigg)\\
\end{eqnarray*}
where 
\begin{eqnarray*}
E(log(S_T)) &=& log(S_0)+(r-d-\frac{\sigma^2}{2})T \\
Var(log(S_T)) &=& \sigma^2 T 
\end{eqnarray*}
According to the characteristic function of a Normal random variable, we conclude that 
\begin{eqnarray*}
\Psi_{log(S_T)}(u) = E\bigg(exp(iulog(S_T))\bigg) = exp\left(iu\big(log(S_0)+(r-d-\frac{\sigma^2}{2})T\big)\right)exp\left(-\frac{\sigma^2 T}{2}\right)
\end{eqnarray*}
\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
###Time-0 Value of Call-Option Based on Carr-Madan formula using Simpson's rule:
Character_function = function(S0, r, d, sig, t , u){
  y = exp((0+1i)*u*(log(S0)+(r-d-sig^2/2)*t))*exp(-((sig^2)*t*u^2)/2)
  return(y)
}
eta = 0.25; N=4096; alpha=0.5; Strike = 90; S0= 100; r=0.03; d=0; t=1
sig = 0.2

v=numeric(N)
for(i in 1:N){
  v[i] = eta*(i-1)
}
rho = numeric(N)
for(j in 1:N){
  rho[j] = (exp(-r*t)*Character_function(S0, r, d, sig, t, 
  (v[j]-(alpha+1)*(0+1i))))/(alpha^2+alpha-(v[j])^2+(0+1i)*(2*alpha+1)*v[j])
}
lambda = ((2*pi)/N)/eta
b= (lambda*N)/2
k=numeric(N)
for(i in 1:N){
k[i] = -b+lambda*(i-1)
}
KK = exp(k)
Delta= c(1, rep(0, N-1))
Q= numeric(N)
for(i in 1:N){
  Q[i] = (3+((-1)^i)-Delta[i])/3
}
A= exp((0+1i)*b*v)*eta*Q*rho
Z = Re(fft(A))
CallPrice= (exp(-alpha*k)/pi)*Z
CallPrice_Interpolate = splinefun(KK , CallPrice) ## the output is a function 
CallPrice_Interpolate(Strike)
-----------------------------------------------------------------------
###Time-0 Value of Call-Option Based on Carr-Madan formula using rectangular rule:
Character_function = function(S0, mu, sig, t , u){
  y = exp((0+1i)*u*(log(S0)+(mu-sig^2/2)*t))*exp(-((sig^2)*t*u^2)/2)
  return(y)
}
eta = 0.25; N=4096; alpha=0.5; Strike = 90; S0= 100; r=0.03; mu=0.03; t=1
sig = 0.2

v=numeric(N)
for(i in 1:N){
  v[i] = eta*(i-1)
}
rho = numeric(N)
for(j in 1:N){
  rho[j] = (exp(-r*t)*Character_function(S0, mu, sig, t, 
  (v[j]-(alpha+1)*(0+1i))))/(alpha^2+alpha-(v[j])^2+(0+1i)*(2*alpha+1)*v[j])
}
lambda = ((2*pi)/N)/eta
b= (lambda*N)/2
k=numeric(N)
for(i in 1:N){
  k[i] = -b+lambda*(i-1)
}
KK = exp(k)
A= exp((0+1i)*b*v)*eta*rho
Z = Re(fft(A))
CallPrice= (exp(-alpha*k)/pi)*Z
CallPrice_Interpolate = splinefun(KK , CallPrice)
CallPrice_Interpolate(Strike)
-----------------------------------------------------------------------

\end{lstlisting}
By setting $eta = 0.25; N=4096; alpha=0.5; Strike = 90; S0= 100; r=0.03; d=0; t=1; sig = 0.2 $, we get this result 
\begin{eqnarray*}
\begin{tabular}{|c|c|}
\hline
Method & Call Option Price \\
\hline \hline
Fast Fourier Method (Simpson) &  15.36733\\
\hline 
Fast Fourier Method (Rectangular) & 21.19202 \\
\hline
Exact Formula & 15.42923\\
\hline
\end{tabular}
\end{eqnarray*}
\section{Euler-Maruyama or Milstein scheme} 
In Monte-Carlo simulation of Call Option price, we used Geometric formula for asset price to generate sample of the underlying asset price. Euler-Maruyama or Milstein scheme is another method that discretize the stochastic differential equation (\ref{ref9}), and approximate the Call Option price directly. That is, 
\begin{eqnarray*}
C(K,T) &\approx& \frac{e^{-rT}}{M}\sum_{m=1}^{M}max(S_T^{(m)}-K, 0)\\
s.t. \quad S_{n+1}^{m} &=& S_n^{m}+(r-d)S_n^m\Delta t_n+\sigma S_n^m \Delta W_n^m \\
S_0^m &=& S_0 ,\quad n=0,1,2,\cdots , N-1, \quad m=1,2,\cdots , M
\end{eqnarray*}
where $M$, sufficiently large, denotes the number of random samples. Further, $S_n^m$ is the m-th realization of the solution of (\ref{ref9}) at time $t_n$ given a time discretization $0=t_0<t_1<\cdots< T$ with step size $\Delta t_n:= t_{n+1}-t_n$ for $n=1,2, \cdots, N-1$.  Accordingly, $\Delta W_n := W_{n+1}-W_n$ are the discrete increment of the Brownian Motion $W_t$ at time $t_n$. Note that the whole time interval $T$ is divided into a number of periods $n$, so $ \Delta t_n = \Delta t =\frac{T}{N}$ for all $n=1,2,\cdots, N-1$. 
\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
M= 100000 ### Number of random sample 
N= 252   ### number of working days in one year 
S0= 100 ### Initial value of stock price 
r=0.03   ### interest rate 
d=0     ### Dividend yield
t =1 ### The whole period T
Delta = t/N
Sig = 0.2 
S=matrix(rep(0, N*M), N, M)
for(j in 1:M){
  S[1, j] = S0 
for(i in 1:(N-1)){
  S[i+1, j] = S[i,j]+(r-d)*S[i,j]*Delta+Sig*S[i,j]*rnorm(1,0, Delta)
   
  }
}
K=90
L=numeric(M)
for(k in 1:M){
L[k]= max(S[N,k]-K,0)
}
Call_Peice = exp(-r*t)*mean(L)
-----------------------------------------------------------------------
\end{lstlisting}
By setting $M=100000$, $N=252$, $S0=100$, $r=0.03$, $d=0$, $t=1$, $Sig=0.2$, we obtain 
\begin{eqnarray*}
\begin{tabular}{|c|c|}
\hline
Method & Call Option Price \\
\hline \hline
Euler-Maruyama Method  &  12.65038\\
\hline
Exact Formula & 15.42923\\
\hline
\end{tabular}
\end{eqnarray*}
\section{Implied Volatility}
An alternative way to compute option price is via implied volatility. The implied volatility parameter, $\sigma(K;T )$, is equal to the
parameter that one needs to plug into the Black-Scholes formula
in order to match the model price with the given market price:
\begin{eqnarray*}\
\text{Model Price}(\sigma(k; T)) = \text{Market Price}
\end{eqnarray*}
Such a $\sigma(k;T)$ can be obtained by considering the following function 
\begin{eqnarray}\label{ref14}
f(\sigma) = \text{Price}_{BS}(\sigma)- \text{Price}_{\text{Market}}
\end{eqnarray}
then, the implied volatility is zero of $f(\sigma)$. Another common choice for  function $f(\sigma)$ is 
\begin{eqnarray}\label{ref15}
f(\sigma) = \bigg(\text{Price}_{BS}(\sigma)-\text{Price}_{\text{Market}}\bigg)^2
\end{eqnarray} 
in this case, the implied volatility is the minimum of $f(\sigma)$. Note that the implied volatility is derived for each option. There are many iterative methods to solve the non-linear equation $f(\sigma)$ such as Newton method, Gradient Ascent method, Bisection method, and so forth. Here we explain Newton method. The general formula for this method is 
\begin{eqnarray*}
\sigma^{(r)} = \sigma^{(r-1)}-\frac{f(\sigma^{(r-1)})}{f^{\prime}(\sigma^{(r-1)})}
\end{eqnarray*}
where $\sigma^{(r)}$ is the $r$-th realization of $\sigma$ and $\sigma^{(0)}$ is said to be an initial guess for parameter $\sigma$. The stopping criteria is that $|\sigma^{(r)}-\sigma^{(r-1)}|<\varepsilon$, where $\varepsilon$ is sufficiently small. For the Call option price under the Black-Scholes model, $f(\sigma)$ becomes 
\begin{eqnarray}
f(\sigma) = \Phi(d_1)S_t e^{-d(T-t)}-\Phi(d_2)Ke^{-r(T-t)} - \text{Price}_{\text{Market}}
\end{eqnarray}   
where $d_1$ and $d_2$ are defined as before. By taking derivative with respect to parameter $\sigma$, we have that 
\begin{eqnarray*}
f^{\prime}(\sigma) = d_1^{\prime}\phi (d_1)S_t e^{-d(T-t)}-d_2^{\prime}\phi (d_2)Ke^{-r(T-t)}
\end{eqnarray*}
where $\phi(.)$ is the density function of standard Normal distribution, and 
\begin{eqnarray*}
d_1^{\prime}&=&\frac{\sigma^2\sqrt{(T-t)^3}-\sqrt{T-t}\bigg[log(\frac{S_0}{K})+(r-d+\frac{\sigma^2}{2})(T-t)\bigg]}{\sigma^2(T-t)}\\
d_2^{\prime} &=& d_1^{\prime} - \sqrt{T-t}  
\end{eqnarray*} 
To compute Call option price, we need to set time $t$ equal to zero, i.e., $t=0$. we should note that in equation (\ref{ref15}) we look for to minimize the function with respect to $\sigma$, and this equivalent to find the zero of equation (\ref{ref14}) because the equation (\ref{ref15}) will be minimized when the difference between Market price and model price goes to zero, meaning that the solution for equation (\ref{ref14}) and (\ref{ref15}) should be equal. 
\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
Newton_Implied_Volatility = function(sigma0 ,K, r, d, S0, 
T, Price_Market, eps ){
  diff = 1;
  sigma = sigma0;
  while(diff>esp){
    sigma_old = sigma
    d1= (log(S0/K)+(r-d+sigma^2/2)*T)/(sigma*sqrt(T))
    d2 = d1-sigma*sqrt(T) 
    f = pnorm(d1)*S0*exp(-d*T)-pnorm(d2)*K*exp(-r*T) - (Price_Market)
    d1_prime= (sigma^2*sqrt(T^3)-sqrt(T)*(log(S0/K)+
    (r-d+sigma^2/2)*T))/((sigma^2)*T)
    d2_prime = d1_prime -sqrt(T)
    f_prime = d1_prime*S0*exp(-d*T)*pnorm(d1)-d2_prime*K*exp(-r*T)*pnorm(d2)
    sigma = sigma - (f/f_prime)
    diff = abs(sigma-sigma_old)
    }
  list(sigma, f_prime)
  
}
-----------------------------------------------------------------------
\end{lstlisting}
\section{Exercises}
\textbf{Exercise 1:} Compute the price of a European call option with the Black-Scholes formula. The option has a strike price K of 105 and
expires in 2 years $(T = 2)$. The initial price $S0$ of the underlying
stock equals $100$, the risk-free interest rate, the volatility and the
dividend yield are respectively equal to $r = 0.04$, $\sigma = 0.25$ and $d = 0.05$ per annum.
\begin{itemize}
\item Write a function with as arguments the initial stock price, the
strike, the risk-free interest rate, the dividend yield, the
volatility and the maturity, that returns the Black-Scholes price.
\item Price the call option 
\item Price a put option with the same characteristics. 
\end{itemize}
\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
Exact_Value_Of_Call(0.04, 0.05, 100, 105,0.25,2)
[1] 10.17206
-----------------------------------------------------------------------
Exact_Value_Of_Put= function(r,q,S0, K, Sig, t){
  
  d1= (log(S0/K)+(r-q+((Sig^2)/2))*t)/(Sig*sqrt(t))
  d2= d1-Sig*sqrt(t)
  
  Put_Value <<- -S0*exp(-q*t)*pnorm(-d1)+exp(-r*t)*K*pnorm(-d2)
  
  return(Put_Value)
}
Exact_Value_Of_Put(0.04, 0.05, 100, 105,0.25,2)
[1] 16.61554
-----------------------------------------------------------------------
### Plot of Call Option Price
L1=seq(0:130)
Exact_Price = numeric(length(L1))
for(j in 1:length(L1)){
Exact_Price[j] = Exact_Value_Of_Call(0.04, 0.05,L1[j] , 105,0.25,2) 
}
G1 = seq(0:130)
Call_Option_Value= numeric(length(G1))
for(i in 1:length(G1)){
  K=105
  if(G1[i]-K>0)
  Call_Option_Value[i] = G1[i]-K
  else
    Call_Option_Value[i] = 0
}
plot(L1,Exact_Price ,main="Call-Option", xlab = "Stock Price",
 ylab= " Call Option Price", type="l" , col = 4) 
points(100, 10.17206 ,pch=8, col = 1)
lines(Call_Option_Value, type="l", col =2)
abline(h=10.17206, lty = 2)
abline(v=100, lty=2)
legend("topleft", 
       inset=.07, 
       cex = 0.5, 
       c("Call Price","Exact model Price"), 
       horiz=TRUE, 
       lty=c(1,1), 
       lwd=c(1,1), 
       col=c("red","blue"), 
       bg="grey96")
-----------------------------------------------------------------------
### Plot For Put Option Price 
L2=seq(0:130)
Exact_Price1 = numeric(length(L2))
for(j in 1:length(L2)){
  Exact_Price1[j] = Exact_Value_Of_Put(0.04, 0.05,L2[j] , 105,0.25,2) 
}
G2 = seq(0:200)
Put_Option_Value= numeric(length(G2))
for(i in 1:length(G2)){
  K=105
  if(K-G2[i]>0)
    Put_Option_Value[i] = K-G2[i]
  else
    Put_Option_Value[i] = 0
}
plot(L2,Exact_Price1 ,main="Put-Option", xlab = "Stock Price",
 ylab= " Put Option Price", type="l" , col = 4) 
points(100, 16.61554 ,pch=8, col = 1)
lines(Put_Option_Value, type="l", col =2)
abline(h=16.61554, lty = 2)
abline(v=100, lty=2)
legend("topleft", 
       inset=.07, 
       cex = 0.5, 
       c("Put Price","Exact model Price"), 
       horiz=TRUE, 
       lty=c(1,1), 
       lwd=c(1,1), 
       col=c("red","blue"), 
       bg="grey96")
-----------------------------------------------------------------------
\end{lstlisting}
\begin{figure}[h!]
\includegraphics[width=.5\textwidth]{Rplot07}\hfill
\includegraphics[width=.5\textwidth]{Rplot06}
\end{figure}
\textbf{Exercise 2a:} Compute the implied volatilities of the $S\&P 500$ option prices listed on the 3rd of January 2000. The option prices and characteristics as well as the risk-free rate curve are stored in the Excel file SP500\textunderscore 03\textunderscore 01\textunderscore 00.xls. This file contains 3 sheets:
\begin{enumerate}
\item Option 
\begin{enumerate}
\item time to maturity (in days) 
\item strike
\item call-put flag ($0$ for a call, $1$ for a put) 
\item option prices 
\end{enumerate}
\item interest\textunderscore rate: risk-free interest rates (in \%) for several time periods
\item stock: initial value of the index $(S0)$
\end{enumerate}
\begin{itemize}
\item Find the interest rate r for each option in the Excel file using
cubic spline interpolation on the given interest rates. The reason is that we need to have interest rates corresponding to their maturity time for each option. 
\item Derive the implied volatility $\sigma(K;T)$ for each option:
\end{itemize}
Since the Excel file includes three sheets, instead of using read.csv(), we can  utilize read.xls() and read.xlsx() function in  package gdata and xlsx, respectively, to import dataset per sheet. Here we use read.xlsx() function. fzero()function helps us to find  the root of a non-linear equation like $f(\sigma)$. This function do the same thing in both R and Matlab, but in R it is a bit sophisticated as the target function has multiple parameters as input. In addition, the variable determining type of option make the program run into problem. Therefore, we need first to split Call option from Put option in the dataset. The reason we do this is because this variable appear in function as a conditional expression and fzero() function can not admit such a variable as input of the target function. Another commonly used function in R is uniroot(). One  of the biggest differences between Matlab and R when using root-finding is the default tolerance which for Matlab is approximately $2.22\times10^{-16}$ and for R is $1.22\times10^{-4}$. To overcome this, we should add "tol = .Machine\$double.eps" in uniroot() function.  
\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
### Packages needed to run codes in R
library(pracma) ## for fzero function 
library(xlsx)##  for reading data from Excel file with multiple sheets
library(stats) ## for uniroot function 

data1=read.xlsx("E:/Course Material/SP500_03_01_00(1).xls", sheetIndex = 1)
##first argument indicates the location of Excel file on my system
data2=read.xlsx("E:/Course Material/SP500_03_01_00(1).xls", sheetIndex = 2)
data3=read.xlsx("E:/Course Material/SP500_03_01_00(1).xls", sheetIndex = 3)

#### we separate Call option and Put option
S0<- data2$price
d<- 0
T_new1= data1$T[data1$C_P_flag ==1]/365 
K_new1 = data1$K[data1$C_P_flag == 1]
price_new1 = data1$price[data1$C_P_flag ==1]
T_new2= data1$T[data1$C_P_flag == 0]/365              
K_new2=data1$K[data1$C_P_flag == 0]
price_new2= data1$price[data1$C_P_flag == 0]

### Obtaining interest rate for each maturity time 

Interpolated_rate = splinefun((data3$days)/365 , (data3$rate)/100) 
## the interest rate and maturity time should be in percentage
## and year, respectively.  

r1 = numeric(length(T_new1))
for(i in 1:length(T_new1)){
  r1[i] = Interpolated_rate(T_new1[i])
} 

r2 = numeric(length(T_new2))
for(i in 1:length(T_new2)){
  r2[i] = Interpolated_rate(T_new2[i])
}  
## For Put option 
myfunc1= function(x,rr1,dd,SS0, KK_new1, TT_new1, pprice_new1){
  
  d1= (log(SS0/KK_new1)+(rr1-dd+((x^2)/2))*TT_new1)/(x*sqrt(TT_new1));
  
  d2= d1-x*sqrt(TT_new1);
  
  BS_Price1 = -SS0*exp(-dd*TT_new1)*pnorm(-d1)+
  exp(-rr1*TT_new1)*KK_new1*pnorm(-d2);
  
  Target1 = BS_Price1 - pprice_new1;
  
  return(Target1)
  
}   
## For Call Option 
myfunc2= function(x,rr2,dd,SS0, KK_new2, TT_new2, pprice_new2){
  
  d1= (log(SS0/KK_new2)+(rr2-dd+((x^2)/2))*TT_new2)/(x*sqrt(TT_new2));
  
  d2= d1-x*sqrt(TT_new2);
  
  BS_Price2 <- SS0*exp(-dd*TT_new2)*pnorm(d1)-
  exp(-rr2*TT_new2)*KK_new2*pnorm(d2);
  
  Target2 = BS_Price2 - pprice_new2;
  
  return(Target2)
  
} 
## For Put Option
## Apply uniroot() function. Be aware that the result will be a list
Implied_Volatility1=numeric(length(T_new1))
for(i in 1:length(T_new1)){
  Implied_Volatility1[i] = uniroot(function(x) myfunc1(x, rr1= r1[i], dd=0, 
SS0=S0, KK_new1 =K_new1[i], TT_new= T_new1[i], pprice_new1=price_new1[i]), 
c(0,1), tol = .Machine$double.eps)
}

## or apply fzero() function to get the same result
for(i in 1:length(T_new1)){
  Implied_Volatility1[i] = fzero(function(x) myfunc1(x, rr1= r1[i], dd=0, 
SS0=S0, KK_new1 =K_new1[i], TT_new= T_new1[i], pprice_new1=price_new1[i]), 
c(0,1))
}

## For Call Option 
Implied_Volatility2=numeric(length(T_new2))
for(i in 1:length(T_new2)){
  Implied_Volatility2[i] = uniroot(function(x) myfunc2(x, rr2= r2[i], dd=0, 
SS0=S0, KK_new2 = K_new2[i], TT_new2=T_new2[i], pprice_new2= price_new2[i]), 
c(0,1), tol = .Machine$double.eps)
}

for(i in 1:length(T_new2)){
  Implied_Volatility2[i] = fzero(function(x) myfunc2(x, rr2= r2[i], dd=0, 
SS0=S0, KK_new2 = K_new2[i], TT_new2=T_new2[i], pprice_new2= price_new2[i])
, c(0,1))
}

### Creating a data frame for implied volatility of Call and Put option

## creating a matrix without header
Volatility1 = do.call("rbind", Implied_Volatility1) 
colnames(Volatility1) = "Volatility"
Volatility1 = as.data.frame(Volatility1)
Volatility2 = do.call("rbind", Implied_Volatility2)
colnames(Volatility2) = "Volatility"
Volatility2 = as.data.frame(Volatility2)
data_final1 = data.frame(T_new1, K_new1, price_new1 ,Volatility1)
data_final2 = data.frame(T_new2, K_new2, price_new2 ,Volatility2)
head(data_final1)
head(data_final2)

### The output for the first six Put Option 

   T_new1     K_new1  price_new1 Volatility
1 0.05205479   1025    0.16296  0.5718147
2 0.05205479   1050    0.25928  0.5630552
3 0.05205479   1075    0.48860  0.5671422
4 0.05205479   1100    0.48545  0.5284617
5 0.05205479   1125    0.52653  0.4960300
6 0.05205479   1150    0.90996  0.4947872

### The output for the first six Call Option 

  T_new2      K_new2 price_new2  Volatility
1 0.05205479   1460    26.3740  0.2002055
2 0.05205479   1465    23.5610  0.1968093
3 0.05205479   1470    20.9940  0.1941117
4 0.05205479   1475    18.5400  0.1910685
5 0.05205479   1500     9.5969  0.1835716
6 0.05205479   1505     8.3820  0.1833266

-----------------------------------------------------------------------
\end{lstlisting}
\textbf{Exercise 2b:} Make a plot of the implied volatility $(\sigma(K;T ))$ against the strike price for each maturity. What do you observe?\\

\noindent To answer this question, we need first to know different unique values that maturity time in the dataset takes. Afterward, we construct a new data frame including put and call option information.  
\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
data_final = data.frame(T= c(data_final1$T_new1, data_final2$T_new2),
K = c(data_final1$K_new1 , data_final2$K_new2) , 
price = c(data_final1$price_new1 , data_final2$price_new2), 
Volatility = c(data_final1$Volatility , data_final2$Volatility))

Factor = unique(data_final$T)
library(ggplot2)
ggplot(data_final , aes(K , Volatility, color= factor(T , 
labels = c("T = 0.05205479", "T= 0.12876712", 
"T= 0.20547945" ,"T=  0.45479452" , "T = 0.70410959" , 
"T= 1.45205479" , "T = 1.96986301"))))+
geom_line(size = 1.5)+ labs(color = "Maturity")+theme_bw()
-----------------------------------------------------------------------
\end{lstlisting}
\begin{figure}[h!]
\begin{center}
\includegraphics[width=.7\textwidth]{Rplot}
\end{center}
\end{figure}
\subsection{Calibration}
\textbf{Calibration Formula:}
\begin{itemize}
\item $C_i^{\theta}$ is the model price of the i-th instrument according to the Black-Scholes formula for different $K$ and $T$. 
\item $C_i^{M}$ is the market price of the i-th instrument observed in the market. 
\end{itemize}
The main problem in calibration is to find the parameter(s) $\theta$ such that 
\begin{eqnarray}
\hat{\theta} = \inf_{\theta \in \Theta} \sum_{i=1}^{N} H(C_i^\theta - C_i^M)
\end{eqnarray}
where $N$ is the number of market observations and $\Theta$ is the space for all possible parameters sets. For objective function H, we have different possible formulations as follows:
\begin{itemize}
\item $H(C_i^\theta - C_i^M) = w_i|C_i^\theta - C_i^M|^p$
\item $H(C_i^\theta - C_i^M) = w_i|\frac{C_i^\theta - C_i^M}{C_i^M}|^p$
\item $H(C_i^\theta - C_i^M) = w_i|lnC_i^\theta - lnC_i^M|^p$
\end{itemize}
where $p\geqslant 1$ and $w_i$ are positive weights. The most common formulation of the calibration problem is the least-squares formulation given by 
\begin{eqnarray}\label{ref10}
\hat{\theta} = \inf_{\theta \in \Theta} \sum_{i=1}^{N} w_i(C_i^\theta - C_i^M)^2
\end{eqnarray}
Here, we set $w_i$ to be equal to 1, then our aim is to find $\theta = \sigma$ that minimizes equation (\ref{ref10}). Note that in Black-Scholes model price, we only have one parameter $\sigma$. Another important thing that needs to be taken into account is connected to  the difference between the estimated volatility from calibration and implied volatility. The former is obtained for all options in financial market but the latter is derived for each option separately.\\

\noindent In order to find a solution for $\sigma$, we can use fminbnd() function in Matlab, which is equivalent to optim() function in R. Therefore, we will use this function to calibrate our model. To do so, we need an initial guess for $\sigma$. One choice could be the mean of implied volatilities. 

\noindent \textbf{Exercise 2c:} Find one volatility $(\sigma)$ that best fits for all the options in the Excel file.
\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
sigma_0 = mean(data_final$Volatility)
[1] 0.2742963
-----------------------------------------------------------------------
library(xlsx)
data1=read.xlsx("E:/Course Material/SP500_03_01_00(1).xls", sheetIndex = 1)
data2=read.xlsx("E:/Course Material/SP500_03_01_00(1).xls", sheetIndex = 2)
data3=read.xlsx("E:/Course Material/SP500_03_01_00(1).xls", sheetIndex = 3)
T <- (data1$T)/365
S0<- data2$price
d<- 0
K<- data1$K
Flag<- data1$C_P_flag
Market_Price<- data1$price
Interpolated_rate = splinefun((data3$days)/365 , (data3$rate)/100)  
r = numeric(length(T))
for(i in 1:length(T)){
  r[i] = Interpolated_rate(T[i])
}

myfunc = function(x, SS0, KK, rr, dd, TT, MMarket_Price , FFlag){
  
  sigma = x
  
  d1= (log(SS0/KK)+(rr-dd+((sigma^2)/2))*TT)/(sigma*sqrt(TT));
  
  d2= d1-sigma*sqrt(TT);
  
  Put_Option  = -SS0*exp(-dd*TT)*pnorm(-d1)+exp(-rr*TT)*KK*pnorm(-d2);
  
  Call_OPtion = SS0*exp(-dd*TT)*pnorm(d1)-exp(-rr*TT)*KK*pnorm(d2);
  
  price_BS = Put_Option*Flag + Call_OPtion*(1-Flag);
  
  output = sum((price_BS - Market_Price)^2)
  
}

sigma_optimal = optim( sigma_0, function(x) myfunc(x, SS0 = S0 , KK =     
              K, rr = r, dd = d, TT = T, MMarket_Price =Market_Price, 
               FFlag= Flag) ,lower= 0, upper = 1, method = "L-BFGS-B",                   
               control =list(factr = +1 , pgtol =2.22*10^-16))$par
sigma_optimal
[1] 0.2227982
-----------------------------------------------------------------------
\end{lstlisting}
At the next step, we plot strike versus option prices according to implied volatility and optimal volatility to see the accuracy of estimated volatility visually. 
\begin{lstlisting}
-----------------------------------------------------------------------
Price_BS = function(sigma, SS0, KK, rr, dd, TT, MMarket_Price , FFlag){
  
  d1= (log(SS0/KK)+(rr-dd+((sigma^2)/2))*TT)/(sigma*sqrt(TT));
  
  d2= d1-sigma*sqrt(TT);
  
  Put_Option  = -SS0*exp(-dd*TT)*pnorm(-d1)+exp(-rr*TT)*KK*pnorm(-d2);
  
  Call_OPtion = SS0*exp(-dd*TT)*pnorm(d1)-exp(-rr*TT)*KK*pnorm(d2);
  
  Price = Put_Option*Flag + Call_OPtion*(1-Flag);
  return(Price)
  
}
plot(K, Price_BS(sigma_optimal, SS0 = S0, KK=K, rr=r, dd=d, TT=T,    
              MMarket_Price = Market_Price , FFlag=Flag), 
              pch = 8, xlab= "K" , ylab= "Price" , col= 2)
points(K , Price_BS(data_final$Volatility, SS0 = S0, KK=K, rr=r, dd=d,   
              TT=T,MMarket_Price = Market_Price , FFlag=Flag), 
              pch =3, col= 3)
points(K, Market_Price, pch= 1, col= 4)
legend("topleft", inset=.08, cex = 0.7,c(expression(paste(BS(sigma))),
       expression(paste(BS(sigma(K,T)))), "Market"), horiz=FALSE, 
       pch=c(8,3,1),col=c("red","green", "blue"),bg="grey96")
       grid()
-----------------------------------------------------------------------
\end{lstlisting} 
\begin{figure}[!h]
\begin{center}
\includegraphics[scale=1]{Rplot9}
\end{center}
\end{figure} 
\subsection{Exotic Options}
In this section, we aim to consider other interesting options and implement simulation to come up with their prices. \\

\noindent \textbf{Barrier options}: payoff depends on whether the underlying stock price breaches the barrier H before the option expires. 
\begin{itemize}
\item \textbf{Knock-out barrier option}: ceases to exist when the
underlying asset price hits the threshold H, e.g. up-and-out
barrier put option:
\begin{eqnarray*}
UOBP = e^{-rT}E^{Q}\left[(K-S_T)^{+}I_{\{\max_{t}S_t<H\}}\right]=e^{-rT}E^{Q}\left[(K-S_T)^{+}\bigg(\frac{H-\max_t S_t}{|H-\max_t S_t|}\bigg)^{+}\right]
\end{eqnarray*}
\item Knock-in barrier option: comes into existence only when the
asset price hits the barrier H, e.g. up-and-in barrier put option:
\begin{eqnarray*}
UIBP = e^{-rT}E^{Q}\left[(K-S_T)^{+}I_{\{\max_{t}S_t\geqslant H\}}\right]= e^{-rT}E^{Q}\left[(K-S_T)^{+}\bigg(\frac{\max_t S_t-H}{|\max_t S_t-H|}\bigg)^{+}\right]
\end{eqnarray*}
\end{itemize}
\textbf{Asian options}: the payoff depends on the average performance of the stock price.
\begin{eqnarray*}
AC &=& e^{-rT}E^{Q}\left[\bigg(\max_{0<t\leqslant T}S_t-K\bigg)^{+}\right]\\
AP &=& e^{-rT}E^{Q}\left[\bigg(K-\max_{0<t\leqslant T}S_t)^{+}\bigg)\right]
\end{eqnarray*}
\textbf{Exercise 3:} Price the following exotic options with a Monte Carlo simulation based on the volatility $\sigma$ obtained in the calibration procedure:
\begin{itemize}
\item Asian call option with strike K = 1500.
\item Up-and-in put option with strike K = 1500 and barrier
H = 1570.
\item Up-and-out put option with strike K = 1500 and barrier
H = 1570. 
\end{itemize}
The time to maturity of each option equals 47 days. For the Monte Carlo simulation, use n = 47 time steps and m = 1000, 10000 and 100000 price paths.\\

\noindent We first use the algorithm explained in section 4. To end this, we utilize the Geometric formula of Black-Scholes model to generate a random sample of size m. Before doing that we need to obtain the distribution of $\max_{0\leqslant t\leqslant T}S_t$, let's say $F(x)$. Then we can generate random samples of $\max_{0\leqslant t\leqslant T}S_t$ by using $F^{-1}(U)$, where $F^{-1}(.)$ is inverse distribution function and U is random samples of the uniform distribution. At the beginning, let's consider a standard Brownian motion $B(t)$. Assume that $T_a = inf\{t: B(t) = a\}$ stands for hitting time, i.e., the first time when Brownian motion hits level $a>0$, and $M(t) = \sup_{0\leqslant s\leqslant t}B(s)$. We have 
\begin{eqnarray}
P(B(t)> a) = P(B(t)> a , M(t)> a)+P(B(t)> a , M(t)\leqslant a)
\end{eqnarray} 
Note that $P(B(t)> a , M(t)\leqslant a)$ since $M(t)\geqslant B(t)$. Now
\begin{equation*}
P(B(t)> a , M(t)> a)= 
P(B(t)> a | M(t)> a)\times P(M(t)> a)\\ =
P(B(t)> a | T_a< t)\times P(M(t)> a)
\end{equation*}
we have that $B(T_a+s)-a$ is a Brownian motion. Conditioned on $ T_a\leqslant t$, 
\begin{eqnarray}
P(B(t)> a | T_a< t) = P(B(T_a+(t-T_a))-a> 0 |T_a< t) = \frac{1}{2}
\end{eqnarray}
since the Brownian motion satisfies $P(B(t)> 0) = \frac{1}{2}$ for every t. Applying this identity, we obtain 
\begin{eqnarray}
P(B(t)> a) = \frac{1}{2}P(M(t)> a)
\end{eqnarray}
or 
\begin{eqnarray}
P(M(t)> a) = 2P(B(t)>a) = P(|B(t)|>a) \Rightarrow P(M(t)\leqslant a)= P(|B(t)|\leqslant a)
\end{eqnarray}
we know that $B(t)\sim N(0,t)$, so 
\begin{eqnarray*}
P(M(t)\leqslant a) =
\frac{1}{\sqrt{2\pi t}}\int_{-a}^{a} e^{-\frac{x^2}{2t}}
=  \frac{2}{\sqrt{2\pi t}}\int_{0}^{a} e^{-\frac{x^2}{2t}} 
\end{eqnarray*}
we can also write it down in this way
\begin{eqnarray}
P(M(t)\leqslant a) = 2P(B(t)\leqslant a) = 2\Phi(\frac{a}{\sqrt{t}})
\end{eqnarray}
Now, consider a stock price $S_t = S_0 e^{\sigma W_t}$,i.e., a Brownian motion process without drift $(\mu = 0)$. Then, we conclude that 
\begin{eqnarray}
M_0(T) = \max_{0\leqslant t \leqslant T}S_t = \max_{t\in[0,T]}S_0 e^{\sigma W_t} = S_0e^{\sigma\max_{t\in[0,T]}W_t} = S_0e^{\sigma M(T)}
\end{eqnarray}
Therefore, 
\begin{eqnarray*}
P(M_0(T)\leqslant y)&=&P(S_0e^{\sigma M(T)}\leqslant y) \\
&=& P(e^{\sigma M(T)}\leqslant \frac{y}{S_0}) \\
&=& P(\sigma M(T)\leqslant log(\frac{y}{S_0})) \\
&=& 2\Phi\left(\frac{log(\frac{y}{S_0})}{\sqrt{T}}\right),\quad y>S_0
\end{eqnarray*}
and for the inverse distribution function, we get this result 
\begin{eqnarray}
F^{-1}_{M_0(T)}(x) = S_0e^{\sqrt{T}\Phi^{-1}(\frac{x}{2})}  
\end{eqnarray}
Generally, for the geometric Brownian motion, it is more complicated to find the exact formula. I only put the final result. Considering the following Geometric Brownian motion for a stock price,
\begin{eqnarray*}
S(t) = S_0exp\left((r-d-\frac{\sigma^2}{2})t+\sigma W(t)\right)
\end{eqnarray*}
and maximum of process 
\begin{eqnarray}
M_0(T) = \max_{0 \leqslant t \leqslant T}S(t)
\end{eqnarray}
we have, for $x>S_0$
\begin{eqnarray*}
P(M_0(T)\leqslant x) = \displaystyle\Phi\left(\frac{-(r-d-\frac{\sigma^2}{2})T+log(\frac{x}{S_0})}{\sigma \sqrt{T}}\right)-\left(\frac{S_0}{x}\right)^{1-2\frac{(r-d)}{\sigma^2}}\displaystyle\Phi\left(\frac{-(r-d-\frac{\sigma^2}{2})T-log(\frac{x}{S_0})}{\sigma \sqrt{T}}\right) 
\end{eqnarray*}
and this lead to the inverse function of $M_0(T)$
\begin{eqnarray*}
F^{-1}_{M_0(T)}(x)= exp\left(\sigma\sqrt{T}\Phi^{-1}(y)+(r-d-\frac{\sigma^2}{2})T+log(S0)\right)-S0\,y^{\left(\frac{1}{2(r-d)/\sigma^2 -1}\right)}\\
\times exp\left(log(S0)-\sigma\sqrt{T}\Phi^{-1}(y)-(r-d-\frac{\sigma^2}{2})T\right)
\end{eqnarray*}
In order to generate a random sample of $M_0(T)$, it is enough to use $X_i = F^{-1}_{M_0(T)}(U_i)$, where $U_i$ are random samples from uniform distribution. By setting $\sigma = 0.2228$, $r = 0.0603$, $m = 100000$, and $T = 47$, the following result is obtained.  

\subsection{R Codes}
\begin{lstlisting}
-----------------------------------------------------------------------
#### Inverse function of M_0(T)
func1 = function(y, T, S0, sigma, d, r){
  exp(sigma*sqrt(T)*qnorm(y)+(r-d-sigma^2/2)*T+log(S0))-
  (S0*y^(1/(2*(r-d)/sigma^2-1)))*exp(log(S0)-sigma
  *sqrt(T)*qnorm(y)-(r-d-sigma^2/2)*T)
}
T=47/365; S0=1455.22; sigma=0.2228; d=0; r=0.0603; K=1500; H=1570
y1= numeric(100000)
y2= numeric(100000)
for(i in 1:100000){
  S_T= S0*exp((r-d-(sigma^2/2))*T+sigma*rnorm(1, 0, T))
  y1[i]=max(K-(S_T),0)*max((H-func1(runif(1),T, S0, sigma, d, r ))/
  (abs(H-func1(runif(1), T, S0, sigma, d, r))), 0)
}
for(i in 1:100000){
  S_T= S0*exp((r-d-(sigma^2/2))*T+sigma*rnorm(1, 0, T))
  y2[i]=max(K-(S_T),0)*max((func1(runif(1),T, S0, sigma, d, r )-H)/
  (abs(func1(runif(1), T, S0, sigma, d, r))-H), 0)
}
Price_UOBP = exp(-r*T)*mean(y1)
Price_UIBP = exp(-r*T)*mean(y2)

Price_UOBP = exp(-r*T)*mean(y1)
[1] 67.94769

Price_UIBP = exp(-r*T)*mean(y2)
[1] 4.616835
-----------------------------------------------------------------------
\end{lstlisting}
we can also use Euler-Maruyama or Milstein scheme explained in section 6. In the Black-Scholes world, the stock price follows the SDE:
\begin{eqnarray*}
dS= (r-d)Sdt+\sigma SdW
\end{eqnarray*}
Solution of the SDE:
\begin{eqnarray*}
S_t = S_0 exp\left\{\left(r-d-\frac{\sigma^2}{2}\right)t+\sigma W_t\right \}
\end{eqnarray*}
Discretization:
\begin{eqnarray*}
S(t_{k+1}) = S(t_k)exp\left\{\left(r-d-\frac{\sigma^2}{2}\right)(t_{k+1}-t_k)+\sigma (W(t_{k+1})-W(t_k))\right \}
\end{eqnarray*}
\textbf{Algorithm:}
\begin{itemize}
\item Generate n independent standard normally distributed
random numbers $Z_k (k = 1,\cdots, n)$.
\item Implement the standard Brownian motion with the $Z_k$:
\begin{equation*}
\left\{\begin{array}{l}
W_0 = 0\\
W_k= W_{k-1}+\sqrt{\Delta t} Z_k; \quad k=1,2,\cdots , n
\end{array}\right.
\end{equation*}
\end{itemize}
The discrete SDE becomes:
\begin{eqnarray*}
S_k = S_{k-1}exp\left\{\left(r-d-\frac{\sigma^2}{2}\right)\Delta t+\sigma \sqrt{\Delta t}Z_k\right \}
\end{eqnarray*}
\begin{lstlisting}
-----------------------------------------------------------------------
M= 100000 ### Number of paths   
N= 47   ### number of steps  
K=1500
S0=1455.22
Sigma= 0.2228
d=0
r=0.0603
H=1570
T=47/365 ### The whole period T
Delta= T/N
S_T=matrix(rep(0, N*M), N, M)

for(j in 1:M){
  S_T[1, j] = S0 
  for(i in 1:(N-1)){
    S_T[i+1, j] = S_T[i,j]+(r-d)*S_T[i,j]*Delta+Sigma*S_T[i,j]*rnorm(1,0, Delta)
  }
}

for(j in 1:M){
  S_T[1, j] = S0 
  for(i in 1:(N-1)){
    S_T[i+1, j] = S_T[i,j]*exp((r-d-Sigma^2/2)*Delta+Sigma*sqrt(Delta)*rnorm(1))
  }
}

Maximum = apply(S_T, 2, max)
L1=numeric(M)
L2=numeric(M)
for(i in 1:M){
  L1[i]=exp(-r*T)*max(K-(S_T[N, i]),0)*max((H-Maximum[i])/(abs(H-Maximum[i])), 0)
}
for(i in 1:M){
  L2[i]=exp(-r*T)*max(K-(S_T[N, i]),0)*max((Maximum[i]-H)/(abs(Maximum[i]-H)), 0)
}

Price_UOBP = mean(L1)
Price_UIBP = mean(L2)

Price_UOBP
[1] 62.83318

Price_UIBP
[1] 1.984064

#### For Asian Put Option 

Mean = apply(S_T, 2, mean)

L3=numeric(M)
L4= numeric(M)

for(i in 1:M){
  L3[i] = exp(-r*T)*max(Mean[i]-K, 0)
}
for(i in 1:M){
  L4[i] = exp(-r*T)*max(K-Mean[i], 0)
}

Price_AC = mean(L3)
Price_AP = mean(L4)

Price_AC
[1] 11.76533

Price_AP
[1] 50.34212
-----------------------------------------------------------------------
\end{lstlisting}
\end{document}