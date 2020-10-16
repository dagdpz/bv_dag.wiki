Analysis pipeline for monkey fMRI data, using DICOM
===================================================

**Version 20170608**

**Requirements:**

MATLAB 64 bit

NeuroElf_v09c

BrainVoyager 2.4

D:/Sources/MATLAB/bv_umg/

ne_pipeline/ Main pipeline processing step functions

monkeypsych_mat2prt/ Location for user-specified functions for
transforming behavioral mat files to prt.

ne_prt2avg/ Location for user-specified scripts (not functions!) for
creating avg. See prt2avg /ne_prt2avg_generic.m

\_4NeuroElf/ Library of various NeuroElf-based functions

ne_era ERA related functions

roi

Analysis pipeline part 1: preprocessing, fMRI quality assessment, generating design protocol files (PRTs) and single-study design matrices (SDMs), and setting confound predictors
==================================================================================================================================================================================

Open MATLAB run function

ne_pl_process_one_session_3TUMG_part1(session_path, dicom_folder,
series_order, anat, subj, session_settings_id, proc_steps_array,
varargin)

> session_path specifies the path where all data of the particular
> session is stored, e.g. \'Z:\\MRI\\Curius\\20140204\', this folder
> should contain the "ani" or "dicom" folder with all DICOMs (zipped or
> unzipped) and all relevant behavioral data (mat files or txt files)
>
> dicom_folder specifies the name of the folder that contains all
> DICOMs. For UMG data that is the "ani" number, e.g. \'ani_0708\', for
> DPZ data that is simply "dicom".
>
> series_order specifies order of reco numbers/dicom series of the EPI
> runs that you want to process, e.g. \[7 8 9 12 13\]

anat specifies the reco number/dicom series of the in-plane anatomical
scan, e.g. 10

subj:first two letters of subject, e.g. Curius 'CU'

> session_settings_id specifies settings for the dataset that the
> particular sessions belongs to (see ne_pl_session_settings), e.g.
> \'Curius_microstim_20131129-now\', relevant settings for this part of
> the analysis: settings.fmr, settings.prt, and settings.sdm (except PPI
> settings)
>
> proc_steps_array specifies the processing steps that you want to
> execute. Set {'all'} if you want to execute all steps or set any
> combination of the following steps: {'create_fmr', 'create_prt',
> 'preprocess_fmr', 'create_sdm', 'add_MC_sdm', 'run_QA',
> 'add_outliers_sdm', 'set_confound_preds'}

varargin: variable inputs

> \'behpattern\': pattern/extension of behavioral data files, default
> '\*.mat', alternatively '\*\_timing.txt'
>
> \'PRTpattern\': pattern/extension of PRT files that should be used for
> creating SMDs
>
> \'MCparams\': specifies how MC parameters are added to the
> single-study design matrix (SDM), default 'MCparams' (raw parameters),
> alternatively 'MCzparams' (z-transformed)
>
> \'fConfPred\': number of first confound predictor for optional
> replacement of this number in SDM files with SDMpattern (see below)
>
> \'SDMpattern\': pattern/extension of SDM files where number of first
> confound predictor should be set

