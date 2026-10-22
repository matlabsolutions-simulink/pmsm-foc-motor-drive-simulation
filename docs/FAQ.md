# Pmsm Foc Motor Drive Simulation — Engineering FAQ & Troubleshooting

> Verified solutions to real student and researcher laboratory inquiries.

### Q: How to tune PI current loop gains (d-q axis) for Surface PMSM vector control to avoid overshoot?

**Verified Technical Solution:**

In Surface Permanent Magnet Synchronous Motor (SPMSM) Field-Oriented Control (FOC):

1. **Modulus Optimum PI Tuning:**
   The continuous open-loop plant transfer function for the d-q current dynamics is:
   G_i(s) = \frac{1}{R_s + s L_q}
   To cancel the plant pole at $-R_s / L_q$, set the integral time constant  = \frac{L_q}{R_s}$.

2. **Gains Calculation:**
   Using a desired closed-loop current bandwidth $\omega_{bw} = 2\pi f_{bw}$ (typically $ to $ rad/s):
   `matlab
   Kp = L_q * omega_bw;
   Ki = R_s * omega_bw;
   `
   This gives a first-order closed-loop tracking response without overshoot: $\frac{I_q(s)}{I_q^*(s)} = \frac{\omega_{bw}}{s + \omega_{bw}}$.

3. **Cross-Coupling Decoupling:**
   At high rotor speeds $\omega_e$, feedforward cross-coupling voltages ( = -\omega_e L_q i_q$ and  = \omega_e (L_d i_d + \lambda_m)$) must be added to the controller outputs to prevent axis crosstalk.

Explore full Simulink model benchmarks at https://www.matlabsolutions.com/simulink-project-ideas.php.

---

