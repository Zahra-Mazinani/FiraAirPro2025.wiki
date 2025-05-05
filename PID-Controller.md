
# 🛠️ PID Controller – Proportional, Integral, Derivative

## 🎯 What is PID?

A **PID controller** continuously calculates an error value as the difference between a desired setpoint (target) and the actual value. It applies a correction based on three components:

- **P (Proportional)**: Reacts to the current error.
- **I (Integral)**: Reacts to the accumulated past error.
- **D (Derivative)**: Reacts to the rate of change of error.

The **PID control equation** is:

u(t) = Kp * e(t) + Ki * ∫ e(t) dt + Kd * de(t)/dt


Where:
- `u(t)` is the control output (what you send to the drone).
- `e(t)` is the current error (desired value - actual value).
- `Kp`, `Ki`, and `Kd` are the proportional, integral, and derivative gains.

### 📊 Components Summary

| Component | Role                         | Description |
|-----------|------------------------------|-------------|
| **P**     | Immediate reaction            | Increases output proportionally to current error. |
| **I**     | Corrects cumulative error     | Accumulates past errors to eliminate long-term bias. |
| **D**     | Predictive damping            | Slows response based on the rate of error change. |

## 🧰 How We Tuned the Parameters

Tuning the PID controller involves adjusting the values of `Kp`, `Ki`, and `Kd`. Here's the approach we used:

- **Proportional Gain (Kp)**: The `Kp` value controls the strength of the correction based on the current error. If `Kp` is too high, the drone may overcorrect and oscillate around the gate. We started by gradually increasing `Kp` until we saw stable movement without oscillations.
  
- **Integral Gain (Ki)**: The `Ki` value helps eliminate steady-state errors by accumulating past errors over time. If the drone drifts slightly off-center, `Ki` ensures it eventually corrects its position.

- **Derivative Gain (Kd)**: The `Kd` value reduces oscillations and overshoot by reacting to the rate of error change. It smooths the system’s response, ensuring that the drone doesn’t overshoot the gate.

### ⚙️ Example of Tuning Process

1. Start with `Kp = 1.0`, `Ki = 0.0`, and `Kd = 0.0`.
2. Gradually increase `Kp` until the drone’s reaction to error is noticeable but stable.
3. Add `Ki` to reduce any persistent drift and minimize steady-state error.
4. Finally, introduce `Kd` to prevent overshoot and slow down the drone’s approach to the gate.

## 🚀 Examples of Drone Behavior Using PID

Here are a few examples of how PID tuning affects the drone’s behavior:

- **Proportional Control (P)**: The drone reacts proportionally to how far it is from the gate. If `Kp` is too high, it might oscillate past the gate and need further adjustments.
- **Integral Control (I)**: This helps eliminate constant, small errors that would persist without adjustment. It’s especially useful for minor drift or bias.
- **Derivative Control (D)**: This slows down the drone’s movement as it gets closer to the gate, preventing it from overshooting.

## 🎯 Final Thoughts

Implementing a PID controller for drone navigation allows precise control over its movements. By carefully tuning the PID parameters, we can ensure that the drone will align perfectly with the gate, adjusting its speed and direction based on real-time feedback.

---
### ⚠️ Tuning Tips

- Start with **P** only; increase until you observe stable movement or oscillation.
- Add **I** to minimize steady-state error and drift.
- Add **D** to reduce overshoot and dampen oscillations.

By tuning the PID controller carefully, the drone can be made to navigate and align perfectly with the gate in a controlled manner.

