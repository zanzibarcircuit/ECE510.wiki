# Challenge 28: Memristor Modeling

The goal this week was to model a memristor. I chose to implement the memristor in Python rather than ngspice, as SPICE simulation requires more overhead. The process for computing the memristor's updated values as time and applied voltage change is as follows:

## Algorithm

1. **Initialize**: Start with initial doped region width $x = x_0$. This parameter controls the resistance.

2. **Calculate Resistance**: Compute resistance based on current state:
   $$R(x) = R_{\text{on}} \cdot x + R_{\text{off}} \cdot (1-x)$$

3. **State Derivative**: Calculate the rate of change of $x$ with respect to time:
   $$\frac{dx}{dt} = \frac{\mu_v R_{\text{on}}}{D^2} i(t) f(x, p)$$
   
   where the current is $i(t) = \frac{v(t)}{R(x)}$ and the window function prevents $x$ from exceeding the bounds [0,1]:
   $$f(x, p) = 1 - (2x - 1)^{2p}$$

4. **Update State**: Advance the state using Euler integration:
   $$x(t + \Delta t) = x(t) + \frac{dx}{dt}(t) \Delta t$$

5. **Iterate**: Repeat steps 2-4 to continuously update the resistance.

## Python Implementation

The implementation uses `odeint` to solve the differential equation over a time vector, rather than iteratively in a loop:

```python
import numpy as np
from scipy.integrate import odeint

# Model parameters
Ron   = 1e3       # Ω (low-resistance state)
Roff  = 100e3     # Ω (high-resistance state)
Rinit = 80e3      # Ω (initial resistance at t=0)
D     = 5e-9      # m (film thickness)
uv    = 1e-13     # m²/(V·s) (ion mobility)
p     = 1         # window-function exponent

# Compute initial state variable x0 from Rinit = Ron*x0 + Roff*(1 - x0)
x0 = (Roff - Rinit) / (Roff - Ron)

# Time vector: simulate 0 to 2 ms in 1 μs steps
t = np.arange(0, 2e-3 + 1e-6, 1e-6)

# Input voltage: 1 V amplitude sine at 1 kHz
def Vinput(time):
    return np.sin(2 * np.pi * 1e3 * time)

# Window function: f(x,p) = 1 - (2*x - 1)^(2*p)
def window(x, p):
    return 1 - (2*x - 1)**(2*p)

# State derivative: dx/dt = (uv * Ron / D^2) * i(t) * f(x,p)
# where i(t) = v(t)/R(x) and R(x) = Ron*x + Roff*(1 - x)
def dx_dt(x, time):
    V = Vinput(time)
    R = Ron * x + Roff * (1 - x)
    i = V / R
    return (i * uv * Ron / D**2) * window(x, p)

# Integrate ODE
x = odeint(dx_dt, x0, t).flatten()

# Compute memristance, voltage, and current
R_mem = Ron * x + Roff * (1 - x)   # Ω
V_mem = Vinput(t)                  # V
I_mem = V_mem / R_mem              # A
```

## Results

With a 1 kHz, 1 V sine wave and the parameters specified above, the memristor shows modest resistance variation. The resistance change can be enhanced by adjusting parameters - for example, increasing the ion mobility by a factor of 10 produces significantly more resistance variation over time.

Key characteristics observed:
- The memristor exhibits hysteretic behavior
- Resistance varies continuously with applied voltage
- Parameter tuning allows control over the dynamic range

The complete Colab notebook for this challenge is available on GitHub.