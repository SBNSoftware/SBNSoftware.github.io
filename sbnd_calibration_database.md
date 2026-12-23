---
layout: page
title: SBND Calibration Database
description: SBND Calibration Database Instructions
toc: true
---

# SBND Calibration Database

Original author: Marina Reggiani-Guzzo, PDRA at University of Edinburgh, mguzzo@ed.ac.uk (at original time of writing)

Current database manager: Lucy Kotsiopoulou, PhD student at University of Edinburgh, l.kotsiopoulou@sms.ed.ac.uk

Last update: 22nd December 2026

---

Hi there! Welcome to the documentataion page of the current status of the SBND Calibration Database! Please contact the current database manager if you find any wrong or outdated information on this page.

Currently only the database manager can make changes to the online database, create new tables and download the .db file to be added into sbndcode later by the Calibration Conveners. **If you need to make a change to any of the tables currently on the database or add a new table please first consult the instructions in the first presentation below (SBN-doc-42768) and then contact the current database manager to discuss implementing the change.**

**Information about the database can be found in these presentations on the SBND docdb:**
- "Calibration update: status and quick guidelines": Lucy Kotsiopoulou, 7th August 2025 (SBN-doc-42768)
- "SBND Calibration Database (update)": Alejandro Sánchez Castillo & Marina Reggiani-Guzzo & Moon Jung, 6th March 2025 (SBN-doc-40231)
- "Creating and populating a database": Marina Reggiani-Guzzo, 19th August 2024 (SBN-doc-37559)
- "SBND Calibration Database": Marina Reggiani-Guzzo, 2nd February 2024 (SBN-doc-34811)





## Databases

There are two databases for SBND: **development database** and **production database**. The "development database" is an intermediate stage used to validate the values that will later on be uploaded to the "production database", which is the one accessed by analyser modules and simulations. That means that, every time the database needs to be updated (whether it is a value changing, or including/removing variables) it will be implemented in the "development database" first. The change should be validated by the person requesting the change, and once confirmed that everything looks ok, the changes will be pushed to the "production database".

The current database being used in SBND is called `sbnteststand`; within it, there are approx. 10 schemas. The current schema being used for SBND calibration is `sbnd_calib_dev_new`, which currently contains 5 "folders", of 4 tables each, as is outlined below.


## Folder and table structure in the database 

Each schema contains multiple folders, grouped together by a common "folder name". When creating a new table, the following 4 tables are actually created, preceded by the "folder name": `<folder_name>_data`, `<folder_name>_iovs`, `<folder_name>_tags`, `<folder_name>_tag_iovs`. For example, for the `pds_calibration` folder name, these will be the 4 tables: `pds_calibration_data`, `pds_calibration_iovs`, `pds_calibration_tags`, `pds_calibration_tag_iovs`. So, when requesting a new table to be added to the database, 4 will actually be created connected to the common theme and name of that folder name. The folder name, e.g. "pds_calibration" is also sometimes called "the database table" for that name (even though there are 4 in total associated with this title). When an existing folder (and consequently, all 4 tables associated with it) needs to be updated with modifications, there is no need for the original one to be deleted; instead, a new "version" of the folder is added on underneath the original one. These different "versions" are tracked by some of the tables in the folder. Each "folder name", therefore, is associated with the following 4 tables:

**`<folder_name>_data`:** contains the actual values of the data and information
Variables in the table:
- **`__iov_id`**: Integer starting from 1, representing the index of each time the folder has been updated. Matches with the homonymus `iov_id` in the `pds_calibration_iovs` table. Automatically and always created.
- **`channel`**: Always the first column in this table, sometimes representing a physical value. Values are not necessarily consecutive or starting with 0, but cannot be the same number twice. Automatically and always created. 
- **`Other variables`**: These are the rest of the columns for the data in the table (see list of current databases below for examples). These can be as many as needed, of different variable types and need to be requested.
  
