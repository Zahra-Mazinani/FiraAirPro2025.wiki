## 🎯 PID Controller – Proportional, Integral, Derivative

A PID controller continuously calculates an error value as the difference between a desired setpoint and a measured process variable, and applies a correction based on three components:

- **P (Proportional)**: Reacts to current error.
- **I (Integral)**: Reacts to accumulated past error.
- **D (Derivative)**: Reacts to rate of change of error.

### 📌 PID Control Equation (Text Form)

u(t) = Kp * e(t) + Ki * ∫ e(t) dt + Kd * de(t)/dt

Where:
- `u(t)` is the control output.
- `e(t)` is the current error = desired value - actual value.
- `Kp`, `Ki`, and `Kd` are the proportional, integral, and derivative gains.

### 📊 Components Summary

| Component | Role                         | Description |
|----------|------------------------------|-------------|
| **P**    | Immediate reaction            | Increases output proportionally to current error. |
| **I**    | Corrects cumulative error     | Accumulates past errors to eliminate long-term bias. |
| **D**    | Predictive damping            | Slows response based on the rate of error change. |

### ⚠️ Tuning Tips

- Start with P only; increase until you see stable oscillation.
- Add I to reduce steady-state error.
- Add D to dampen the system and reduce overshoot.
