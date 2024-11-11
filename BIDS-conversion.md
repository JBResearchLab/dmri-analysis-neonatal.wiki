*For TEBC and PRENCOG data, this step has likely already been completed
*

The current script is specific to the EBC data and will need to be modified for any newly acquired data! This can't be done until the data are acquired because the sequence names are needed to generate the config file used to convert the dicom data.

DICOM data need to be converted to [BIDS format](https://bids.neuroimaging.io/) for any projects with ongoing data collection. BIDS format provides a standardized way to organize neuroimaging datasets, which is helpful both when sharing datasets and when writing code that generalizes across datasets.

A directory showing BIDS format with example anatomical, diffusion, and functional files is provided below. For EBC data, field map data are acquired (saved in the fmap folder) and used for susceptibility distortion correction during the fMRIPrep step.