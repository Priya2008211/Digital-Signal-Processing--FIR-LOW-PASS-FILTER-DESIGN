# Digital-Signal-Processing--FIR-LOW-PASS-FILTER-DESIGN
## AIM:
To generate design of low pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the Low Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
clc;             % Clear screen

clear all;       % Clear workspace

close all;       % Close all figure windows

wc = input('Enter the value of wc = ');

N = input('Enter the value of N = ');

alpha = (N-1)/2;

% Ideal Low Pass Filter Coefficients

n = 0:1:N-1;

hd = sin(wc*(n-alpha+eps))./(pi*(n-alpha+eps));

hd(alpha+1) = wc/pi;

% Blackman Window Sequence

wh = 0.42 - 0.5*cos((2*pi*n)/(N-1)) ...
     + 0.08*cos((4*pi*n)/(N-1));

% Low Pass Filter Coefficients

hn = hd .* wh;

% Frequency Response

w = 0:0.01:pi;

h = freqz(hn,1,w);

% Plot the Low Pass Filter

plot(w/pi,abs(h),'blue');

grid on;

xlabel('Normalized Frequency (\omega/\pi)');

ylabel('Magnitude');

title('Low Pass FIR Filter using Blackman Window');

## OUTPUT:
<img width="1741" height="875" alt="Screenshot 2026-12-08 113153" src="https://github.com/user-attachments/assets/8eb50a0d-4c9f-4722-baf3-e93bc6e990ab" />

## RESULT:
<img width="1599" height="891" alt="WhatsApp Image 2026-12-11 at 10 29 09 PM" src="https://github.com/user-attachments/assets/9535e4df-21a7-4f13-b5e6-741d712cfd5b" />

