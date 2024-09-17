## Background

T-Route has currently implemented two channel routing methods: the Muskingum Cunge (MC) and a diffusive wave. In the MC, the flow in each segment at each time step is updated using a finite difference equation that is derived using a continuity equation and a storage equation. 

 $Q_d^c = C_1 Q_u^p + C_2 Q_u^c + C_3 Q_d^p + (dt \quad dx\quad ql)/D$

, where $C_1 = \frac{c \quad (dt/dx) - 2X}{2(1-x) + c(dt/dx)}$

Inline equation: $E = mc^2$
     
$∂u/∂t = c² ∂²u/∂x²$