**`<folder_name>_iovs`:** contains information about the time and date of each update to the folder
Variables in the table:
- **`iov_id`**: See homonymous variable in the above table.
- **`begin_time`**: Upload time and date for every folder update (format: YYYY-MM-DD HH:MM:SS). Automatically and always created.
- **`active`**: Boolean variable indicating if an instance of the folder is active (flag=t) or or not (flag=f). Only the "versions" that are actcive can actually be accessed. The deactivated versions will still be present but used for out-of-date data.
  
**`<folder_name>_tags`**: contains information about each "tagged" version of the folder; analogous to cutting a tag or commiting on GitHub. Once all the updates to the folder have been finalised and the right instances of the folder have been set to "active", this version of the folder can been frozen as a tag, with a label to refer to it.
Variables in the table:
- **`tag`**: tag label chosen by the user to refer to this entry, usually vXrY (eg. v1r1, v1r2)
- **`created`**: automatic date and time of tag (format: YYYY-MM-DD HH:MM:SS)
- **`comments`**: a brief description of the content of the table or the reason for creating a new version (e.g. bug found and fixed)
  
**`<folder_name>_tag_iovs`**: contains information linking the tag variable in table_tags to the iov_id one in table_iovs
Variables in the table:
- **`tag`**: tag label chosen by the user to refer to this entry, usually vXrY (eg. v1r1, v1r2) - matches with `tag` variable in `pds_calibration_tags` table
- **`iov_id`**: the `iov_id`s that were flagged as active when the version was tagged. One row for each `iov_id` that was active during tagging.



## Current folders on the database

This section displays the list of the variables in each folder in the `sbnd_calib_dev_new` schema, on the `sbnteststand` database. In each folder case, only the variables present in the `<folder_name>_data` table are shown, as the variables in the other 3 tables are standard and do not vhange from folder to folder. In each case, the name of the variable used, its data type, a short description of what it represents and its units (if applicable) are displayed.

### tpc_yz_dqdx_correction
- **Folder description:** ???
- **Number of rows:** 48000 ???


