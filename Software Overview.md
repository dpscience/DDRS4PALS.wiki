## Getting started

On running <b>DDRS4PALS</b> software the following splashscreen appears for a few seconds, showing up a conventional setup for Positron Annihilation Lifetime Spectroscopy (PALS) by Ortec.<br>
 
<img src="images/splashscreen.png" width="400">
<br><b>Fig. 1.</b> Splashscreen, showing up a conventional setup for Positron Annihilation Lifetime Spectroscopy (PALS) by Ortec. 

#### <b>DDRS4PALS</b> provides <span style="color:blue"><b>2 modi</b></span> to run this software (Fig.1).

<img src="images/selectModi.png" width="400"><br><b>Fig. 2.</b> DDRS4PALS provides two modi, an acquisition and simulation mode. 

## <b>1. data acquisition mode (Data-Acquisition)</b>

The <b>acquisition modus</b> represents the <i>real</i> mode and requires a connected <b>[DRS4 Evaluation Board](https://www.psi.ch/drs/evaluation-board)</b>.<br>
If no DRS4 Evaluation Board is available this mode is disabled and the button <i>Data-Acquisition</i> appears <i>grayed out</i> by showing the message<br><span style="color:red"><b>(DRS4-Board not connected!)</b></span> as seen in Fig.2.<br> Otherwise, the message <span style="color:green"><b>(DRS4-Board XXXX connected!)</b></span> is displayed, where <span style="color:green"><b>XXXX</b></span> is the <b>serial number</b> of the currently connected DRS4 Evaluation Board. 

How to install the driver of DRS4 Evaluation Board? Visit <b><a href="https://www.psi.ch/drs/software-download">https://www.psi.ch/drs/software-download</a></b>

#### hardware requirements:

- <b>analog input range: +/- 0.5V (use attenuators for the anode/dynode outputs)</b>
- <b>analog input channels: Chn1 & Chn2</b>

<img src="images/drs4EvalBoard.jpg" width="400">
<br><b>Fig. 3.</b> DRS4 Evaluation Board provided by the Paul Scherrer Institut (PSI). [<i>source: https://www.psi.ch/drs/evaluation-board</i>] 

## <b>2. simulation mode (Simulation - Pulse-Stream Analysis)</b>

The <b>simulation mode</b> does not require any connected hardware, i.e. the DRS4 Evaluation Board, and can be run anytime unless the linked library <i><b>DLTPulseGenerator.dll</b></i> is available in the executable (*.exe) path. If so, the message <b><span style="color:green">DLTPulseGenerator.dll vXX.XX (DD.MM.YYYY) loaded!)</span></b>, will be displayed, where <b><span style="color:green">vXX.XX</span></b> is the version and <b><span style="color:green">DD.MM.YYYY</span></b> the release date of the currently used DLTPulseGenerator library (Fig. 2).<br>

<b>[DLTPulseGenerator library](https://github.com/dpscience/DLTPulseGenerator)</b> provides the simulation of lifetime spectra according to the measurement setup: i.e. the kind of detectors (PMTs - Photomultiplier, Diodes, such as APDs - Avalanche Photodiodes) and the acquisition hardware (mostly a combination of ADC and FPGA and here, a combination of SCA (DRS4), ADC and FPGA). The simulation is based on pairs of non-TTL detector pulses which require the Constant Fraction Principle (CFD) for the determination of the exact timing signal. Any configurations made in the <b>acquisition mode</b> can be used in this mode. The simulation requires a simulation input file (see chapter XXX), where the pulse shape, pulse height spectra (PHS), hardware influences and the simulated lifetimes are defined. In principle, this mode should fully represent the <b>acqusition mode</b> without any hardware being connected. Therefore, DDRS4PALS software can be used without any limitations and the resulting spectra can be analysed as they were acquired in the <b>acquisition mode</b>. 

Starting <b>DDRS4PALS</b> software in the <b>simulation mode</b> will run the default demo simulation input file <i><b>generalSimulationSettings.drs4SimulationInputFile</b></i> with the corresponding demo settings file <i><b>drs4AutoSave.drs4LTSettings</b></i>. These files are found in the executable (*.exe) path. 

<b>The publication of this DLTPulseGenerator library can be found here: XXXXX</b>

Futhermore, this mode can be used to load and analyse a previously recorded (binary) pulse stream (see section XXX) as simulation input. This pulse stream can be recorded in both, the <b>acquisition and simulation mode</b>.

## Software Overview

This window will be displayed after selecting the <b>simulation mode</b> and running the default demo settings by pressing the <i>play sign</i> (indicated by the green bordered/red filled arrow in Fig.4).<br>
The following chapters will explain the software architecture, workflow and available configurations in detail. 

<img src="images/overview.png">
<br><b>Fig. 4.</b> Overview of DDRS4PALS software. The green bordered/red filled arrow indicates the <i>play sign</i>. which needs to be pressed to start the acquisition or simulation of detector-output pulses.











 


