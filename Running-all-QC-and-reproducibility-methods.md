3DChromatin_ReplicateQC
------
Welcome! This repository will allow you to measure the quality and reproducibility of 3D genome data.
It computes the following:

**Quality scores per sample** using
- QuASAR-QC (part of the hifive suite at http://github.com/bxlab/hifive)

**Reproducibility for pairs of samples** using 
- HiCRep (http://github.com/qunhualilab/hicrep)
- GenomeDISCO (http://github.com/kundajelab/genomedisco)
- HiC-Spector (http://github.com/gersteinlab/HiC-spector)
- QuASAR-QC (part of the hifive suite at http://github.com/bxlab/hifive)

This repository with a unified framework for running the QC and reproducibility methods above was put together by Oana Ursu. Thanks to Michael Sauria for providing wrapper scripts around the QuASAR method, Tao Yang for his assistance in integrating HiCRep into this repository, and Koon-Kiu Yan for his assistance in integrating HiC-Spector into this repository. 


Installation
----

```
git clone http://github.com/kundajelab/3DChromatin_ReplicateQC
cd 3DChromatin_ReplicateQC
install_scripts/install_3DChromatin_ReplicateQC.sh
```
**Note if you are installing these locally**: There are a few parameters you can provide to the installation script, to point it to your desired python installation, R installation, R library, modules and bedtools installation. Thus, you can run the above script as follows:

```
install_scripts/install_3DChromatin_ReplicateQC.sh --pathtopython /path/to/your/python --pathtor /path/to/your/R --rlib /path/to/your/Rlibrary --modules modulename --pathtobedtools path/to/your/bedtools
```

Quick start
------
Say you want to compare 2 contact maps. For this example, we will use a subset of datasets from Rao et al., 2014. 
First, configure the files used in the example:

```
examples/configure_example.sh
```

Then run all methods (both QC and reproducibility as follows):

```
python 3DChromatin_ReplicateQC.py run_all --metadata_samples examples/metadata.samples --metadata_pairs examples/metadata.pairs --bins examples/Nodes.w40000.bed.gz --outdir examples/output 
```