| Variable Name | Type | Description | Unit |
| ------------- | ---- | ----------- | ---- |
| __iov_id | integer | Created automatically and NOT present in `.csv` file; tracks number of changes in table | N/A |
| channel | integer | unique ID for each voxel (bin) in increasing order from 0 to 500 cm on the y axis and then -200 to 200 cm on the z axis. TLDR, read it from left to right and from bottom to top when you are looking at the 2D YZ Map | ??? |
| tpc | text | E = East, W = West | ??? |
| plane | integer | 0 = U (Outer Induction Plane), 1 = V (Inner Induction Plane, 2 = Y (Collection Plane) | ??? |
| ybin | integer | bins in the y axis, 0–79 | ??? |
| zbin | integer | bins in the z axis, 0–99 | ??? |
| ylow | real | y-coordinate of the bottom edge of the y bin | cm |
| yhigh | real | y-coordinate of the top edge of the y bin | cm |
| zlow | real | z-coordinate of the left edge of the z bin | cm |
| zhigh | real | z-coordinate of the right edge of the z bin | cm |
| yzcorr | real | factor that the associated bin needs to have its dQ/dx corrected by. Multiply dQ/dx by this | ??? |



### tpc_elifetime
- **Folder description:** This folder contains electron lifetime data
- **Number of rows:** 1 for each merged run
    - When filling the folder, `__iov_id` should be 1000000000 + first_run_of_merged

| Variable Name | Type | Description | Unit |
| ------------- | ---- | ----------- | ---- |
| __iov_id | integer | Created automatically and NOT present in `.csv` file; tracks number of changes in table | N/A |
| channel | integer | No meaning | N/A |
| merged_run_idx | integer | index for merge runs | N/A |
| first_run_of_merged | integer | first run of the merged runs | N/A |
| last_run_of_merged | integer | last run of the merged runs | N/A |
| etau_sce_spatial_east | real | East TPC electron lifetime after spatial SCE correction | ms |
| etau_sce_spatial_east_p_1sig | real | plus one sigma error of East TPC electron lifetime after spatial SCE correction | ms |
| etau_sce_spatial_east_m_1sig | real | mimus one sigma error of East TPC electron lifetime after spatial SCE correction | ms |
| etau_sce_spatial_west | real | West TPC electron lifetime after spatial SCE correction | ms |
| etau_sce_spatial_west_p_1sig | real | plus one sigma error of	West TPC electron lifetime after spatial SCE correction | ms |
| etau_sce_spatial_west_m_1sig | real | minus one sigma error of West TPC electron lifetime after spatial SCE correction | ms |



### pds_calibration
- **Folder description:** This folder contains general information about the PDS system (reco, timing, decoding...)
- **Number of rows:** 120

| Variable Name | Type | Description | Unit |
| ------------- | ---- | ----------- | ---- |
| __iov_id | integer | Created automatically and NOT present in `.csv` file; tracks number of changes in table | N/A |
| channel | integer | PMT channels | N/A |
| breakout_box | integer | Breakout box to which the PMT is connected | N/A |
| caen_digitizer | integer | CAEN digitizer to which the PMT is connected | N/A | 
| caen_digitizer_channel | integer | CAEN digitizer channel to which the PMT is connected | N/A |
| total_transit_time | real | Total transit time | ns |
| reconstruct_channel | bool | Whether the channel is used for reconstruction | N/A |
| cosmic_timing_correction | real | Timing correction derived from cosmic muon calibration | ns |
| spe_amp | real | Mean amplitude of SPE | ADC |
| spe_amp_std | real | Std of the SPE amplitude | ADC |
| gauss_w_wc_power | real | Power parameter for Gauss noise filter | N/A | 
| gauss_wc | real | WC parameter for Gauss noise filter | GHz |
| ser_vec_0 → ser_vec_549 | real | ADC count per bin (550 in total) for the Single Electron Response (SER) pulse (More info: [DocDB 38059](https://sbn-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=38059)) | ADC |
| on_pmt | bool | Whether the channel is powered on | N/A |
| nonlinearity_pesat | real | Parameter PESat for PMT non linearity simulation | N/A |
| nonlinearity_alpha | real | Parameter alpha for PMT non linearity simulation | N/A |


### crt_feb_calibration
- **Folder description:** This folder contains CRT calibration information at a readout board level (group of 32 channels)
- **Number of rows:** 142 (140 Bern, 2 MINOS)

| Variable Name | Type | Description | Unit |
| ------------- | ---- | ----------- | ---- |
| __iov_id | integer | Created automatically and NOT present in `.csv` file; tracks number of changes in table | N/A |
| channel | integer | Hardware address of physical readout board (feb_mac5_address) | N/A |
| type | integer | 0 Bern / 1 MINOS | N/A |
| t0_timing_offset_cable_length | real | Cable delay for T0 clock reset delivery | ns |
| t0_timing_offset_calibrated | real | Calibrated 'other' delays for T0 clock reset delivery | ns |
| t1_timing_offset_cable_length | real | Cable delay for T1 clock reset delivery | ns |
| t1_timing_offset_calibrated | real | Calibrated 'other' delays for T1 clock reset delivery | ns |

Note the types of different numbering schemes are enumerated in this spreadsheet: https://docs.google.com/spreadsheets/d/1ReXP3Q2DuU-mO_vaQXZWj1h8NVdt6r13sBigYDvihXo/edit?usp=sharing

### crt_channel_calibration
- **Folder description:** This folder contains CRT calibration information at a single channel level
- **Number of rows:** 4540 (4480 Bern, 60 MINOS)

| Variable Name | Type | Description | Unit |
| ------------- | ---- | ----------- | ---- |
| __iov_id | integer | Created automatically and NOT present in `.csv` file; tracks number of changes in table | N/A |
| channel | integer | Online channel ID (100 * MAC5 + Channel #) N.B. this is different to the offline channel ID (32 * GDML ID + Channel #) | N/A |
| feb_mac5_address | integer | Hardware address of physical readout board | N/A |
| type | integer | 0 Bern / 1 MINOS | N/A |
| raw_channel_number | integer | Board readout channel 0 - 31 | N/A |
| status | integer | Channel status (good, bad, quiet etc) | N/A |
| pedestal | integer | Value of baseline in absence of signal | ADC |
| gainfactor | real | Electronics amplification amount | PE/ADC |

Note the types of different numbering schemes are enumerated in this spreadsheet: https://docs.google.com/spreadsheets/d/1ReXP3Q2DuU-mO_vaQXZWj1h8NVdt6r13sBigYDvihXo/edit?usp=sharing
The enumeration for the channel status is defined in this header file: https://github.com/SBNSoftware/sbnobj/blob/develop/sbnobj/SBND/CRT/CRTEnums.hh#L48-L54

### What happens when a variable does not exist in an older version of the database?

In a scenario where a variable has to be added to the database later on, it has been decided that this variable will assume the value of `-999` for older version, and therefore should be defined manually by the user when doing analysis. For example, imagine that the first version of the database contains the variables `version1=['field_response','sce']`, but then a few months we learn that we should also include `diffusion`, so the second version of the database will contain the variables `version2=['field_response','sce','diffusion']`. So what happens when someone wants to perform an analysis with an older version of the database? It will lack the information about `diffusion` in this simple example. There are two possible solutions for this situation:
1. Either the latest value is assumed automatically, or
2. An "error/non-physical" value (such as `-999`) is set to the variable for older versions to indicate that the variable was not measured back then.
Option (1) is not ideal because the latest value might not be valid/true for an older version of the database, so we'd be risking making automated wrong assumptions. Option (2) is the one used for the SBND calibration database, which means that the analyser should make a decision of which value to use, and make sure that the assumptions taken are valid.

# Managing the database

Please find a detailed tutorial on how to manage the database here: [How to manage your database?](sbnd_calibration_database_instructions_how_to_manage.md)














<!-- -------------------------------------------------- Commented out tables -------------------------------------- -->

[The following table has been commented out from the markdown rendering. Remove text inside square brackets followed by a colon, a space, and a pound sign  to restore it.]: #
[### tpc_channelstatus]: #
[- Folder description: This folder contains wire-channel specific variable information]: #
[- Channel number: Represents "wire channel"]: #
[- Number of rows: 11,264 (one for each wire channel)]: #
[- URL with current values in Production Database:]: #

[| Variable Name | Type | Description | Unit |]: #
[| ------------- | ---- | ----------- | ---- |]: #
[| status | integer | 0=Dead, 1=Alive, 2=Abnormal | N/A |]: #
[| eresponse_gain | real | Pre-amplifier response parameter (voltage ←→ charge) * | mV/fC |]: #
[| eresponse_timing | real | Pre-amplifier shaping time * | us |]: #
[| eresponse_k3 | real | 1st pole term in numerator * | N/A |]: #
[| eresponse_k4 | real | 2nd pole term in numerator * | N/A |]: #
[| eresponse_k5 | real | 1st pole term in denominator * | N/A |]: #
[| eresponse_k6 | real | 2nd pole term in denominator * | N/A |]: #


[\* More information on DocDB 35489 (slide 13).]: #



[The following table has been commented out from the markdown rendering. Remove text inside square brackets followed by a colon, a space, and a pound sign  to restore it.]: #
[### tpc_globalconstants]: #
[- Folder description: This folder contains non-channel specific information]: #
[- Channel number: No meaning]: #
[- Number of rows: 1]: #
[- URL with current values in Production Database:]: #

[| Variable Name | Type | Description | Unit |]: #
[| ------------- | ---- | ----------- | ---- |]: #
[| field_response | text | | |]: #
[| sce | text | | |]: #
[| e_lifetime_cosmic_etpc | real | Electron lifetime measured with muons, East TPC | ms |]: #
[| e_lifetime_cosmic_etpc_err | real | Electron lifetime error measured with muons, East TPC | ms |]: #
[| e_lifetime_cosmic_wtpc | real | Electron lifetime measured with muons, West TPC | ms |]: #
[| e_lifetime_cosmic_wtpc_err | real | Electron lifetime error measured with muons, West TPC | ms |]: #
[| e_lifetime_prm_inline | real | Electron lifetime measured with long inline purity monitor * | ms |]: #
[| e_lifetime_prm_inline_err | real | Electron lifetime error measured with long inline purity monitor * | ms |]: #
[| e_lifetime_prm_short | real | Electron lifetime measured with cryostat short internal purity monitor * | ms |]: #
[| e_lifetime_prm_short_err | real | Electron lifetime error measured with cryostat short internal purity monitors * | ms |]: #
[| e_lifetime_prm_long | real | Electron lifetime measured with cryostat long internal purity monitors * | ms |]: #
[| e_lifetime_prm_long_err | real | Electron lifetime error measured with cryostat long internal purity monitors * | ms |]: #
[| egain_i1_wtpc | real | Electronics gain measured with cosmic muons (assumes recombination value) for Induction 1 plane, West TPC | ADC/e- |]: #
[| egain_i2_wtpc | real | Electronics gain measured with cosmic muons (assumes recombination value) for Induction 2 plane, West TPC | ADC/e- |]: #
[| egain_c_wtpc | real | Electronics gain measured with cosmic muons (assumes recombination value) for Collection plane, West TPC | ADC/e- |]: #
[| egain_i1_etpc | real | Electronics gain measured with cosmic muons (assumes recombination value) for Induction 1 plane, East TPC | ADC/e- |]: #
[| egain_i2_etpc | real | Electronics gain measured with cosmic muons (assumes recombination value) for Induction 2 plane, East TPC | ACD/e- |]: #
[| egain_c_etpc | real | Electronics gain measured with cosmic muons (assumes recombination value) for Collection plane, East TPC | ADC/e- |]: #
[| diffusion_l | real | Longitudinal diffusion constant | cm2/s |]: #
[| diffusion_t | real | Transverse diffusion constant | cm2/s |]: #

[\* More information on DocDB 33432.]: #

[The following table has been commented out from the markdown rendering. Remove text inside square brackets followed by a colon, a space, and a pound sign  to restore it.]: #
[### tpc_yz_correction]: #
[- Folder description: This folder contains the non-uniformity map for the YZ plane. The map is a 2D histogram of Y=4m and Z=5m with a bin width of 5 cm on both directions. Therefore 400/5=80 bins along Y direction, and 500/5=100 bins along Z direction]: #
[- Channel number: The channel number has no physical meaning. This table is better described by the bin number/edges for each entry]: #
[- Number of rows: 2 (2 TPCs) x 80 (bins along Y) x 100 (bins along Z) = 16,000]: #
[- URL with current values in Production Database:]: #

[| Variable Name | Type | Description | Unit |]: #
[| ------------- | ---- | ----------- | ---- |]: #
[| tpc | text | W = west TPC, E = east TPC | N/A |]: #
[| ybin | integer | Bin number in Y direction, from 0 to 79 | N/A |]: #
[| zbin | integer | Bin number in Z direction, from 0 to 99 | N/A |]: #
[| ylow | real | Low-edge bin position in Y direction | cm |]: #
[| yhigh | real | High-edge bin position in Y direction | cm |]: #
[| zlow | real | Low-edge bin position in Z direction | cm |]: #
[| zhigh | real | High-edge bin position in Z direction | cm |]: #
[| scale | real | Non-uniformity scale for a point on the YZ plane | N/A |]: #

[The following table has been commented out from the markdown rendering. Remove text inside square brackets followed by a colon, a space, and a pound sign  to restore it.]: #
[### tpc_x_correction]: #
[- Folder description: This folder contains the non-uniformity map for the X direction. The map is a 1D histogram of X=4m with a bin width of 10 cm. Therefore 400/10=40 bins along X direction]: #
[- Channel number: The channel number has no physical meaning. This table is better described by the bin number/edges for each entry]: #
[- Number of rows: 2 (2 TPCs) x 40 (bins along X) = 80]: #
[- URL with current values in Production Database:]: #

[| Variable Name | Type | Description | Unit |]: #
[| ------------- | ---- | ----------- | ---- |]: #
[| tpc | text | W = west TPC, E = east TPC | N/A |]: #
[| xbin | integer | Bin number in X direction, from 0 to 79 | N/A |]: #
[| xlow | real | Low-edge bin position in X direction | cm |]: #
[| xhigh | real | High-edge bin position in X direction | cm |]: #
[| scale | real | Non-uniformity scale along X direction | N/A |]: #