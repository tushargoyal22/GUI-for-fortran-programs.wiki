## File formats of various input files:
### 1. in_3.dat

&nbsp;&nbsp;1. 1st line<br>
&nbsp;&nbsp;&nbsp;&nbsp;* nz<br>
&nbsp;&nbsp;&nbsp;&nbsp;* nm<br>

&nbsp;&nbsp;2. 2nd line<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Length (Le)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Bulk density of porous media (ρb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Run time (Tmax)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Pulse time (Tp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* ∆t<br>
&nbsp;&nbsp;&nbsp;&nbsp;* ∆x<br>


&nbsp;&nbsp;3. 3rd line<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Porosity of the macropore region (θf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Porosity of the mesopore region (θs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Porosity of the micropore region (θim)<br>


&nbsp;&nbsp;4. 4th line<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Instantaneous sorption fraction in macropore region (Ff)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Instantaneous sorption fraction in mesopore region (Fs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Instantaneous sorption fraction in micropore region (Fim)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Fraction of sorption site available for macropore region (ff)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Fraction of sorption site available for mesopore region (fs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Fraction of sorption site available for immobile region (fim)<br>

&nbsp;&nbsp;5. 5th line<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Equilibrium sorption coefficient in macropore region (Kf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Equilibrium sorption coefficient in mesopore region (Ks)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Equilibrium sorption coefficient in micropore region (Kim)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Rate-limited sorbed coefficient in macropore region (kf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Rate-limited sorbed coefficient in mesopore region (ks)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Rate-limited sorbed coefficient in micropore region (kim)<br>

### 2. in_1.dat

&nbsp;&nbsp;&nbsp;&nbsp;* Mesopore seepage velocity (qs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Macropore seepage velocity (qf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Solute mass transfer rate b/w meso-micropore (ωim)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Solute mass transfer rate b/w meso-macropore (ωsf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Dispersivity (alphaL)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* No. of observation time steps<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Experimental data (%Input from txt file or excel copy paste)<br>

### 3. in_2.dat

&nbsp;&nbsp;&nbsp;&nbsp;* No. of observation distances to print<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Observation distances (% according to No.of observation distances)<br>
&nbsp;&nbsp;&nbsp;&nbsp;* Time steps (%Input from txt file or excel copy paste)<br>
