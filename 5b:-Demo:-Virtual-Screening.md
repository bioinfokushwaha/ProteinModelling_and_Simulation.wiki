# virtual screening ###

## Server login details

``` 
ip-address : 172.18.0.91
username: nanobioinfo22
pwd:123456
Example : ssh -X nanobioinfo22@172.18.0.91

# once you login in server. write follow command
mkdir yourname
mkdir sandeep

# enter into folder 
cd sandeep

```

## Task -1: Natural compound library preparation for screening
### 1. Download of Zinc dataset in SDF
```
wget https://zinc.docking.org/substances/subsets/natural-products+for-sale.sdf?count=all

# A set of demo data is given in DATA folder at home directory
# copy source file from DATA folder
cp /home/nanobioinfo22/DATA/NC_Compound_Demo.sdf ./

```

### 2. Download and installation of open babel software in your linux system 
```
    1. openbable (already available on server )
    2. Mgltools  (already available on server )
    3. Autodock vina  (already available on server )

```

### 3. Extraction of ZNIC compounds

```
# see the content of SDF file
less NC_Compound_Demo.sdf

# extract the compounds in individual files
a)     	obabel NC_Compound_Demo.sdf -opdb --split zinc_id
b)     	mkdir NC_ENT
c)     	mv *.ent NC_ENT

Note: .ent is old pdb format
```
 
### 4. Renaming of ENT files (.ent) to PDB (.pdb)

```
a) mkdir NC_PDB
b)     	for f in NC_ENT/*.ent;
do cp "$f" NC_PDB/"$(basename "$f" .ent).pdb";
done

```

### 5. Conversion of PDB to PDBQT

```
mkdir NC_PDBQT
ls NC_PDB| while read line; do obabel NC_PDB/$line -opdbqt -m --gen3d best -p; done
mv *pdbqt NC_PDBQT/

Note: PDBQT [Protein Data Bank, Partial Charge (Q), & Atom Type (T)] format of molecules
 ```
 
## Task -2: Target protein preparation for screening

### 1. Download of targeted protein (pdbid: 5xp0) from protein databank (rcsb.org.)

### 2. Convert pdb to pdbqt 

```
# copy target protein (5xp0.pdb) from source folder DATA 
cp /home/nanobioinfo22/DATA/5xp0.pdb ./

# read file content
less 5xp0.pdb

# extract chain A from download pdb
less 5xp0.pdb |grep "^ATOM"|awk '{ if($5=="A") print $0}' >5xp0_A.pdb

# convert pdb to pdbqt
/Bioinfo/mgltools_x86_64Linux2_1.5.6/bin/pythonsh /Bioinfo/mgltools_x86_64Linux2_1.5.6/MGLToolsPckgs/AutoDockTools/Utilities24/prepare_receptor4.py -r 5xp0_A.pdb

```

### 3. a) Creation of conf.txt file

```
# Nano Conf.txt +press enter

# copy below text and paste in nano editor

receptor= 5xp0_A.pdbqt
center_x= -10.5545
center_y= 12.5225
center_z= -13.168
size_x= 40
size_y= 40
size_z= 40
exhaustiveness= 50
cpu= 1
num_modes= 5

# press CTRL +o + Enter

#CTRL + X
```
### 3b) Creation of vina.sh file for HTS

```
# Nano vina.sh +press enter

# copy below text and paste in nano editor

#!/bin/bash
mkdir Docking
for f in NC_PDBQT/*.pdbqt; do
	                	b=`basename $f .pdbqt`
	    	echo Processing file $b
	    	mkdir -p Docking/$b
	    	vina --config Conf.txt --ligand $f --out Docking/${b}/out.pdbqt
done

# press CTRL +o + Enter

#CTRL + X
```
 
### 3c) Running Vina for virtual screening

```
Open the terminal (Ctrl+Alt+T) and type the following command:

chmod a+x vina.sh

./vina.sh >>NC_Log.txt

```
### 3d) Summary table generation
``` 
less NC_Log.txt |grep -v -e "#" -e "done" -e "search" -e "seed" -e "*" -e "%" -e "--"|sed '/^$/d'|sed 's/Processing/\nProcessing/'

```