Ua=12; %V
Ra=23; %Ohm
La= 0.83e-3; %H
J=0.849e-7; %kgm^2
Bm=3.11e-7;%Nms
kfi=9.17e-3; %Nm/A
Mload=0; %2m Nm
Fc= 0.0008045;

A = [0 1 0;
     0 -(Bm/J) kfi/J;
     0 -(kfi/La) -(Ra/La)];
B_control = [0;0;1/La];
B_plant = [0, 0;
           0, -1/J
           1/La, 0];
C = [0 1 0];
D = [0];

A_ext = [A, zeros(3,1);
        1,0,0,0];

B_ext = [B_control; 0];

p_ext = [-14.2857,-1500,-2500,-5500];

k_ext = place(A_ext,B_ext,p_ext);
k_c = k_ext(:,1:end-1);
k_i = k_ext(:,end);