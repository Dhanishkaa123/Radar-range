Evaluation of Radar Range Using Scilab

Aim

To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Scilab programming.

Theory

The Radar Range Equation is a key relationship used in radar system design to determine the maximum distance (range) at which a radar can detect a target.

It is expressed as:

<img width="965" height="329" alt="image" src="https://github.com/user-attachments/assets/14558683-2803-4fe1-bf3b-c0cafa7f279d" />



Algorithm
Initialize constants:

λ (wavelength) = 0.03 m

σ (radar cross section) = 1 m²

Vary each parameter while keeping the others constant:

Pt: 0.1 → 10

Gt: 1 → 50

Pm: 1e⁻¹⁵ → 1e⁻¹⁰

Compute maximum range using: R_max = ((Pt * Gt² * λ² * σ) / ((4π)³ * Pm))¼


Plot the following:

Pt vs Rmax

Gt vs Rmax

Pm vs Rmax

Procedure

Refer to the Algorithm and write the Scilab code for the experiment.

Open Scilab on your system.

Create a New Editor File:

Go to File → New → Script.

Type Your Code in the editor window.

Save the File with a suitable name (e.g., radar_range.sce).

Execute the Code:

Press F5 or click Execute → File with echo.

If Any Errors Occur:

Review and correct the code.

Save and run it again until it executes successfully.

Code:

    lambda = 0.03; 
    sigma = 1;     

    Pt_vals = 0.1:0.1:10;   
    Gt_const = 30;           
    Pm_const = 1e-13;        

     Rmax_Pt = ((Pt_vals .* Gt_const.^2 .* lambda.^2 .* sigma) ./ ((4*%pi)^3 .* Pm_const)).^(1/4);

    Gt_vals = 1:1:50;        
    Pt_const = 1;            
    Pm_const = 1e-13;

    Rmax_Gt = ((Pt_const .* Gt_vals.^2 .* lambda.^2 .* sigma) ./ ((4*%pi)^3 .* Pm_const)).^(1/4);
    Pm_vals = logspace(-15, -10, 50); 
    Pt_const = 1;
    Gt_const = 30;

    Rmax_Pm = ((Pt_const .* Gt_const.^2 .* lambda.^2 .* sigma) ./ ((4*%pi)^3 .* Pm_vals)).^(1/4);   

    subplot(3,1,1);
    plot(Pt_vals, Rmax_Pt, 'r', 'LineWidth', 2);

    subplot(3,1,2);
    plot(Gt_vals, Rmax_Gt, 'g', 'LineWidth', 2);

    subplot(3,1,3);
    plot(Pm_vals, Rmax_Pm, 'b', 'LineWidth', 2);
Output

<img width="1736" height="962" alt="image" src="https://github.com/user-attachments/assets/bdb6a444-ead3-4e33-9b0d-225a9db1aa07" />

Manual Calculation

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/1efc4f9f-7a25-4f74-8eb9-3ab0f2c6df0b" />


Result:

Thus, the maximum range of a radar system calculated using the Radar Range Equation is successfully verified using Scilab programming.
