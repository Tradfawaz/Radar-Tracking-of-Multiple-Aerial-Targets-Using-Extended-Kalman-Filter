This project tracks two targets at the same time using noisy measurements from a ground-based radar. An Extended Kalman Filter (EKF) estimates each target's motion with a Constant Acceleration (CA) model and handles the nonlinear range, azimuth and elevation measurements. At each time step, Global Nearest Neighbor (GNN) data association assigns each radar measurement to the correct target.

The tracker was tested in simulation, including a 100-run Monte Carlo study. The RMSE and standard deviation bounds showed stable convergence and reliable tracking across all runs.

The full method and results are in the paper.



https://github.com/user-attachments/assets/47ec834a-1279-4eea-9324-ff51c0f8106c

