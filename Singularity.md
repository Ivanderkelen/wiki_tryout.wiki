Build a singularity container: 

sudo singularity build --sandbox /new.sand old.cont
sudo singularity exec --writable /new.sand bash
sudo singularity build /home/user/singularity/new.cont /new.sand