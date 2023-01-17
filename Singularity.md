# Build a singularity container: 

1. build sandbox: 
sudo singularity build --sandbox /new.sand old.cont
2. edit the sandbox 
sudo singularity exec --writable /new.sand bash
3. create the container from the sandbox
sudo singularity build /home/user/singularity/new.cont /new.sand