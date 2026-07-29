# PnP-FM-Seismic
PnP-FM-Seismic is detailed in the paper titled "Plug-and-Play Flow Matching for Post-Stack Seismic Impedance Inversion", which is currently under review.  Updates regarding the paper's publication status will be provided in due course.

[PyLops](https://github.com/PyLops/pylops)


## Getting Started

### Requirements

The code requires **Python >= 3.9** and the following dependencies:

```
numpy==2.2.6
torch==2.12.0
matplotlib==3.10.9
scipy==1.15.3
pylops==2.5.0

```

### Installation

1. Clone this repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Download pretrained model and dataset

Due to GitHub's file-size limit, the pretrained PnP-FM checkpoint and OpenFWI subset are provided separately through Baidu Netdisk.

### Files

- `model_final(fwi6000).pt`: pretrained PnP-FM model checkpoint.
- `subset_openfwi.npy`: OpenFWI training subset used for the generation experiment.

### Baidu Netdisk

- Download link: [https://pan.baidu.com/s/1BQsb9T4_SMNzqH_7glusWg?pwd=dph3](https://pan.baidu.com/s/1BQsb9T4_SMNzqH_7glusWg?pwd=dph3)
- Extraction code: `dph3`

After downloading, place both files in the `data and model` directory:

```text
PnP-FM-Seismic/
├── data and model/
│   ├── Marm.bin
│   ├── model_final(fwi6000).pt
│   └── subset_openfwi.npy
├── pnpfm/
│   ├── __init__.py
│   └── models.py
├── PnP-FM.ipynb
├── README.md
└── requirements.txt
```

### Running the Code

To reproduce the main results of the paper, simply run:

```bash
jupyter notebook
```

and open the file:

```
PnP-FM.ipynb
```

All results will be generated automatically.

## Contact

For questions or collaboration, please contact:

**Chong Xiong**  
📧 2024710198@yangtzeu.edu.cn
