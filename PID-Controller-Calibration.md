The following information is from [PID Controller For Lego Mindstorms Robots](http://www.inpharmix.com/jps/PID_Controller_For_Lego_Mindstorms_Robots.html).

#### Effects of *increasing* parameters

| Parameter | Rise time | Overshoot | Settling time | Error at equilibrium |
| --------- | --------- | --------- | ------------- | -------------------- |
| Kp | Decrease | Increase | Small change | Decrease |
| Ki | Decrease | Increase | Increase | Eliminate |
| Kd | Indefinite<br>(small decrease or increase) | Decrease | Decrease | None |

To tune your PID controller you follow these steps:

1) Set the Ki and Kd values to zero, which turns those terms off and makes the controller act like a simple P controller.

2) Set the Tp term to a smallish one.

3) Set the Kp term to a "reasonable" value. What is "reasonable"?
     1) I just take the maximum value we want to send to the motor's power control and divide by the maximum usable error value.
     2) Or, just set Kp to 1 and see what happens.

4) Run the robot and watch what it does. If it can't follow the line and wanders off then increase Kp. If it oscillates wildly then decrease Kp. Keep changing the Kp value until you find one that follows the line and gives noticeable oscillation but not really wild ones. We will call this Kp value "Kc" ("critical gain" in the PID literature).

5) Using the Kc value as Kp, run the robot along the line and try to determine how fast it is oscillating. This can be tricky but fortunately the measurement doesn't have to be all that accurate. The oscillation period (Pc) is how long it takes the robot to swing from one side of the line to the other then back to the side where it started.

6) You also need to know how fast the robot cycles through it's control loop. I just set the loop to a fixed number of steps (like 10,000) and time how long the robot takes to finish (or have the robot do the timing and display the result.) The time per loop (dT) is the measured time divided by the number of loops.

7) Use the table below to calculate a set of Kp, Ki, and Kc values. If you just want a P controller then use the line in the table marked P to calculate the "correct" Kp (Ki' and Kd' are both zero). If you want a PI controller then use the next line. The full PID controller is the bottom line.

8) Run the robot and see how it behaves.

9) Tweak the Kp, Ki and Kd values to get the best performance you can. You can start with fairly big tweaks, say 30% then try smaller tweaks to get the optimal (or at least acceptable) performance.

10) Once you have a good set of K's try to boost the Tp value, which controls the robot's straight speed.

11) Re-tweak the K's or perhaps even go back to step 1 and repeat the entire process for the new Tp value.

12) Keep repeating until the robot's behavior is acceptable.

#### Ziegler–Nichols method giving K' values

(loop times considered to be constant and equal to dT)

| Control Type | Kp | Ki' | Kd' |
| ------------ | -- | --- | --- |
| P | 0.50K<sub>c</sub> | 0 | 0 |
| PI | 0.45K<sub>c</sub> | 1.2K<sub>p</sub>dT/ P<sub>c</sub> | 0 |
| PD | 0.80K<sub>c</sub> | 0 | K<sub>p</sub>P<sub>c</sub> /(8dT) |
| PID | 0.60K<sub>c</sub> | 2K<sub>p</sub>dT / P<sub>c</sub> | K<sub>p</sub>P<sub>c</sub> / (8dT) |
