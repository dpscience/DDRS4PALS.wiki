## Getting started

On running <b>DDRS4PALS</b> software the following splashscreen appears for a few seconds where a conventional setup for Positron Annihilation Lifetime Spectroscopy (PALS) by Ortec is shown (Fig. 1).<br>
 
<img src="images/splashscreen.png" width="400">
<br><b>Fig. 1.</b> Splashscreen. A conventional setup for Positron Annihilation Lifetime Spectroscopy (PALS) by Ortec using NIM electronics is shown. 

#### <b>DDRS4PALS</b> provides <span style="color:blue"><b>2 modes</b></span>, the (1) data acquisition/real and the (2) simulation mode (Fig.2).

<img src="images/selectModi.png" width="400"><br><b>Fig. 2.</b> DDRS4PALS provides two modes, the (1) data acquisition and (2) simulation mode. The red message appears if no DRS4 Evaluation Board can be found or is connected via the USB slot. In this case DDRS4PALS is limited to be run in simulation mode only. Below this message, the currently loaded version of DLTPulseGenerator [xxx] is displayed.

## <b>1. data acquisition mode (Data-Acquisition)</b>

The <b>data acquisition mode</b> represents the <i>real</i> mode and requires a (connected) <b>[DRS4 Evaluation Board](https://www.psi.ch/drs/evaluation-board)</b> (Fig. 3).<br>
This mode is disabled if no DRS4 Evaluation Board is connected via the USB slot. In this case the button <i>Data-Acquisition</i> appears <i>grayed out</i> by showing the message<br><span style="color:red"><b>(DRS4-Board not connected!)</b></span> as seen in Fig.2.<br> Otherwise, the message <span style="color:green"><b>(DRS4-Board XXXX connected!)</b></span> is displayed, where <span style="color:green"><b>XXXX</b></span> is the <b>serial number</b> of the currently connected DRS4 Evaluation Board. 

#### driver:

For instructions how to setup and install the driver of the DSR4 Evaluation Board, please visit <b><a href="https://www.psi.ch/drs/software-download">https://www.psi.ch/drs/software-download</a></b>.

#### voltage and timing calibration:

Make sure that your DRS4 Evaluation Board was <b>voltage and timing calibrated</b> using the <b>[DRSOsc software or command line tool drscl](https://www.psi.ch/drs/software-download)</b> provided in the downloaded <b>[DRS4 software package](https://www.psi.ch/drs/software-download)</b>.   

#### requirements:

The following setup configurations areis required to use the DRS4 Evaluation Board in combination with <b>DDRS4PALS</b> software. 

- <b>analog input range: +/- 0.5V (use attenuators for the anode/dynode outputs to adapt to this range)</b>
- <b>analog input channels: Chn1 & Chn2</b>

Further information and the pecifications of the DRS4 Evaluation Board can be found here <b>[https://www.psi.ch/drs/evaluation-board]("https://www.psi.ch/drs/evaluation-board)</b>.

<img src="images/drs4EvalBoard.jpg" width="400">
<br><b>Fig. 3.</b> DRS4 Evaluation Board provided by the Paul Scherrer Institut (PSI) to get use of the DRS4 Chip. [<i>source: https://www.psi.ch/drs/evaluation-board</i>] 

## <b>2. simulation mode (Simulation - Pulse-Stream Analysis)</b>

The <b>simulation mode</b> does not require any connected hardware, i.e. the DRS4 Evaluation Board, and can be run anytime unless the linked library <b>[DLTPulseGenerator.dll](https://github.com/dpscience/DLTPulseGenerator/tree/master/DLTPulseGenerator/bin/)</b> is available in the executable (*.exe) path. If so, the message <b><span style="color:green">DLTPulseGenerator.dll vXX.XX (DD.MM.YYYY) loaded!)</span></b>, will be displayed where <b><span style="color:green">vXX.XX</span></b> is the version and <b><span style="color:green">DD.MM.YYYY</span></b> the release date of the currently used DLTPulseGenerator library (Fig. 2).<br>

#### Two modes are available to run the simulation mode. 

The simulation can be either based on<br> 


- (1) a <b>simulation input file (see chapter XXX) which makes use of DLTPulseGenerator library</b>, or
- (2) using a <b>previously recorded binary stream of the raw detector ouput-pulses (see chapter XXX)</b>.

#### (1) simulation input file (DLTPulseGenerator library)

<b>[DLTPulseGenerator library](https://github.com/dpscience/DLTPulseGenerator)</b> provides the simulation of lifetime spectra according to the measurement setup: i.e. the kind of detectors (PMTs - Photomultiplier, Diodes, such as APDs - Avalanche Photodiodes) and the acquisition hardware (mostly a combination of ADC and FPGA and here, a combination of SCA (DRS4), ADC and FPGA). The simulation is based on pairs of non-TTL detector pulses which require the Constant Fraction Principle (CFD) for the determination of the exact timing signal. Any configurations made in the <b>acquisition mode</b> can be used in this mode. The simulation requires a simulation input file (see chapter XXX), where the pulse shape, pulse height spectra (PHS), hardware influences and the simulated specific lifetimes (distributions) are defined. In principle, this mode can fully represent the <b>acqusition mode</b> without any hardware being connected. Therefore, DDRS4PALS software can be used without any limitations and the resulting spectra can be analysed as they were acquired in the <b>acquisition mode</b> with a real setup. 

Starting <b>DDRS4PALS</b> software in the <b>simulation mode</b> will run the default demo simulation input file <i><b>generalSimulationSettings.drs4SimulationInputFile</b></i> with the corresponding demo settings file <i><b>drs4AutoSave.drs4LTSettings</b></i>. These files are found in the executable (*.exe) path. 

#### publication
<b>[DLTPulseGenerator: A C++ library for the simulation of lifetime spectra based on detector-output pulses]()</b>

#### (2) binary stream of raw output-pulses

Moreover, the simulation mode can be used to analyse a binary stream of detector-pulses which were recorded in the acquisition mode before (or simulation mode as well). Therefore, your measurement can be analysed  later with different configurations and settings without being connected to the hardware. Detailed information about the binary pulse stream are found in chapter XXXX.

## Software Overview

After selecting one mode the following window as seen in Fig. 4 will be displayed.<br>Starting DDSR4PALS in the<b>simulation mode</b> will run the default demo settings by pressing the <i>play sign</i> (indicated by the green bordered/red filled arrow in Fig.4).<br>
The following chapters will explain the software architecture, workflow and available configurations in detail. 

<img src="images/overview.png">
<br><b>Fig. 4.</b> Overview of DDRS4PALS software. The green bordered/red filled arrow indicates the <i>play sign</i>. which must be pressed to start/stop the acquisition or simulation of detector-output pulses.











 


