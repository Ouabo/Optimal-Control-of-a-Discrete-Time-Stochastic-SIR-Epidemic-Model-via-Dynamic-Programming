
🚀 New Simulation: Optimal Intervention Strategies in a Stochastic SIR Model
Have you ever wondered:
•	How much intervention effort is needed when only a few individuals are infected?
•	Should intervention intensify as infections rise?
•	What is the long-term cost of letting an epidemic evolve without action?
To explore these questions, I developed a framework using a stochastic SIR model formulated as a Discrete-Time Markov Decision Process (DT-MDP). This approach computes optimal, time-varying intervention policies through dynamic programming and shows how decision-based control shapes epidemic trajectories.
🎥 Below is a short animation illustrating how the optimal control surface and the value function evolve over time.
The visualizations highlight how the optimal intervention (u^*(S,I)) depends jointly on the susceptible and infectious populations.
📌 Key Insights From the Model
•	Optimal control acts early and decisively when infection growth risks becoming exponential.
•	Strong interventions appear brief and targeted, rather than long, lockdown-like periods.
•	Controlled trajectories maintain lower infection curves and higher susceptible levels than uncontrolled ones.
•	The value function clearly shows how expected epidemic costs rise with infection prevalence and approach the terminal horizon.
🔬 A Note on Model Complexity
This is a deliberately simplified epidemiological model—not intended for direct policy design.
However, it provides a transparent, mathematically grounded view of how optimal decisions interact with epidemic uncertainty.
Even in this minimal setting, the MDP reveals when to act, how strongly to act, and what the consequences are if we do nothing.
📄 Full details, mathematical formulation, R Code, and figures are available in the PDF linked below:
👉 SIR_MDP_Optimal_Control.pdf
If you are working on epidemic modeling, stochastic control, or decision processes, I would be glad to exchange ideas!
#Epidemiology #StochasticModeling #OptimalControl #MDP #DynamicProgramming 
#AppliedMathematics #MathematicalModeling #PublicHealth #InfectiousDiseases 
#DataScience #AIforScience #Simulation #SystemsBiology #EpidemicControl 
#UncertaintyQuantification #ReinforcementLearning #SIRmodel #DecisionSupport 
#HealthModeling #ComputationalModeling #Research