Example:\
ne_pl_process_one_session_3TUMG_part1(\'Z:\\MRI\\Curius\\20140204\',
\'ani_0708\',...

\[7 8 9 12 13\], 10,\'CU\', \'Curius_microstim_20131129-now\',
{\'all\'});

Note: Default parameters of varargin can be found in the code in defpar
(first column = input argument, last column = default)

Processing steps:

-   'create_fmr' creates an FMR project for each EPI run

-   'create_prt' creates a PRT for each EPI run using the function
    specified in settings.prt.beh2prt_function_handle (see
    ne_pl_session_settings)

-   'preprocess_fmr' runs preprocessing using parameters specified in
    settings.fmr_create, settings.fmr_slicetiming, settings.fmr_realign,
    and settings.fmr_filter (see ne_pl_session_settings)

-   'create_sdm': creates an SDM for each EPI run using parameters
    specified in settings.sdm

(except PPI settings, see ne_pl_session_settings)

-   'add_MC_sdm': adds either raw motion correction parameters (default)
    or z transformed motion correction parameters (set \'MCparams\' to
    \'MCzparams\') to each run's SDM, in any case both raw and z
    transformed MC parameters will be saved automatically

-   'run_QA': runs fMRI quality assessment including detection of
    outlier volumes and saving them as a mat file

-   'add_outliers_sdm': adds outlier volumes detected in quality
    assessment as confound predictors to SDMs created in steps
    'create_sdm' and 'add_MC_sdm'

-   'set_confound_preds': changes the number of the first confound
    predictor in SDMs with the file name pattern \'SDMpattern\'

2.  Manual coregistration using BrainVoyager
    ========================================

    1.  Creating VMR (anatomical 3D data set)
        -------------------------------------

-   Open BVQX New Project

-   Project type: VMR

-   Describe data: Select First Source File... select first slice of
    in-plane anatomical scan (first .dcm file in "anat" folder) enter
    correct number of slices (is not automatically detected) Click "GO"

![](media/image1.png){width="3.3854166666666665in"
height="4.197916666666667in"}

-   Contrast And Brightness: do *not* save 16 bit file (not needed)
    Click "OK" save file in "anat" folder:
    *FirstTwoLettersOfMonkey_Session*.vmr (e.g. CU_20131122.vmr)

![](media/image2.png){width="6.021527777777778in" height="3.59375in"}

-   Iso-voxel data: yes Target voxel size: 0.5 mm X 0.5 mm X 0.5 mm
    click "OK" Save file: *FirstTwoLettersOfMonkey_Session*\_ISO.vmr
    (e.g. CU_20131122_ISO.vmr)

![](media/image3.png){width="2.7472222222222222in"
height="3.0729166666666665in"}

-   Transform to standard sagittal orientation: yes save file:
    *FirstTwoLettersOfMonkey_Session*\_ISO_SAG.vmr (e.g.
    CU_20131122_ISO_SAG.vmr)

-   3D Volume Tools Full Dialog Spatial Transf To Sag... continue: yes
    X: +90 save file (overwrite previously saved file):
    *FirstTwoLettersOfMonkey_Session*\_ISO_SAG.vmr (e.g.
    CU_20131122_ISO_SAG.vmr)

![](media/image4.png){width="3.945271216097988in"
height="4.788218503937008in"}

Coregistration: in-plane anatomical scan to high-resolution anatomical scan (VMR VMR)
-------------------------------------------------------------------------------------

-   Open high-resolution T1-weighted anatomical scan from separate
    scanning session
    (*FirstTwoLettersOfMonkey_SeparateSession*\_ACPC.vmr) File VMR
    Properties... change Voxel resolution to X: 1, Y: 1, Z: 1 File Save
    as... save VMR as
    *FirstTwoLettersOfMonkey_SeparateSession*\_ACPC_1mm.vmr (Note: you
    only need to do this step once. You can use this high-resolution
    T1-weighted anatomical image with voxel resolution 1x1x1 in the VMR
    header for all future alignments.)

![](media/image5.png){width="3.621738845144357in" height="5.15625in"}

-   If not open, open in-plane iso-voxel VMR:
    *FirstTwoLettersOfMonkey_Session*\_ISO_SAG.vmr

-   3D Volume Tools Full Dialog Coregistration VMR-VMR Coregistration:
    Select VMR...\
    choose previously created high-resolution anatomical scan from
    separate scanning session that has voxel resolution 1x1x1 in the
    header of VMR properties
    (*FirstTwoLettersOfMonkey_SeparateSession*\_ACPC_1mm.vmr)

-   3D Volume Tools Full Dialog Spatial Transf click "Show secondary
    VMR"

-   3D Volume Tools Full Dialog Coregistration click "Show transformed"
    Align...\
    correct alignment manually: Coregistration Translation and Rotation
    (x, y, z)

-   3D Volume Tools Full Dialog Spatial Transf Save TRF... (e.g.
    CU_20140213_ISO_SAG-TO-CU_20130627_ACPC_1mm.trf) Transform .VMR...
    filename: *FirstTwoLettersOfMonkey_Session\_*ACPC.vmr

-   File VMR Properties... Space: Native Save file

![](media/image6.png){width="4.021738845144357in" height="5.78125in"}

-   Note: In order to minimize variability between alignments across
    sessions you can also do the manual alignment of one in-plane
    anatomical image to the high-resolution T1-weighted anatomical image
    only once and change the VMR header of the now well-aligned in-plane
    anatomical image to voxel resolution 1x1x1. Then save this VMR as
    *FirstTwoLettersOfMonkey_Session\_*ACPC_1mm.vmr (similar to the
    high-resolution T1-weighted anatomical image, see the very first
    step of this section) and align in-plane anatomical images of future
    sessions to this one well-aligned in-plane anatomical image with
    voxel resolution 1x1x1 in the VMR header using the automatic
    alignment (3D Volume Tools Coregistration VMR-VMR coregistration
    Align... Go)

![](media/image7.png){width="4.291036745406824in"
height="5.354166666666667in"}

Coregistration: functional image to in-plane anatomical scan (FMR VMR)
----------------------------------------------------------------------

-   If not open, open in-plane anatomical scan aligned with
    high-resolution anatomical scan:
    *FirstTwoLettersOfMonkey_Session*\_ACPC.vmr (anat folder)

-   3D Volume Tools Full Dialog Coregistration FMR-VMR Coregistration:
    Select FMR... select preprocessed fmr file from first run (e.g.
    run01 CU_20131122_run01_SCCAI2_3DMCTS_SD3DSS2.00mm_THPGLMF2c.fmr)

-   FMRVMR: Align... Run IA (initial alignment) Scale FOV: 128 X 128 X
    128 (original number divided by 2 because of using 0.5mm iso-voxels)
    align manually (do *not* use any rotations because both images were
    acquired in-plane)

-   3D Volume Tools Full Dialog Spatial Transf Save TRF... save to
    run01: use filename of IA but put FA

Create volume time courses (VTCs)
=================================

-   Open MATLAB run function

ne_pl_create_vtcs_bv(pathname,isjavascript,anat_special,fmr_pattern,IsHuman,InTal)

> pathname specifies the path where all data of the particular session
> is stored, e.g. \'Z:\\MRI\\Curius\\20140204\'
>
> isjavascript specifies whether the BVQX version that is used supports
> use of javascript in a logical manner (1 = yes, 0 = no), set to 1 for
> BVQX versions from 2.X
>
> anat_special is specified if a particular high-resolution anatomical
> scan should be used, e.g.
> \'Z:\\MRI\\Curius\\CU_20130627_ACPC_1mm.vmr\' (default :
> '\*\_ACPC.vmr'). If left empty, the function will use the VMR file
> with the ending "ACPC.vmr" in the session's "anat" folder. Any VMR
> file used here must have a voxel size of 1mm x 1mm x 1mm in the header
> (see below)
>
> fmr_pattern specifies the common name of the FMRs used to create the
> VTCs, e.g. \'\*\_tf.fmr\'
>
> IsHuman specifies whether dataset contains human data in a logical
> manner (1 = yes, 0 = no), default: 0
>
> InTal specifies whether data is in Talairach space in a logical manner
> (1 = yes, 0 = no), default: 0
>
> Example:
>
> ne_pl_create_vtcs_bv(\'Z:\\MRI\\Curius\\20140204\',1,\'Z:\\MRI\\Curius\\CU_20130627_ACPC_1mm.vmr\',\'\*\_tf.fmr\')

-   if you want to create VTCs for multiple sessions, run function in a
    batch manner, e.g.

> ne_pl_create_vtcs_bv(\'Z:\\MRI\\Curius\\20140204\',1,\'Z:\\MRI\\Curius\\CU_20130627_ACPC_1mm.vmr\',\'\*\_tf.fmr\')
>
> ne_pl_create_vtcs_bv(\'Z:\\MRI\\Curius\\20140213\',1,\'Z:\\MRI\\Curius\\CU_20130627_ACPC_1mm.vmr\',\'\*\_tf.fmr\')

-   Open BVQX Scripts Edit and run scripts Load script:
    \_\_SimianCreateVTCmultisession.js Copy complete MATLAB output from
    "// SET SESSION-SPECIFIC PARAMETERS" to "// END SET SESSION-SPECIFIC
    PARAMETERS" and paste to BVQX script Save script Run script

![](media/image8.png){width="5.5in" height="3.915224190726159in"}

-   Change the voxel size in the header of the high-resolution
    anatomical image file:\
    Open high-resolution anatomical image file in BV File VMR
    Properties... Change Voxel resolution to 1/1/1 Close VMR Properties
    window Save VMR file

![](media/image9.png){width="4.686701662292213in" height="4.125in"}

Analysis pipeline part 2: VTC filtering and creating a multi-study design matrix (MDM), an event-related average (AVG), and a General Linear Model (GLM) for *each single session*
==================================================================================================================================================================================

Open MATLAB run function

ne_pl_process_one_session_3TUMG_part2(session_path, subj,
session_settings_id, proc_steps_array, varargin)

> session_path specifies the path where all data of the particular
> session is stored, e.g. \'Z:\\MRI\\Curius\\20140204\'

subj:first two letters of subject, e.g. Curius 'CU'

> session_settings_id specifies settings for the dataset that the
> particular sessions belongs to (see ne_pl_session_settings), e.g.
> \'Curius_microstim_20131129-now\'
>
> proc_steps_array specifies the processing steps that you want to
> execute. Set {'all'} if you want to execute all steps (except PPI) or
> set any combination of the following steps: {'create_vtc',
> 'filter_vtc', 'create_ppi_sdms', 'create_mdm', 'create_avg',
> 'exclude_outliers_avg', 'create_glm'}

varargin: variable inputs

> \'vmr_pattern\' : pattern/extension of VMR file (anatomical image)
> used to create VTCs
>
> \'fmr_pattern\' : pattern/extension of FMR files (functional images)
> used to create VTCs
>
> \'vtc_pattern\' : pattern/extension of VTC files used to create AVG
> and MDM
>
> \'sdm_pattern\' : pattern/extension of SDM files used to create MDM
>
> \'prt_pattern\' : pattern/extension of PRT files used to create AVG
>
> \'prt2avg_script\' script you want to use for creating the AVG file,
> default 'ne_prt2avg_generic', see
> Dropbox\\DAG\\Sources\\bv_umg\\ne_prt2avg for alternative options
>
> \'mdm_prefix\' : prefix of the generated MDM file's name
>
> \'mdm_pattern\' : pattern/extension of MDM file used to compute GLM
>
> \'MCparams\': only relevant for PPI analysis (see chapter 5.)

Example:

ne_pl_process_one_session_3TUMG_part2(\'D:\\MRI\\Curius\\20140917_test2\',
\'CU\',... \'Curius_microstim_20131129-now\',{\'filter_vtc\',
\'create_mdm\', \'create_avg\', \'create_glm\'},...

\'sdm_pattern\', \'\*task\*MCparams.sdm\',...

\'prt2avg_script\',\'ne_prt2avg_fixation_memory_microstim\');

Note: Default parameters of varargin can be found in the code in defpar
(first column = input argument, last column = default)

Processing steps:

-   'create_vtc' creates VTCs for each EPI run (does not work for monkey
    data!)

-   'filter_vtc' filters each VTC using parameters specified in
    settings.vtc_filter (see ne_pl_session_settings)

-   'create_ppi_sdms': only relevant for PPI analysis (see chapter 5.)

-   'create_mdm': creates an MDM containing a list of VTCs of type
    \'vtc_pattern\' and a list of SDMs of type \'sdm_pattern\', the
    generated MDM file name will carry \'mdm_prefix\'

-   'create_avg': creates an AVG file based on VTCs of type
    \'vtc_pattern\' and PRTs of type \'prt_pattern\' using the script
    specified as \'prt2avg_script\'

-   'exclude_outliers_avg': excludes outlier volumes detected in fMRI
    quality assessment of analysis pipeline part 1 from AVG

-   'create_glm': computes the GLM based on the parameters specified in
    settings.mdm (see ne_pl_session_settings)

Manual computation of GLM using BVQX:

Open high-resolution anatomical scan Analysis General Linear Model:
Multi Study ... Load MDM... Select MDM file for particular session
Options... Enable mask Select individual mask for your monkey
optionally: rename created GLM file

![](media/image10.png){width="6.767951662292213in" height="2.71875in"}

Psychophysiological interaction analysis (PPI)
==============================================

Open MATLAB run function

ne_pl_process_one_session_3TUMG_part2(session_path, subj,
session_settings_id, proc_steps_array, varargin)

> session_path specifies the path where all data of the particular
> session is stored, e.g. \'Z:\\MRI\\Curius\\20140204\'
>
> subj:first two letters of subject, e.g. Curius 'CU'
>
> session_settings_id specifies settings for the dataset that the
> particular sessions belongs to (see ne_pl_session_settings), e.g.
> \'Curius_microstim_20131129-now\' relevant settings for PPI:

-   settings.sdm.ppicond: cell array of task conditions/contrasts to
    interact region-of-interest time course with; if left empty or not
    specified, PPI will be skipped

-   settings.sdm.ppivoi: VOI object containing (at least) volume of
    interest whose time course will be added as a GLM regressor and
    interact with task conditions

-   settings.sdm.ppivoiidx: index of volume of interest in VOI object
    (important if VOI object contains more than one VOI)

> proc_steps_array : relevant steps for PPI are {'create_ppi_sdms',
> 'create_mdm', 'create_glm'}

varargin: relevant variable inputs for PPI

> \'vtc_pattern\' : pattern/extension of VTC files where
> region-of-interest time course will be extracted from
>
> \'sdm_pattern\' : pattern/extension of PPI SDM files used to create
> PPI MDM (important if there are other SDMs in session_path)
>
> \'prt_pattern\' : pattern/extension of PRT files used to create PPI
> SDMs
>
> \'mdm_prefix\' : prefix of the generated PPI MDM file's name
>
> \'MCparams\': specifies how MC parameters are added to the PPI SDMs,
> default 'MCparams' (raw parameters), alternatively 'MCzparams'
> (z-transformed)

Processing steps:

-   'create_ppi_sdms':

    -   extracts and z transforms VOI time course (VOI time course comes
        from VTCs of type \'vtc_pattern\')

    -   adds z transformed VOI time course and interactions between each
        task condition specified in settings.sdm.ppicond and VOI time
        course as regressors to each SDM (task conditions come from PRTs
        of type \'prt_pattern\')

    -   saves PPI SDMs that carry 'task_ppi' and the VOI name in the
        file name

    -   adds MC parameters specified in \'MCparams\' to PPI SDMs and
        saves resulting PPI SDMs

-   'create_mdm': creates an MDM containing a list of VTCs of type
    \'vtc_pattern\' and a list of SDMs of type \'sdm_pattern\'(should
    correspond to PPI SDM file names), the generated PPI MDM file name
    will carry \'mdm_prefix\'

-   'create_glm': computes the PPI GLM based on the parameters specified
    in settings.mdm (see ne_pl_session_settings), the resulting GLM file
    name will carry '\_ppi' and the VOI name

Note: Currently, the deconvolution of the VOI time course is not
implemented!

Example:

settings.sdm.ppicond = {\'fixation\',\'fixation microstim\', \'memory
right\',\'memory right microstim\', \'memory left\', \'memory left
microstim\'}

settings.sdm.ppivoi =
\'D:\\MRI\\Curius\\combined\\microstim_20140409-20140528_5\_3_100uA\\microstim_20140122-20140226_5\_3_250uA_nobaseline_TAL_SfN2014.voi\';

settings.sdm.ppivoiidx = 1; % right dorsal pulvinar

ne_pl_process_one_session_3TUMG_part2(\'D:\\MRI\\Curius\\20140226_ppi\',
\'CU\',

\'Curius_microstim_20131129-now\',...

{\'create_ppi_sdms\', \'create_mdm\', \'create_glm\'},...

\'vtc_pattern\', \'\*\_3-3-3.vtc\',...

\'sdm_pattern\' \'\*\_task_ppi\*\_MC\*.sdm\',...

\'mdm_prefix\', \'ppi_session\_\');

6.  Create multi-study design matrix (MDM), event-related average (AVG), and General Linear Model (GLM) of *multiple sessions*
    ==========================================================================================================================

    1.  Create multi-study design matrix (MDM) of multiple sessions
        -----------------------------------------------------------

Open MATLAB run function:

ne_pl_create_mdm_multisession(basedir,session_list,mdm_path,mdm_name,

varargin)

> basedir: specifies path where data of all sessions that you want to
> combine are stored, e.g. 'D:\\MRI\\Curius'
>
> session_list: list of sessions that you want to combine, e.g.
> {'20140122' '20140124' '20140129'}
>
> mdm_path: path where resulting combined MDM file is stored, e.g.
> 'D:\\MRI\\Curius\\combined\\microstim_20140122-20140129'
>
> mdm_name: name of resulting combined MDM file, e.g.
> 'CU_20140122-20140129_combined'
>
> varargin: variable inputs
>
> \'vtc_pattern\' : pattern/extension of VTC files, default '\*.vtc',
> alternatively any other pattern of file naming
>
> \'sdm_pattern\' : pattern/extension of SDM files, default
> '\*task\_\*\_\*.sdm', alternatively any other pattern of file naming

Example:\
ne_pl_create_mdm_multisession(\'D:\\MRI\\Curius\',...

> {\'20140122\' \'20140124\' \'20140129\'},...
>
> \'D:\\MRI\\Curius\\combined\\microstim_20140122-20140129\',
> \'combined\')

Create event-related average (AVG) of multiple sessions
-------------------------------------------------------

Open MATLAB run function:

ne_pl_create_avg_multisession(basedir,session_list,avg_path,avg_add_name,prt2avg_script,varargin)

> basedir specifies path where data of all sessions that you want to
> combine are stored, e.g. 'D:\\MRI\\Curius'
>
> session_list: list of sessions that you want to combine, e.g.
> {'20140122' '20140124' '20140129'}
>
> avg_path: path where resulting combined AVG file is stored, e.g.
> 'D:\\MRI\\Curius\\combined\\microstim_20140122-20140129'
>
> avg_add_name: custom string that is added to AVG filename as prefix,
> current filename is name of the script used to create AVG (e.g.
> 'ne_prt2avg_fixation_memory_microstim', see specific prt2avg_script),
> default '*empty*'
>
> \'prt2avg_script\' specifies which script you want to use for creating
> the AVG file, default 'ne_prt2avg_generic', see
> Dropbox\\DAG\\Sources\\bv_umg\\ne_prt2avg for alternative options

varargin: variable inputs

> \'vtc_pattern\' : pattern/extension of VTC files, default '\*.vtc',
> alternatively any other pattern of file naming
>
> \'prt_pattern\' : pattern/extension of PRT files, default '\*.prt',
> alternatively any other pattern of file naming

Example:

ne_pl_create_avg_multisession(\'D:\\MRI\\Curius\',...

> {\'20140122\' \'20140124\' \'20140129\'},...
>
> \'D:\\MRI\\Curius\\combined\\microstim_20140122-20140129\',...
>
> \'combined\_\',...
>
> \'ne_prt2avg_fixation_memory_microstim\');

Create General Linear Model (GLM) of multiple sessions
------------------------------------------------------

Open MATLAB run function:

ne_pl_createMultiStudyGLM(glm_path, glm_name, session_settings_id,
mdm_file)

> glm_path specifies path where GLM file should be saved, e.g.
> \'D:\\MRI\\Curius\\combined\\microstim_rest_20140409-20140521_5\_3_100uA\'

glm_name specifies the basis name of the resulting GLM file, e.g.

> 'combined_spkern_3-3-3'. Note that certain characters representing
> certain settings are added to this basis file name automatically.
>
> session_settings_id specifies settings for the dataset (see
> ne_pl_session_settings), e.g. \'Curius_microstim_20131129-now\'
>
> mdm_file specifies the path where the dataset's MDM file is stored,
> e.g.
> 'D:\\MRI\\Curius\\combined\\microstim_rest_20140409-20140521_5\_3_100uA\\combined_spkern_3-3-3.mdm'

Example:

ne_pl_createMultiStudyGLM(\'D:\\MRI\\Curius\\combined\\microstim_20140409-

20140528_5\_3_100uA\',...

> \'combined_spkern_3-3-3\',...
>
> \'Curius_microstim_20131129-now\',...
>
> \'D:\\MRI\\Curius\\combined\\microstim_20140409-20140528_5\_3_100uA\\combined_spkern_3-3-3.mdm\')

Manual GLM computation using BVQX:

![](media/image11.png){width="5.4375in"
height="2.8027777777777776in"}Open high-resolution anatomical scan
Analysis General Linear Model: Multi Study ... Load MDM... Select MDM
file for combination of session Options... Enable mask Select individual
mask for your monkey optionally: rename GLM file that will be created
Click 'GO' (note that creating the GLM may take some time)

7.  Select ROIs and export time course data
    =======================================

    1.  BrainVoyager
        ------------

-   Open BVQX Open high-resolution anatomical scan Analysis Overlay
    General Linear Model... Load .GLM... select GLM created in step 5/6

-   Set contrasts by clicking on predictor numbers Click 'OK'

![](media/image12.png){width="4.785416666666666in" height="3.46875in"}

-   3D Volume Tools Full Dialog Coregistration Mode: Single VMR (to
    display anatomical with and without GLM)

-   3D Volume Tools Full Dialog 3D Coords Options: Range (set size of
    selected VOIs, e.g. range of 7 limits the size of a selected VOI to
    7 voxels X 7 voxels X 7 voxels)

-   Analysis Region-of-Interest analysis... to open Volume-Of-Interest
    Analysis window

-   Select ROI with cursor right click Show ROI Time Course right click
    on time course to show menu Define VOI...

-   Define all VOIs and save VOI file

![](media/image13.png){width="6.5in" height="5.145138888888889in"}

-   Select ROI from VOI list right click Show ROI Time Course click on
    time course to show options menu Event-related averaging: Browse...
    Select AVG file created in step 5/6\
    check Enable

![](media/image14.png){width="5.614583333333333in"
height="4.743055555555555in"}

-   Right click on Event-Related Averaging Plot Show Options dialog...
    Plot Options: Save Data... Save time course as .dat file:
    *FirstTwoLettersOfMonkey_area_hemisphere.*dat (e.g. CU_LIPd_r.dat)

![](media/image15.png){width="6.5in" height="2.4756944444444446in"}

NeuroElf
--------

-   Select VOIs using BrainVoyager (see chapter 7.1.)

-   Open MATLAB run function

\[era\] = ne_era_mdm(voipath,avgpath,mdmpath,era_settings_id,varargin)

> voipath specifies path where VOI file containing VOI definitions
> coming from BVQX is stored
>
> avgpath specifies path where dataset's AVG file is stored
>
> mdmpath specifies the path where the dataset's MDM file is stored
>
> era_settings_id refers to the case used in ne_era_settings.m that
> contains specific settings for a particular dataset
>
> varargin: variable inputs
>
> \'ra_bins_sec\': vector with data points of time course (in seconds,
> according to the event-related average's time axis) that you want to
> average across to get mean response amplitudes. Will be overwritten by
> settings.ra_bins_sec as specified in ne_era_settings
>
> \'tc_interpolate\': resulting resolution of time course in
> milliseconds after interpolation. If set to 0, time course will be
> interpolated to the minimum (1000s) that is necessary to match time
> course resolution with AVG resolution
>
> \'datatrans\': type of transformation that should be applied to time
> course data before event-related averaging (default: 'raw', 'z',
> 'psc'). NOTE: Currently, only use of raw data (default) makes sense
>
> \'avg_BaseDirectory_replacement\': for replacing Base Directory
> specified in AVG, cell array like {'*oldBaseDir*' '*newBaseDir*'}

Output: era is a structure containing all event-related average data

avg: AVG object

TR: TR

RA: response amplitudes for each VOI and condition, for each trial and
averaged across trials

> raw: raw time courses during the period of interest specified as
> settings.ra_bins_sec for each VOI and condition
>
> psc: single-trial time courses during the period of interest specified
> as settings.ra_bins_sec in percent signal change relative to baseline
> specified in AVG
>
> peri_run: time courses during the period of interest specified as
> settings.ra_bins_sec in percent signal change relative to baseline
> specified in AVG averaged across trials for each run/VTC separately;
> VOI x run/VTC x condition structure
>
> mean: mean time courses averaged across runs/VTCs; VOI x time point x
> condition matrix
>
> se: standard errors of mean
>
> n_trials: number of trials per condition; VOI x condition matrix
>
> params: settings of varargin
>
> timeaxis: timeaxis after interpolation

NOTE: Program has not been tested yet with AVG resolution of data points
in 'Volumes'

8.  Surface reconstruction
    ======================

9.  Volume Maps (VMPs) and Surface Maps (SMPs)
    ==========================================

    1.  Create VMPs
        -----------

-   Open BVQX Open high-resolution anatomical scan Analysis Overlay
    General Linear Model... Load .GLM... select GLM

-   Set contrasts by clicking on predictor numbers Click 'OK'

![](media/image12.png){width="4.052515310586177in" height="2.9375in"}

-   Analysis Overlay Volume Maps ... rename map, set options: Statistics
    Use FDR ...\
    Save .VMP

-   In order to overlay different maps together, click Add .VPM...
    select VMP you want to add Advanced: Multiple selections

-   Always check if you use FDR (Statistics tab)

![](media/image16.png){width="4.1719192913385825in" height="2.59375in"}

Create SMPs
-----------

-   Open BVQX Open high-resolution anatomical scan Analysis Overlay
    Volume Maps... select VMP that you want to convert into a surface
    map (SMP)

-   Meshes Load Mesh ... select surface reconstructed in step 8

-   Meshes Surface Maps... Create .SMP set options: Statistics Use FDR
    (for each part of the map separately), Advanced Multiple selections
    Save .SMP

![](media/image17.png){width="6.080710848643919in"
height="4.25844706911636in"}

Create probability maps
-----------------------

-   Open BVQX Open anatomical image that was used to create VOIs
    Analysis Region-of-Interest Analysis Load... select VOI file with
    VOIs

-   If necessary, rename VOIs in such a way that the prefix defines
    subject/session

-   VOI Functions Probability maps: Create... Select VOI(s) Map
    resolution: 1x1x1 click GO

![](media/image18.png){width="6.5in" height="5.910416666666666in"}

-   To change VMP orientation from radiological/neurological to
    neurological/radiological view: Analysis Region-of-Interest Analysis
    Options... VOI Functions Flip left/right: click Flip X Axis (flips
    orientation of VOIs) Probability maps: Create... Select VOI(s) Map
    resolution: 1x1x1 click GO

![](media/image19.png){width="3.4166666666666665in"
height="1.9302701224846894in"}

-   To edit map: Analysis Overlay volume maps...

![](media/image20.png){width="3.9479166666666665in"
height="2.4380129046369206in"}

Display VOIs as Surface Map
---------------------------

-   Open BVQX Open high-resolution anatomical scan Analysis
    Region-of-Interest Analysis Load... select VOI file with VOIs
    Options... Access Options: Subj-VOI naming convention

![](media/image21.png){width="7.251235783027122in"
height="3.7604166666666665in"}

-   VOI Functions Probability maps: Create... Select VOIs you want to
    display Map resolution: 1x1x1 click GO

-   Analysis Overlay Volume Maps... each VOI is now shown as a single
    map

![](media/image22.png){width="2.004514435695538in" height="3.15625in"}
![](media/image23.png){width="3.1328805774278217in"
height="3.1548272090988627in"}

-   set all options like using normal VMPs Save .VMP...

-   you can now also create an SMP based on this VMP displaying all VOIs
    on the surface reconstruction (see 9.2.)

![](media/image24.png){width="6.5in" height="2.7319444444444443in"}

Display VMP on any other anatomical image
-----------------------------------------

-   Open BVQX Open anatomical image that was used to create VMP 3D
    Volume Tools: Coregistration VMR-VMR coregistration: select VMR you
    want to display VMP on Spatial Transf: Show secondary VMR,
    Coregistration: Show transformed Spatial Transf Load .TRF: select
    TRF that transforms one anatomical image into the other

-   Analysis Overlay Volume Maps... Load VMP: select VMP that you want
    to display

-   3D Volume Tools: Spatial Transf Transform .VMP Select correct
    Transformation direction (depends on direction of loaded TRF) check
    target folder and change resulting VMP's file name click GO

![](media/image25.png){width="6.237064741907262in"
height="5.666666666666667in"}

![](media/image26.png){width="2.7083333333333335in"
height="2.936330927384077in"}

Create montage image
--------------------

-   Open MATLAB open NeuroElf GUI File Open anatomical image, then open
    map that you want to display in the montage image

-   Visualization Create montage images find your configurations Create
    montage...

![](media/image27.png){width="6.5in" height="4.878472222222222in"}

![](media/image28.jpeg){width="3.9290409011373577in"
height="1.9166666666666667in"}

10. Extract GLM data
    ================

    1.  Extract beta values
        -------------------

-   Open BVQX Open high-resolution anatomical scan Analysis
    Region-of-Interest Analysis Load... select VOI file with VOIs
    Options... Access Options:

    -   Subj-VOI naming convention

    -   Design matrix file: Browse... select MDM file

-   VOI GLM: check "Beta weights" and "Beta statistics" to extract beta
    values, standard errors, t values, and p values for all predictors
    File Output... Save VGD file

![](media/image29.png){width="3.9639523184601924in"
height="2.247086614173228in"}

Extract data, model, and residuals
----------------------------------

-   Open BVQX Open high-resolution anatomical scan Analysis
    Region-of-Interest Analysis Load... select VOI file with VOIs
    Options... Access Options:

    -   Subj-VOI naming convention

    -   Design matrix file: Browse... select MDM file

-   VOI GLM: select VOI from VOI list click VOI GLM

![](media/image30.png){width="5.104166666666667in"
height="2.886908355205599in"}

-   ROI GLM Specifications: General click Fit GLM

![](media/image31.png){width="3.8645833333333335in"
height="3.5009569116360453in"}

-   Click on GLM -- Data, Model and Residuals Plot Options: Save Data...

![](media/image32.png){width="3.2240693350831147in"
height="1.861761811023622in"}

![](media/image33.png){width="3.5833333333333335in"
height="2.520277777777778in"}

![](media/image34.png){width="2.86288167104112in"
height="4.135416666666667in"}

11. Plots (to be revised)
    =====================

    1.  Plot time courses and response amplitudes for single areas using data extracted from BVQX
        -----------------------------------------------------------------------------------------

-   Open MATLAB open ne_era_settings.m and set options

-   run function

> ne_plot_era_onefile_avg(fname,era_settings_id,avg_path,varargin)
>
> fname specifies the path/name of the .dat file (see step 7)
>
> era_settings_id refers to the case used in ne_era_settings.m that
> contains settings specific for a particular dataset
>
> avg_path specifies the path/name of the AVG file created in step 5/6
> (a few plotting settings will be extracted from this AVG file)
>
> varargin: variable inputs
>
> \'plot_graphics\' determines which kind of plot(s) you want to plot,
> \'tc\' to plot time courses, \'bars\' to make barplots of response
> amplitudes averaged across the data points specified in
> ne_era_settings, \'both\' to plot both plots
>
> \'save_figure\' determines the format of the saved figure, \'.png\',
> \'.pdf\', \'.ai\', or \'.eps\', if left empty, figure will not be
> saved
>
> Example:
>
> ne_plot_era_onefile_avg(\'D:\\MRI\\Curius\\combined\\microstim_20140122-20140226_5\_3\\CU_pulv_r.dat\',\'Curius_microstim_20131129-now\',...
>
> \'D:\\MRI\\Curius\\combined\\microstim_20140122-20140226_5\_3\\combined_spkern_3-3-3_ne_prt2avg_fixation_memory_microstim.avg\',...
>
> \'plot_graphics\', \'both\',...
>
> \'save_figure\', \'.ai\')

![](media/image35.png){width="3.236114391951006in"
height="2.4270833333333335in"}![](media/image36.png){width="3.232638888888889in"
height="2.4244772528433947in"}

-   if you want to plot the difference(s) between certain conditions,
    use the settings.plot_diff option in ne_era_settings which is a cell
    array containing the pairs of differences (if left empty, the
    function will plot normal time courses of all conditions), e.g.
    settings.plot_diff = \[{2 1}; {4 3}; {6 5}\] will calculate and plot
    the following differences: condition 2 -- condition 1, condition 4
    -- condition 3, condition 6 -- condition 5

-   barplots will not be affected by settings.plot_diff

-   always plot difference curves separately (\'plot_graphics\',\'tc\')

-   if you want to plot asterisks where the difference between two
    conditions is statistically significant (p \<= 0.05), set
    settings.plot_asterisk to 1 in ne_era_settings

-   set period of interest for which you want to plot asterisks in
    settings.plot_asterisk_period in ne_era_settings

-   Example:

> ne_plot_era_onefile_avg(\'D:\\MRI\\Curius\\combined\\microstim_20140122-20140226_5\_3\\CU_FEF_r.dat\',...\
> \'Curius_microstim_20131129-now\',...
>
> \'D:\\MRI\\Curius\\combined\\microstim_20140122-20140226_5\_3\\combined_spkern_3-3-3_ne_prt2avg_fixation_memory_microstim.avg\',...\
> \'plot_graphics\', \'tc\',...\
> \'save_figure\', \'.png\')

![](media/image37.png){width="4.28125in" height="3.2109383202099737in"}

Plot time courses and response amplitudes for single ROIs using NeuroElf (incomplete description)
-------------------------------------------------------------------------------------------------

-   Open MATLAB run function

> \[era, anova, settings, compare\] =
> ne_plot_era(voipath,avgpath,mdmpath,era_settings_id,save_figure,varargin)

Summary plot with response amplitudes for all ROIs **(TO BE REVISED!)**
-----------------------------------------------------------------------

-   Open MATLAB open ne_roi_summary_settings.m and set options

-   Run function

> ne_plot_roi_summary(path, avg_path, hem, format)
>
> path determines the directory where all time course data (.dat files)
> are stored
>
> avg_path specifies the path/name of the AVG file created in step 5/6
> (a few plotting settings will be extracted from this AVG file)
>
> hem specifies the hemisphere you want to look at, \'r\' = right
> hemisphere, \'l\' = left hemisphere. Information is taken from .dat
> files\' names: \'\_r\' in file name indicates right hemisphere,
> \'\_l\' in file name indicates left hemisphere (see step 7)
>
> format specifies the data format in which you want to save the figure,
> use \'.pdf\', \'.png\', \'.ai\', or \'.eps\'.
>
> Example:
>
> ne_plot_roi_summary(\'D:\\MRI\\Curius\\combined\\microstim_20140122-20140226_5\_3\',
> \...\
> \'D:\\MRI\\Curius\\combined\\microstim_20140122-20140226_5\_3\\combined_spkern_3-3-3_ne_prt2avg_fixation_memory_microstim.avg\',
> \...\
> \'r\', \...\
> \'.pdf\')

![](media/image38.png){width="3.21in"
height="2.41in"}![](media/image39.png){width="3.21in" height="2.41in"}

settings.plot_continous = 1 settings.plot_continous = 0

-   if you want to plot the difference(s) between certain conditions,
    use the settings.plot_diff option in ne_roi_summary_settings which
    is a cell array containing the pairs of differences (if left empty,
    the function will plot normal time courses of all conditions) (see
    8.1.)

![](media/image40.png){width="3.18in"
height="2.39in"}![](media/image41.png){width="3.21in" height="2.41in"}

settings.plot_continous = 1 settings.plot_continous = 0

Plot GLM beta values
--------------------

-   Open MATLAB open ne_betastat_settings.m and set options

-   Run function

ne_plot_betastat(fname, avg_path, format)

> fname is a character string specifying the VGD file that contains the
> beta values and statistics.
>
> avg_path is a character string that specifies the AVG file containing
> relevant conditions and color coding.
>
> format is a character string specifying the format in which you want
> to save the plot. Current options are \'.png\', \'.ai\', \'.pdf\',
> \'.eps\'. If left empty, the plot will not be saved.
>
> Example:
>
> \[betas, stderr, tvalue, pvalue\] =
> ne_plot_betastat(\'D:\\MRI\\Curius\\combined\\microstim_20140409-20140417_5\_3_100uA\\microstim_20140409-20140417_5\_3_100uA.vgd\',
> \...
>
> \'D:\\MRI\\Curius\\combined\\microstim_20140409-20140417_5\_3_100uA\\combined_spkern_3-3-3_ne_prt2avg_fixation_memory_microstim.avg\',
> \...
>
> \'.png\');

-   Output: NrOfPredictors X NrOfVOIs matrices with beta values,
    standard errors, t values, and p values, respectively

![](media/image42.png){width="4.347222222222222in"
height="3.2604166666666665in"}

Reconstruction of T2-weighted images
====================================

-   Open BVQX New Project in Create Project window select Project type
    Anatomical 3D data set (VMR), then Select First Source File..., then
    type in correct Number of slices (equal to number dicom files
    belonging to that image) Click GO

![](media/image43.png){width="2.964931102362205in" height="3.78125in"}

-   Contrast And Brightness window: adjust Contrast and Brightness as
    you want, Options: disable Save 16 bit file (V16) (will not be used)
    Click OK Save VMR as *FirstTwoLettersOfMonkey_Session*.vmr

![](media/image44.png){width="3.4269805336832895in" height="3.25in"}

-   Iso-voxel data: yes Target voxel size: 0.25 mm X 0.25 mm X 0.25 mm
    disable "Apply same transformation" (V16 data set) click "OK" Save
    file: F*irstTwoLettersOfMonkey_Session*\_ISO.vmr (e.g.
    CU_20131122_ISO.vmr)

![](media/image45.png){width="2.84375in" height="3.1856211723534558in"}

-   Transform to standard sagittal orientation: yes save file:
    *FirstTwoLettersOfMonkey_Session*\_ISO_SAG.vmr (e.g.
    CU_20131122_ISO_SAG.vmr)

-   3D Volume Tools Full Dialog Spatial Transf To Sag... continue: yes
    X: +90 save file (overwrite previously saved file):
    *FirstTwoLettersOfMonkey_Session*\_ISO_SAG.vmr (e.g.
    CU_20131122_ISO_SAG.vmr)

> ![](media/image46.png){width="4.25in" height="5.207204724409449in"}

Reconstruction of T1-weighted whole-brain images
================================================

-   Open BVQX New Project in Create Project window select Project type
    Anatomical 3D data set (VMR), then Select First Source File..., then
    type in correct Number of slices (equal to number dicom files
    belonging to that image) Click GO

![](media/image47.png){width="2.9791666666666665in"
height="3.841557305336833in"}

-   Contrast And Brightness window: adjust Contrast and Brightness as
    you want, Options: disable Save 16 bit file (V16) (will not be used)
    Click OK Save VMR as *FirstTwoLettersOfMonkey_Session*.vmr

![](media/image48.png){width="3.59375in" height="3.392701224846894in"}

-   Iso-voxel data: no (Source voxel size already 0.5 mm X 0.5 mm X
    0.5 mm)

-   Transform to standard sagittal orientation: yes save file:
    *FirstTwoLettersOfMonkey_Session*\_ SAG.vmr (e.g.
    CU_20131122_ISO_SAG.vmr)

-   3D Volume Tools Full Dialog Spatial Transf To Sag... continue: yes
    X: +90 save file (overwrite previously saved file):
    *FirstTwoLettersOfMonkey_Session*\_SAG.vmr (e.g.
    CU_20131122_SAG.vmr)

![](media/image49.png){width="4.34375in" height="5.796903980752406in"}

Reconstruction of electrode position (microstimulation)
=======================================================

-   Open BVQX open T2-weighted image of electrode (chamber angle), e.g.
    *FirstTwoLettersOfMonkey_Session*\_ISO_SAG.vmr

-   3D Volume Tools Full Dialog Coregistration VMR-VMR Coregistration:
    Select VMR...\
    choose previously created high-resolution T2-weighted chamber angle
    image (e.g.
    *FirstTwoLettersOfMonkey_SeparateSession*\_chamber_alignment_T2_corrForTAL.vmr)

-   3D Volume Tools Full Dialog Spatial Transf click "Show secondary
    VMR"

-   3D Volume Tools Full Dialog Coregistration click "Show transformed"

-   Align images manually: Coregistration Translation and Rotation (x,
    y, z)\
    Note: It may be easier if you load the TRF (3D Volume Tools Spatial
    Transf Load .TRF...) obtained from the same coregistration procedure
    of a previous session and starting coregistration of the current
    session from there

-   3D Volume Tools Spatial Transf Save .TRF...(e.g.
    *FirstTwoLettersOfMonkey_Session*\_ ISO_SAG_TO\_
    *FirstTwoLettersOfMonkey_SeparateSession*\_chamber_alignment_T2_corrForTAL.trf)

-   3D Volume Tools Spatial Transf Transform .VMR... save VMR (e.g.
    *FirstTwoLettersOfMonkey_Session*\_chamber_alignment_corrForTAL.vmr)

![](media/image50.png){width="5.333333333333333in"
height="4.290028433945757in"}

-   Create spherical VOI around Talairach coordinate (see section 15)

Create spherical VOI around Talairach coordinate
================================================

-   Open BVQX open VMR Change VMR Properties (header information) to
    1x1x1 voxel resolution and TAL (mm) space save VMR (e.g.
    *FirstTwoLettersOfMonkey_Session*\_chamber_alignment_corrForTAL_1mmTAL.vmr)

-   Open VMR (in TAL) 3D Volume Tools: Segmentation Draw with mouse:
    Enable, select 2D or 3D and size draw VOI (Ctrl + left click)
    Options Define VOI

![](media/image51.png){width="6.5in" height="5.21875in"}

-   Show VOI open Plugin Talairach Coordinate to Spherical VOI... look
    up TAL coordinates of your VOI in 3D Volume Tools: 3D Coords enter
    TAL coordinates in Talairach Coordinate in the Dialog window "Create
    a Spherical VOI" set Radius (note that a radius of 1mm actually
    means radius of 1 voxel because header was changed) name VOI and VOI
    file name Start

![](media/image52.png){width="6.5in" height="5.432638888888889in"}

-   NOTE: You need to make sure that the resulting Talairach coordinates
    of your VOI lie within the range of possible numbers that the Plugin
    can process (-68 â‰¤ X â‰¤ 68, -103 â‰¤ Y â‰¤ 69, -42 â‰¤ Z â‰¤ 76)