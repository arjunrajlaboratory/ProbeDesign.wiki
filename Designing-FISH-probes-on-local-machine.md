If you are not connected to ethernet within the Raj lab, you can follow these instructions to design FISH probes with the default masking steps performed on your local machine.

https://www.dropbox.com/sh/2x6mjwz8y6s74xc/AADFoF1_3dpcOy-E0Y7dVeqda?dl=0

You will need to install bowtie (recommended version 0.12.7). Bowtie can be downloaded from [Sourceforge](https://sourceforge.net/projects/bowtie-bio/files/bowtie/) or from the Raj lab [Dropbox](https://www.dropbox.com/sh/6q1bnpl60r24byz/AAAGFIxAGV4PKK6qmk--8WDZa?dl=0), [Dropbox external](https://www.dropbox.com/sh/2x6mjwz8y6s74xc/AADFoF1_3dpcOy-E0Y7dVeqda?dl=0). If needed, rename the downloaded folder to 'bowtie' (e.g. bowtie-0.12.7 -> bowtie). Next, move the folder one of these paths: /usr/bin/bowtie, $HOME/bowtie, $HOME/Dropbox (RajLab)/probeDesign/bowtie, or $HOME/Downloads/bowtie. Note, for members of the Raj lab, you may be able to simply sync and download probeDesign/bowtie to your local computer. 

In the terminal on Mac, you can check the bowtie installation by typing: 
```
$HOME/Dropbox (RajLab)/probeDesign/bowtie -h
```
You should see:
```
Usage: 
  bowtie [options]* <ebwt> {-1 <m1> -2 <m2> | --12 <r> | <s>} [<hit>] 
```
followed by a long list of options. 

The bowtie binary download from Dropbox includes several pre-indexed genomes & sequence databases. These include all the genomes & sequence databases on the Rajlab probe design server. If you downloaded bowtie from sourceforge, you may download the indexes from [Dropbox](https://www.dropbox.com/sh/81dpffus03h0ctu/AABt-TgJgIfoaWxqV--IijkMa?dl=0) and copy them to the indexes/ subdirectory within your bowtie folder. 

The ProbeDesign software uses python to call bowtie. Make sure MATLAB is configured to run python (see instructions [here](https://www.mathworks.com/help/matlab/matlab_external/install-supported-python-implementation.html). FindProbesLocal.m has been tested on systems running python versions ≥ 2.7. 

You can now design RNA FISH probes remotely using findprobesLocal.m. FindprobesLocal.m accepts the same parameters as findprobesHD.m. For example, to design RNA FISH probes targeting the sequence in 'yourFastaFile.fa' type the following into your MATLAB command window:
```matlab
>> findprobesLocal('path/to/yourFastaFile.fa')
```
Additional example MATLAB commands with example fasta files and the expected output can be found [here](https://www.dropbox.com/sh/s52qbmt9we7iy02/AAD9nI0Pg6l0JISzGzmpD36oa?dl=0).