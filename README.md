## Hardware
Nooelec SAWbird+ H1, RTL-SDR Blog V3, #10 can feed with coopper-wire prob on SMA connector, SMA cables

## Software
C++ - librtlsdr, FFTW
Python - Pandas, Matplotlib

## Pipeline
The can collects the 21 cm signal, the SAWbird amplifies and filters it, and the RTL-SDR digitizes it; a C++ program then averages FFTs into a power spectrum and saves it to CSV, and Python converts frequency to velocity and plots the on/off spectra.


## Plots

Cassiopeia (trimmed):
![Cassiopeia trimmed](plots/Cassiopeia2026-11-26T03:03:23Z_trim.png)

Pegasus (trimmed):
![Pegasus trimmed](plots/peg_2026-11-26T03:13:58Z_trim.png)

Cassiopeia on/off ratio (trimmed):
![Cassiopeia trimmed ratio](plots/Cassiopeia2026-11-26T03:03:23Z_trim_ratio.png)

Cassiopeia on/off ratio vs. velocity (trimmed):
![Cassiopeia velocity trimmed ratio](plots/Cassiopeia2026-11-26T03:03:23Z_velocity_trim_ratio.png)


## Analysis
Dividing Cassiopeia (on the galactic plane) by Pegasus (off the plane) cancels the bandpass ripple and shows a ~3% excess near 1420.405 MHz, peaking at about -15 km/s: neutral hydrogen moving toward us.

## Verification
The excess is centered on the 21 cm rest frequency, is broad unlike the narrow RFI spikes, and the ratio is flat at 1.00 elsewhere.

## Next Steps
Still need to run way more tests. I built a tripod version of the antenna but haven't tested it yet, so I'll be running a lot of tests on that in the coming weeks. Hopefully (at least) running analysis toward Perseus, Cygnus, and Aquila. I'm also adding an LSR correction to remove Earth's and the Sun's motion from the velocities, so the spectra can be compared directly with published hydrogen surveys.

## Photos

Can feed setup:

<img src="photos/can_setup.jpg" alt="Can feed setup" width="400">

Tripod version (untested):

<img src="photos/tripod.jpg" alt="Tripod version" width="400">
