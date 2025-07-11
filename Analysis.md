
You will need to adjust the file input and output paths depending on where your files are stored. 

You can find all places that this is required by searching for:

`/PATH`  = general directory path

> This directory should hold:
> - redcap/demographics data file
> - Reference_simulations.tsv

`/PATH/SUBJECT_DATA/` = where your real participant's data is stored

> This directory should hold:
> - A sub-###.tsv file per participant

`/PATH/SIMULATED_NULL/` = where the tsv files for the 10,000 simulated null participants are
 > - 10000_random_participant_simulations_[#0-10,000].tsv




You may wish to edit the saving paths throughout the code to specify certain directories - currently it just saves into the same directory as the script.

