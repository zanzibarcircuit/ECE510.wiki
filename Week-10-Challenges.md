# Challenge 28

The goal this week was to model a memristor. I chose to just implement the memristor in python rather than in ngspice as spice simulation requires a bit more overhead. The process for computing the memristor's updated values as time and applied voltage change are as follows:

1. Start with initial value of doped region width $x = x_0$. This changes the region width and changes the resistance.
2. Calculate R based on initial value of $x$: $R = R_{on} \cdot x + R_{off} \cdot (1-x)$.
3. Calculate derivative of $x$ with respect to time ($t$) $$\frac{dx}{dt} = \frac{\mu_v R_{on}}{D^2} i(t) f(x, p)$$ using the window function to keep the boundary within 0 and 1 $$f(x, p) = 1 - (2x - 1)^{2p}$$.
4. Update $x$ by advancing $t$ using $x(t + \Delta t) = x(t) + \frac{dx}{dt}(t) \Delta t$
5. Repeat 2-5 to continously change the resistance. 

# Python implementation
Below is the python implementation with help from ChatGPT. This is computed in one line of code rather than iteratively in a loop. Specifically, the entire differential equation is solved with the intermediate values described above over a time vector using `odeint`.

```python
# Model parameters (adjusted for larger ΔR)
Ron   = 1e3       # Ω (low-resistance state)
Roff  = 100e3     # Ω (high-resistance state)
Rinit = 80e3      # Ω (initial resistance at t=0)
D     = 5e-9      # m (film thickness, halved from 10e-9 to 5e-9)
uv    = 1e-13     # m²/(V·s) (mobility, 10× larger than 1e-14)
p     = 1         # window-function exponent

# Compute initial state-variable x0 from Rinit = Ron*x0 + Roff*(1 - x0)
x0 = (Roff - Rinit) / (Roff - Ron)

# Time vector: simulate 0 to 2 ms in 1 µs steps
t = np.arange(0, 2e-3 + 1e-6, 1e-6)

# Input voltage: 1 V amplitude sine at 1 kHz
def Vinput(time):
    return np.sin(2 * np.pi * 1e3 * time)

# Window function: f(x,p) = 1 - (2*x - 1)^(2*p)
def window(x, p):
    return 1 - (2*x - 1)**(2*p)

# State-derivative: dx/dt = (uv * Ron / D^2) * i(t) * f(x,p)
#    where i(t) = v(t)/R(x) and R(x) = Ron*x + Roff*(1 - x)
def dx_dt(x, time):
    V = Vinput(time)
    R = Ron * x + Roff * (1 - x)
    i = V / R
    return (i * uv * Ron / D**2) * window(x, p)

# Integrate ODE
x = odeint(dx_dt, x0, t).flatten()

# Compute memristance R_mem, voltage V_mem, and current I_mem
R_mem = Ron * x + Roff * (1 - x)   # Ω
V_mem = Vinput(t)                  # V
I_mem = V_mem / R_mem              # A
```

# Results
With a 1 kHz, 1 V sine wave, and the parameters specified above the resistor changes in this manner. 

![image](https://github.com/user-attachments/assets/c9b35b27-05f2-41e1-a1e7-233dfc396b71)

It's not a huge difference but that can be changed by updating some parameters. Below the mobility is increased by a factor of 10 and we can see a lot more resistance change over time.

![image](https://github.com/user-attachments/assets/75a1c02e-ca58-4648-9735-ce66f900be5f)

The colab notebook for this challenge is available on github. 




