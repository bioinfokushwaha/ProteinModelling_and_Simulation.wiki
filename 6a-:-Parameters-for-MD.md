# System preparation
In the initial phase of our experiment, we need to set up our system. The workflow involves four commands:
* pdb2gmx
* editconf
* solvate
* genion

## Initial setup
The first command we are going to need is pdb2gmx, which is needed to generate three files.  

topol.top : The topology file will contain force field parameters information for each atom in the structure. This includes bonding as well as non bonding parameters.  
posre.itp: A position restraint file that will be useful in the equilibration step of our simulation.  
protein.gro : An output structure in the gro format. The result is a coordinate file that will have x, y, and z coordinates for each atom of the structure in it, much like a simple PDB file.  
This will be the starting point for our GROMACS simulation.  

The command is the following:  
```bash
gmx pdb2gmx -f protein.PDB -o protein.gro -water tip3p
```
> -f: input protein PDB structure (protein.pdb)  
> -o: output file (protein.gro)  
> -water: to select the water model to use (tip3p)  

Once you launched the command you will be asked to choose the Force Field you desire. Here you can find a list of the Molecular Mechanics Force Fields:

> [AMBER](https://ambermd.org/AmberModels.php) (Assisted Model Building and Energy Refinement)  
> [CHARMM](https://academiccharmm.org/) (Chemistry at Harvard Macromolecular Mechanics)  
> [GROMOS](http://www.gromos.net/) (GROningen MOlecular Simulation)  
> [OPLS](https://pubs.acs.org/doi/10.1021/ja9621760) (Optimized Potentials for Liquid Simulations)  

You should go through the scientific literature to decide which one is the most suitable to your specific case.

## Define a box
The editconf command defines the size and shape of the box for our simulation.  

The command is the following:  
```bash
gmx editconf -f protein.gro -o protein_box.gro -c -d 1.0 -bt cubic
```
> -f: protein structure gro file (protein.gro)  
> -o: output file (protein_box.gro)  
> -c: places the system in the center of the box  
> -d: places the system at the selected distance from the box (at least 1.0 nm in our case)  
> -bt: shape of the simulation box  

![image](https://user-images.githubusercontent.com/110457541/219360596-92dde741-f72c-4e2e-99d0-b4e5aeec4573.png)

## Solvate the system
We use this command to solvate the box.
```bash
gmx solvate -cp protein_box.gro -cs spc216.gro -o protein_solv.gro -p topol.top
```
> -cp: the starting structure for the solute (protein_box.gro)  
> -cs: the solvent. (Default is Simple Point Charge (spc) water)  
> -o: output file (protein_solv.gro)  
> -p: previously generated topology file (topol.top)  

![image](https://user-images.githubusercontent.com/110457541/219360642-161d3b29-e926-45d8-8c9a-310770356ae3.png)

## Neutralize
In the final step of the system preparation, we need to replace solvent molecules with ions. By adding ions we are able to neutralize the system. This is done by using two commands
```bash
1. gmx grompp -f ions.mdp -c protein_solv.gro -p topol.top -o ions.tpr
```
> -f: ions mdp file (ions.mdp)  
> -c: protein structure with solvent (protein_solv.gro)  
> -p: previously generated topology file (topol.top)
> -o: output file (ions.tpr)  
```bash
2. gmx genion -s ions.tpr -o system.gro -p topol.top -pname NA -nname CL -neutral
```
> -s: .tpr file for the ions (ions.tpr)  
> -o: output file (system.gro)  
> -p: topology file (topol.top)  
> -pname: name of the positive ions name  
> -nname: name of the negative charge ions  
> -neutral: tells GROMACS to neutralize the net charge of the system  

![image](https://user-images.githubusercontent.com/110457541/219362394-9df424c4-2b8e-4d4b-8fd4-f5c806584f32.png)

# Simulation
The second phase of this tutorial consists of actually simulating the system we prepared. The simulation procedure involves multiple steps.  
1. Energy minimization  
2. NVT equilibration  
3. NPT equilibration  
4. Production run  
They are all based on two modules:  
* grompp  
* mdrun  
The general idea is similar to what we saw for the genion module. We use the grompp module to assemble a tpr input file. The difference is that we run the input file with the mdrun command. We will need an mdp parameter file for each run to define the simulation settings.

