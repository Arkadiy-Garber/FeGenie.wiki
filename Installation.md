## Quick Installation with Conda

`git clone https://github.com/Arkadiy-Garber/FeGenie.git`

`cd FeGenie`

`./setup.sh`

`source activate fegenie`


## Regular Installation

### Dependencies

`git clone https://github.com/Arkadiy-Garber/FeGenie.git`
`cd FeGenie`

Put the FeGenie master directory into your path

`export PATH=$PATH:$(pwd)`

* Python (version 3.6 or higher)
* Diamond (version 0.9.22.123) (only necessary if you are doing the cross-validation against a reference database)
* BLAST (version 2.7.1+)
* HMMER (version 3.2.1)
* Prodigal (version 2.6.3)
* R (version 3.5.1) (required packages: ggplot2, ggdendro, reshape2, grid, argparse, ggpubr, tidyverse)