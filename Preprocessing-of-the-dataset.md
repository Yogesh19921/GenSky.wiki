As mentioned earlier, GP only deals with numerical values, so the datasets had to be preprocessed. There are generally 3 steps in preprocessing the datasets:
1. Convert the pcap files to flow files using either Tranalyzer or Argus. This step can be skipped if the dataset is already in the form of flow file.
2. Extract necessary features from the flow file and map non-numerical values to numerical values. Eg- TCP is mapped to 1, UDP to 2 and so on. These mappings have been discussed further.
3. Create a new file with extracted features and the new mapped numerical values.

In step 2, we only keep relevant fields from the original dataset. This reduces the burden on GP and helps us get rid of redundancies as well as irrevelant fields. All of the fields kept and their description has been discussed in the individual datasets section.
