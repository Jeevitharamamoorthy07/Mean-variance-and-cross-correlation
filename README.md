# Mean-variance-and-cross-correlation
To design and implement a web-based interactive demonstration of different analog modulation techniques—Amplitude Modulation (AM), Frequency Modulation (FM), Double Sideband Suppressed Carrier (DSB-SC), and Single Sideband Suppressed Carrier (SSB-SC)—using HTML, CSS, and JavaScript with graphical plotting.

---

Algorithm

1. Start the program.

2. Input carrier frequency (fc), message frequency (fm), and modulation index (μ or β).

3. Select the modulation type (AM, FM, DSB-SC, or SSB-SC) from the dropdown.

4. Generate the time base t using a sampling frequency (fs).

5. Create:

Message signal: m(t) = cos(2πfmt)

Carrier signal: c(t) = cos(2πfct)

6. Perform modulation based on selected type:

AM:
s(t) = [1 + μcos(2πfmt)]cos(2πfct)

FM:
s(t) = cos(2πfct + βsin(2πfmt))

DSB-SC:
s(t) = cos(2πfmt) × cos(2πfct)

SSB-SC:

Upper Sideband (USB):
s(t) = cos(2πfct)cos(2πfmt) − sin(2πfct)sin(2πfmt)

Lower Sideband (LSB):
s(t) = cos(2πfct)cos(2πfmt) + sin(2πfct)sin(2πfmt)

7. Plot message, carrier, and modulated signals using Plotly.js.

8. Display results on the web interface.

9. End the program


Theory

Modulation is the process of varying a carrier signal in accordance with a message signal to enable efficient transmission over communication channels.

Amplitude Modulation (AM): The amplitude of the carrier varies with the instantaneous amplitude of the message signal.

Frequency Modulation (FM): The frequency of the carrier varies with the message signal’s amplitude.

Double Sideband Suppressed Carrier (DSB-SC): Both upper and lower sidebands are transmitted, but the carrier is suppressed.

Single Sideband Suppressed Carrier (SSB-SC): Only one sideband (upper or lower) is transmitted, improving bandwidth efficiency.

This web-based model allows visualization of these modulations in real time, demonstrating how different parameters like carrier frequency, message frequency, and modulation index affect the waveform.

Program:

```

function X=f(x)
    z=6 * (1-x) **2;
    X=x*z;
endfunction
a=0;
b=1;
EX=intg(a,b,f);
function Y=c(y)
    z=7 * (1-y) **2;
    Y=y*z;
endfunction
EY=intg(a,b,c);
disp(EX,"i)Mean of X=")
disp(EY,"Mean of  Y=")

function X=g(x)
    z=6 * (1-x) **2;
    X=x **2 *z;
endfunction
a=0;
b=1;
EX2=intg(a,b,g);
function Y=h(y)
    z=7 * (1-y) **2;
    Y=y **2 *z;
endfunction
EY2=intg(a,b,h);
vX2=EX2-(EX) **2;
vY2=EY2-(EY) **2;
disp(vX2,"ii)Variance of X");
disp(vY2,"Variance of Y");

x=input("type in the reference sequence=");
y=input("type in the reference sequence=");
n1=max(size(y))-1;
n2=max(size(x))-1;
r=corr(x,y,n1);
plot2d3('gnn',r);
```
Output:

<img width="1920" height="1008" alt="Screenshot 2025-09-26 233433" src="https://github.com/user-attachments/assets/29d05a5d-6d0b-461b-8f04-d1c646a7129f" />

Tabulation:

![WhatsApp Image 2025-10-29 at 10 45 55_9dbcf233](https://github.com/user-attachments/assets/850b9ab5-ad8a-43d4-8ac0-178a422ee9fd)

![WhatsApp Image 2025-10-29 at 10 45 24_db7dad31](https://github.com/user-attachments/assets/d0b5762f-eb52-4495-8efc-96ea6af289dc)

![WhatsApp Image 2025-10-29 at 10 45 24_c1bdbf5c](https://github.com/user-attachments/assets/36f2e4b0-7b60-4cef-b6e9-346c25375413)

Calculation:

i) Mean of X =0.5 ;Mean of Y =0.5

ii) Variance of X =-0.05 Variance of Y =-0.05

Cross Correlation: Type in the reference sequence = [1 2 3 4 5 6 7 8]

Type in the second sequence = [1 2 3 4 5 6 7 8]

RESULT:

Thus the mean , variance and cross correlation are executed in Scilab and output is verified.

