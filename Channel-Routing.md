## Background

T-Route has currently implemented two channel routing methods: the Muskingum Cunge (MC) and a diffusive wave. The MC is applied to only a synthetic channel cross section that is a compound channel cross section with a trapezoidal main and rectangular floodplain.  The flow in each segment at each time step is updated using a finite difference equation that is derived using a continuity equation and a storage equation ([The NCAR WRF-Hydro Modeling System Technical Description](https://wrf-hydro.readthedocs.io/en/latest/model-physics.html)). 

 $Q_d^c = C_1 Q_u^p + C_2 Q_u^c + C_3 Q_d^p + (dt \quad dx\quad ql)/D$

, where $$
\begin{align}
C_1 = \frac{c(dt/dx) - 2X}{2(1-x) + c(dt/dx)} \\
        
C_2 = \frac{c(dt/dx) + 2X}{2(1-x) + c(dt/dx)} \\

C_3 = \frac{2(1-x) + c(dt/dx)}{2(1-x) + c(dt/dx)}
\end{align}
$$        

$$
\begin{align}
\frac{1}{2} &= \text{First fraction} \\
\frac{3}{4} &= \text{Second fraction} \\
\frac{5}{6} &= \text{Third fraction}
\end{align}
$$
     
$∂u/∂t = c² ∂²u/∂x²$

