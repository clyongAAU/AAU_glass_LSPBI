# Deep learning force field for Li-S-P-B-I solid electrolyte

# Supplementary Data
This repository includes the data and analysis code used in the paper listed above.

Folders:
LSPBI_final_data
Folders containing the training dataset and validation dataset, which was used to trained the deep learning force field by using DeepMD-kit.
```
├── B_cubic
│   └── Li0S0P0B192I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── B2S3_Mono
│   └── Li0S72P0B48I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── .DS_Store
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── B2S3_Tetragonal
│   └── Li0S72P0B48I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── B2S3_Tetragonal_L
│   └── Li0S300P0B200I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── B2S3_Tri
│   └── Li0S72P0B48I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── B2S3_tri_300K
│   └── Li0S72P0B48I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── BI_Hexagonal
│   └── Li0S0P0B24I72
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── I_Tetragonal
│   └── Li0S0P0B0I96
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── Li
│   └── Li54S0P0B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── Li2PS3-hex
│   └── Li32S48P16B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── Li2PS3-orth
│   └── Li32S48P16B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── Li2S
│   └── Li64S32P0B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── Li2S_300K
│   └── Li64S32P0B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── Li6PS5I_Cubic
│   └── Li48S40P8B0I8
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── Li6PS5I_Monoclinic
│   └── Li96S80P16B0I16
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LiB_cubic
│   └── Li48S0P0B48I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LiI_cubic
│   └── Li48S0P0B0I48
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LiI_cubic_300K
│   └── Li48S0P0B0I48
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LiI_Hex
│   └── Li54S0P0B0I54
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LiI_Hex2
│   └── Li54S0P0B0I54
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a0_1000K
│   └── Li42S42P0B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a0_3000K
│   └── Li42S42P0B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a0_600K
│   └── Li42S42P0B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a10_1000K
│   └── Li42S62P8B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a10_3000K
│   └── Li42S62P8B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a10_600K
│   └── Li42S62P8B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a100_1000K
│   └── Li21S121P40B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a100_3000K
│   └── Li21S121P40B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a100_600K
│   └── Li21S121P40B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a25_1000K
│   └── Li42S92P20B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a25_3000K
│   └── Li42S92P20B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a25_600K
│   └── Li42S92P20B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a3_3000K
│   └── Li105S120P6B50I45
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a5_1000K
│   └── Li42S52P4B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a5_3000K
│   └── Li42S52P4B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a5_600K
│   └── Li42S52P4B20I18
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a50_1000K
│   └── Li21S71P20B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a50_3000K
│   └── Li21S71P20B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a50_600K
│   └── Li21S71P20B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a75_1000K
│   └── Li21S96P30B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a75_3000K
│   └── Li21S96P30B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── LSPBI_a75_600K
│   └── Li21S96P30B10I9
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── P
│   └── Li0S0P48B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── P2S5_Triclinic_3000K
│   └── Li0S80P32B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── P2S5_Triclinic_300K
│   └── Li0S80P32B0I0
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── P4S3I2_Orthorhombic
│   └── Li0S48P64B0I32
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
├── P4S3I2_Triclinic
│   └── Li0S48P64B0I32
│       ├── box.raw
│       ├── coord.raw
│       ├── energy.raw
│       ├── force.raw
│       ├── set.000
│       │   ├── box.npy
│       │   ├── coord.npy
│       │   ├── energy.npy
│       │   ├── force.npy
│       │   └── virial.npy
│       ├── type_map.raw
│       ├── type.raw
│       └── virial.raw
└── S
    ├── .DS_Store
    └── Li0S32P0B0I0
        ├── box.raw
        ├── coord.raw
        ├── energy.raw
        ├── force.raw
        ├── set.000
        │   ├── box.npy
        │   ├── coord.npy
        │   ├── energy.npy
        │   ├── force.npy
        │   └── virial.npy
        ├── type_map.raw
        ├── type.raw
        └── virial.raw
```


# INSTALL

To install the new version of DeepMD-kit and corresponding LAMMPS, follow the instructions in the DeepMD-kit documentation.
The link for DeepMD is https://docs.deepmodeling.com/projects/deepmd/en/r2/install/easy-install.html

The sif file on computational workstation could be generated by using the following command:

```
Bootstrap: docker
From: docker.io/ubuntu:22.04

%files

%post
    apt-get update -y
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        wget \
        python3 \
        python3-pip \
        git  \
        build-essential

	pip install deepmd-kit[gpu,cu12,lmp]
		
%environment
```


# USE POTENTIAL

To use the potential in LAMMPS use the following commands:

```
pair_style      deepmd ../LSPBI.pb
pair_coeff      * * Li S B I P
```
# Computational Efficiency (Compared with Mace)

**GPU:** Tesla V100, 32GB

- **Current deep learning force field (by using deepmd):** ~ 8 ns/day for 300 atom LSPBI sample
- **Mace-omat:** ~ 1 ns/day for 300 atom LSPBI sample  
- **Mace-MP:** ~ 1 ns/day for 300 atom LSPBI sample

![alt text](Computational_efficiency-1.png)

