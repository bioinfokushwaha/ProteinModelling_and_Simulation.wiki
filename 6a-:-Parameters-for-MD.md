# System preparation
In the initial phase of our experiment, we need to set up our system. The workflow involves four commands:
* pdb2gmx
* editconf
* solvate
* genion

## gmx pdb2gmx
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

