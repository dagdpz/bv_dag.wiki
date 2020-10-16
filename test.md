Analysis pipeline for monkey fMRI data, using DICOM
===================================================

**Version 20170608**

**Requirements:**

MATLAB 64 bit

NeuroElf\_v09c

BrainVoyager 2.4

D:/Sources/MATLAB/bv\_umg/

ne\_pipeline/ Main pipeline processing step functions

monkeypsych\_mat2prt/ Location for user-specified functions for
transforming behavioral mat files to prt.

ne\_prt2avg/ Location for user-specified scripts (not functions!) for
creating avg. See prt2avg /ne\_prt2avg\_generic.m

\_4NeuroElf/ Library of various NeuroElf-based functions

ne\_era ERA related functions

roi

Analysis pipeline part 1: preprocessing, fMRI quality assessment, generating design protocol files (PRTs) and single-study design matrices (SDMs), and setting confound predictors
==================================================================================================================================================================================

Open MATLAB run function

ne\_pl\_process\_one\_session\_3TUMG\_part1(session\_path,
dicom\_folder, series\_order, anat, subj, session\_settings\_id,
proc\_steps\_array, varargin)

> session\_path specifies the path where all data of the particular
> session is stored, e.g. 'Z:\\MRI\\Curius\\20140204', this folder
> should contain the â€œaniâ€ or â€œdicomâ€ folder with all DICOMs (zipped or
> unzipped) and all relevant behavioral data (mat files or txt files)
>
> dicom\_folder specifies the name of the folder that contains all
> DICOMs. For UMG data that is the â€œaniâ€ number, e.g. 'ani\_0708', for
> DPZ data that is simply â€œdicomâ€.
>
> series\_order specifies order of reco numbers/dicom series of the EPI
> runs that you want to process, e.g. \[7 8 9 12 13\]

anat specifies the reco number/dicom series of the in-plane anatomical
scan, e.g. 10

subj:first two letters of subject, e.g. Curius â€˜CUâ€™

> session\_settings\_id specifies settings for the dataset that the
> particular sessions belongs to (see ne\_pl\_session\_settings), e.g.
> 'Curius\_microstim\_20131129-now', relevant settings for this part of
> the analysis: settings.fmr, settings.prt, and settings.sdm (except PPI
> settings)
>
> proc\_steps\_array specifies the processing steps that you want to
> execute. Set {â€˜allâ€™} if you want to execute all steps or set any
> combination of the following steps: {â€˜create\_fmrâ€™, â€˜create\_prtâ€™,
> â€˜preprocess\_fmrâ€™, â€˜create\_sdmâ€™, â€˜add\_MC\_sdmâ€™, â€˜run\_QAâ€™,
> â€˜add\_outliers\_sdmâ€™, â€˜set\_confound\_predsâ€™}

varargin: variable inputs

> 'behpattern': pattern/extension of behavioral data files, default
> â€˜\*.matâ€™, alternatively â€˜\*\_timing.txtâ€™
>
> 'PRTpattern': pattern/extension of PRT files that should be used for
> creating SMDs
>
> 'MCparams': specifies how MC parameters are added to the single-study
> design matrix (SDM), default â€˜MCparamsâ€™ (raw parameters),
> alternatively â€˜MCzparamsâ€™ (z-transformed)
>
> 'fConfPred': number of first confound predictor for optional
> replacement of this number in SDM files with SDMpattern (see below)
>
> 'SDMpattern': pattern/extension of SDM files where number of first
> confound predictor should be set

Example:  
ne\_pl\_process\_one\_session\_3TUMG\_part1('Z:\\MRI\\Curius\\20140204',
'ani\_0708',â€¦

\[7 8 9 12 13\], 10,'CU', 'Curius\_microstim\_20131129-now', {'all'});

Note: Default parameters of varargin can be found in the code in defpar
(first column = input argument, last column = default)

Processing steps:

-   â€˜create\_fmrâ€™ creates an FMR project for each EPI run

-   â€˜create\_prtâ€™ creates a PRT for each EPI run using the function
    specified in settings.prt.beh2prt\_function\_handle (see
    ne\_pl\_session\_settings)

-   â€˜preprocess\_fmrâ€™ runs preprocessing using parameters specified in
    settings.fmr\_create, settings.fmr\_slicetiming,
    settings.fmr\_realign, and settings.fmr\_filter (see
    ne\_pl\_session\_settings)

-   â€˜create\_sdmâ€™: creates an SDM for each EPI run using parameters
    specified in settings.sdm

(except PPI settings, see ne\_pl\_session\_settings)

-   â€˜add\_MC\_sdmâ€™: adds either raw motion correction parameters
    (default) or z transformed motion correction parameters (set
    'MCparams' to 'MCzparams') to each runâ€™s SDM, in any case both raw
    and z transformed MC parameters will be saved automatically

-   â€˜run\_QAâ€™: runs fMRI quality assessment including detection of
    outlier volumes and saving them as a mat file

-   â€˜add\_outliers\_sdmâ€™: adds outlier volumes detected in quality
    assessment as confound predictors to SDMs created in steps
    â€˜create\_sdmâ€™ and â€˜add\_MC\_sdmâ€™

-   â€˜set\_confound\_predsâ€™: changes the number of the first confound
    predictor in SDMs with the file name pattern 'SDMpattern'

1.  Manual coregistration using BrainVoyager
    ========================================

    1.  Creating VMR (anatomical 3D data set)
        -------------------------------------

-   Open BVQX New Project

-   Project type: VMR

-   Describe data: Select First Source Fileâ€¦ select first slice of
    in-plane anatomical scan (first .dcm file in â€œanatâ€ folder) enter
    correct number of slices (is not automatically detected) Click â€œGOâ€

<img src="media/image1.png" style="width:3.38542in;height:4.19792in" />

-   Contrast And Brightness: do *not* save 16 bit file (not needed)
    Click â€œOKâ€ save file in â€œanatâ€ folder:
    *FirstTwoLettersOfMonkey\_Session*.vmr (e.g. CU\_20131122.vmr)

<img src="media/image2.png" style="width:6.02153in;height:3.59375in" />

-   Iso-voxel data: yes Target voxel size: 0.5 mm X 0.5 mm X 0.5 mm
    click â€œOKâ€ Save file: *FirstTwoLettersOfMonkey\_Session*\_ISO.vmr
    (e.g. CU\_20131122\_ISO.vmr)

<img src="media/image3.png" style="width:2.74722in;height:3.07292in" />

-   Transform to standard sagittal orientation: yes save file:
    *FirstTwoLettersOfMonkey\_Session*\_ISO\_SAG.vmr (e.g.
    CU\_20131122\_ISO\_SAG.vmr)

-   3D Volume Tools Full Dialog Spatial Transf To Sagâ€¦ continue: yes X:
    +90 save file (overwrite previously saved file):
    *FirstTwoLettersOfMonkey\_Session*\_ISO\_SAG.vmr (e.g.
    CU\_20131122\_ISO\_SAG.vmr)

<img src="media/image4.png" style="width:3.94527in;height:4.78822in" />

Coregistration: in-plane anatomical scan to high-resolution anatomical scan (VMR VMR)
-------------------------------------------------------------------------------------

-   Open high-resolution T1-weighted anatomical scan from separate
    scanning session
    (*FirstTwoLettersOfMonkey\_SeparateSession*\_ACPC.vmr) File VMR
    Propertiesâ€¦ change Voxel resolution to X: 1, Y: 1, Z: 1 File Save
    asâ€¦ save VMR as
    *FirstTwoLettersOfMonkey\_SeparateSession*\_ACPC\_1mm.vmr (Note: you
    only need to do this step once. You can use this high-resolution
    T1-weighted anatomical image with voxel resolution 1x1x1 in the VMR
    header for all future alignments.)

<img src="media/image5.png" style="width:3.62174in;height:5.15625in" />

-   If not open, open in-plane iso-voxel VMR:
    *FirstTwoLettersOfMonkey\_Session*\_ISO\_SAG.vmr

-   3D Volume Tools Full Dialog Coregistration VMR-VMR Coregistration:
    Select VMRâ€¦  
    choose previously created high-resolution anatomical scan from
    separate scanning session that has voxel resolution 1x1x1 in the
    header of VMR properties
    (*FirstTwoLettersOfMonkey\_SeparateSession*\_ACPC\_1mm.vmr)

-   3D Volume Tools Full Dialog Spatial Transf click â€œShow secondary
    VMRâ€

-   3D Volume Tools Full Dialog Coregistration click â€œShow transformedâ€
    Alignâ€¦  
    correct alignment manually: Coregistration Translation and Rotation
    (x, y, z)

-   3D Volume Tools Full Dialog Spatial Transf Save TRFâ€¦ (e.g.
    CU\_20140213\_ISO\_SAG-TO-CU\_20130627\_ACPC\_1mm.trf) Transform
    .VMRâ€¦ filename: *FirstTwoLettersOfMonkey\_Session\_*ACPC.vmr

-   File VMR Propertiesâ€¦ Space: Native Save file

<img src="media/image6.png" style="width:4.02174in;height:5.78125in" />

-   Note: In order to minimize variability between alignments across
    sessions you can also do the manual alignment of one in-plane
    anatomical image to the high-resolution T1-weighted anatomical image
    only once and change the VMR header of the now well-aligned in-plane
    anatomical image to voxel resolution 1x1x1. Then save this VMR as
    *FirstTwoLettersOfMonkey\_Session\_*ACPC\_1mm.vmr (similar to the
    high-resolution T1-weighted anatomical image, see the very first
    step of this section) and align in-plane anatomical images of future
    sessions to this one well-aligned in-plane anatomical image with
    voxel resolution 1x1x1 in the VMR header using the automatic
    alignment (3D Volume Tools Coregistration VMR-VMR coregistration
    Alignâ€¦ Go)

<img src="media/image7.png" style="width:4.29104in;height:5.35417in" />

Coregistration: functional image to in-plane anatomical scan (FMR VMR)
----------------------------------------------------------------------

-   If not open, open in-plane anatomical scan aligned with
    high-resolution anatomical scan:
    *FirstTwoLettersOfMonkey\_Session*\_ACPC.vmr (anat folder)

-   3D Volume Tools Full Dialog Coregistration FMR-VMR Coregistration:
    Select FMRâ€¦ select preprocessed fmr file from first run (e.g. run01
    CU\_20131122\_run01\_SCCAI2\_3DMCTS\_SD3DSS2.00mm\_THPGLMF2c.fmr)

-   FMRVMR: Alignâ€¦ Run IA (initial alignment) Scale FOV: 128 X 128 X 128
    (original number divided by 2 because of using 0.5mm iso-voxels)
    align manually (do *not* use any rotations because both images were
    acquired in-plane)

-   3D Volume Tools Full Dialog Spatial Transf Save TRFâ€¦ save to run01:
    use filename of IA but put FA

Create volume time courses (VTCs)
=================================

-   Open MATLAB run function

ne\_pl\_create\_vtcs\_bv(pathname,isjavascript,anat\_special,fmr\_pattern,IsHuman,InTal)

> pathname specifies the path where all data of the particular session
> is stored, e.g. 'Z:\\MRI\\Curius\\20140204'
>
> isjavascript specifies whether the BVQX version that is used supports
> use of javascript in a logical manner (1 = yes, 0 = no), set to 1 for
> BVQX versions from 2.X
>
> anat\_special is specified if a particular high-resolution anatomical
> scan should be used, e.g.
> 'Z:\\MRI\\Curius\\CU\_20130627\_ACPC\_1mm.vmr' (default :
> â€˜\*\_ACPC.vmrâ€™). If left empty, the function will use the VMR file
> with the ending â€œACPC.vmrâ€ in the sessionâ€™s â€œanatâ€ folder. Any VMR
> file used here must have a voxel size of 1mm x 1mm x 1mm in the header
> (see below)
>
> fmr\_pattern specifies the common name of the FMRs used to create the
> VTCs, e.g. '\*\_tf.fmr'
>
> IsHuman specifies whether dataset contains human data in a logical
> manner (1 = yes, 0 = no), default: 0
>
> InTal specifies whether data is in Talairach space in a logical manner
> (1 = yes, 0 = no), default: 0
>
> Example:
>
> ne\_pl\_create\_vtcs\_bv('Z:\\MRI\\Curius\\20140204',1,'Z:\\MRI\\Curius\\CU\_20130627\_ACPC\_1mm.vmr','\*\_tf.fmr')

-   if you want to create VTCs for multiple sessions, run function in a
    batch manner, e.g.

> ne\_pl\_create\_vtcs\_bv('Z:\\MRI\\Curius\\20140204',1,'Z:\\MRI\\Curius\\CU\_20130627\_ACPC\_1mm.vmr','\*\_tf.fmr')
>
> ne\_pl\_create\_vtcs\_bv('Z:\\MRI\\Curius\\20140213',1,'Z:\\MRI\\Curius\\CU\_20130627\_ACPC\_1mm.vmr','\*\_tf.fmr')

-   Open BVQX Scripts Edit and run scripts Load script:
    \_\_SimianCreateVTCmultisession.js Copy complete MATLAB output from
    â€œ// SET SESSION-SPECIFIC PARAMETERSâ€ to â€œ// END SET SESSION-SPECIFIC
    PARAMETERSâ€ and paste to BVQX script Save script Run script

<img src="media/image8.png" style="width:5.5in;height:3.91522in" />

-   Change the voxel size in the header of the high-resolution
    anatomical image file:  
    Open high-resolution anatomical image file in BV File VMR
    Propertiesâ€¦ Change Voxel resolution to 1/1/1 Close VMR Properties
    window Save VMR file

<img src="media/image9.png" style="width:4.6867in;height:4.125in" />

Analysis pipeline part 2: VTC filtering and creating a multi-study design matrix (MDM), an event-related average (AVG), and a General Linear Model (GLM) for *each single session*
==================================================================================================================================================================================

Open MATLAB run function

ne\_pl\_process\_one\_session\_3TUMG\_part2(session\_path, subj,
session\_settings\_id, proc\_steps\_array, varargin)

> session\_path specifies the path where all data of the particular
> session is stored, e.g. 'Z:\\MRI\\Curius\\20140204'

subj:first two letters of subject, e.g. Curius â€˜CUâ€™

> session\_settings\_id specifies settings for the dataset that the
> particular sessions belongs to (see ne\_pl\_session\_settings), e.g.
> 'Curius\_microstim\_20131129-now'
>
> proc\_steps\_array specifies the processing steps that you want to
> execute. Set {â€˜allâ€™} if you want to execute all steps (except PPI) or
> set any combination of the following steps: {â€˜create\_vtcâ€™,
> â€˜filter\_vtcâ€™, â€˜create\_ppi\_sdmsâ€™, â€˜create\_mdmâ€™, â€˜create\_avgâ€™,
> â€˜exclude\_outliers\_avgâ€™, â€˜create\_glmâ€™}

varargin: variable inputs

> 'vmr\_pattern' : pattern/extension of VMR file (anatomical image) used
> to create VTCs
>
> 'fmr\_pattern' : pattern/extension of FMR files (functional images)
> used to create VTCs
>
> 'vtc\_pattern' : pattern/extension of VTC files used to create AVG and
> MDM
>
> 'sdm\_pattern' : pattern/extension of SDM files used to create MDM
>
> 'prt\_pattern' : pattern/extension of PRT files used to create AVG
>
> 'prt2avg\_script' script you want to use for creating the AVG file,
> default â€˜ne\_prt2avg\_genericâ€™, see
> Dropbox\\DAG\\Sources\\bv\_umg\\ne\_prt2avg for alternative options
>
> 'mdm\_prefix' : prefix of the generated MDM fileâ€™s name
>
> 'mdm\_pattern' : pattern/extension of MDM file used to compute GLM
>
> 'MCparams': only relevant for PPI analysis (see chapter 5.)

Example:

ne\_pl\_process\_one\_session\_3TUMG\_part2('D:\\MRI\\Curius\\20140917\_test2',
'CU',â€¦ 'Curius\_microstim\_20131129-now',{'filter\_vtc', 'create\_mdm',
'create\_avg', 'create\_glm'},â€¦

'sdm\_pattern', '\*task\*MCparams.sdm',â€¦

'prt2avg\_script','ne\_prt2avg\_fixation\_memory\_microstim');

Note: Default parameters of varargin can be found in the code in defpar
(first column = input argument, last column = default)

Processing steps:

-   â€˜create\_vtcâ€™ creates VTCs for each EPI run (does not work for
    monkey data!)

-   â€˜filter\_vtcâ€™ filters each VTC using parameters specified in
    settings.vtc\_filter (see ne\_pl\_session\_settings)

-   â€˜create\_ppi\_sdmsâ€™: only relevant for PPI analysis (see chapter 5.)

-   â€˜create\_mdmâ€™: creates an MDM containing a list of VTCs of type
    'vtc\_pattern' and a list of SDMs of type 'sdm\_pattern', the
    generated MDM file name will carry 'mdm\_prefix'

-   â€˜create\_avgâ€™: creates an AVG file based on VTCs of type
    'vtc\_pattern' and PRTs of type 'prt\_pattern' using the script
    specified as 'prt2avg\_script'

-   â€˜exclude\_outliers\_avgâ€™: excludes outlier volumes detected in fMRI
    quality assessment of analysis pipeline part 1 from AVG

-   â€˜create\_glmâ€™: computes the GLM based on the parameters specified in
    settings.mdm (see ne\_pl\_session\_settings)

Manual computation of GLM using BVQX:

Open high-resolution anatomical scan Analysis General Linear Model:
Multi Study â€¦ Load MDMâ€¦ Select MDM file for particular session Optionsâ€¦
Enable mask Select individual mask for your monkey optionally: rename
created GLM file

<img src="media/image10.png" style="width:6.76795in;height:2.71875in" />

Psychophysiological interaction analysis (PPI)
==============================================

Open MATLAB run function

ne\_pl\_process\_one\_session\_3TUMG\_part2(session\_path, subj,
session\_settings\_id, proc\_steps\_array, varargin)

> session\_path specifies the path where all data of the particular
> session is stored, e.g. 'Z:\\MRI\\Curius\\20140204'
>
> subj:first two letters of subject, e.g. Curius â€˜CUâ€™
>
> session\_settings\_id specifies settings for the dataset that the
> particular sessions belongs to (see ne\_pl\_session\_settings), e.g.
> 'Curius\_microstim\_20131129-now' relevant settings for PPI:

-   settings.sdm.ppicond: cell array of task conditions/contrasts to
    interact region-of-interest time course with; if left empty or not
    specified, PPI will be skipped

-   settings.sdm.ppivoi: VOI object containing (at least) volume of
    interest whose time course will be added as a GLM regressor and
    interact with task conditions

-   settings.sdm.ppivoiidx: index of volume of interest in VOI object
    (important if VOI object contains more than one VOI)

> proc\_steps\_array : relevant steps for PPI are {â€˜create\_ppi\_sdmsâ€™,
> â€˜create\_mdmâ€™, â€˜create\_glmâ€™}

varargin: relevant variable inputs for PPI

> 'vtc\_pattern' : pattern/extension of VTC files where
> region-of-interest time course will be extracted from
>
> 'sdm\_pattern' : pattern/extension of PPI SDM files used to create PPI
> MDM (important if there are other SDMs in session\_path)
>
> 'prt\_pattern' : pattern/extension of PRT files used to create PPI
> SDMs
>
> 'mdm\_prefix' : prefix of the generated PPI MDM fileâ€™s name
>
> 'MCparams': specifies how MC parameters are added to the PPI SDMs,
> default â€˜MCparamsâ€™ (raw parameters), alternatively â€˜MCzparamsâ€™
> (z-transformed)

Processing steps:

-   â€˜create\_ppi\_sdmsâ€™:

    -   extracts and z transforms VOI time course (VOI time course comes
        from VTCs of type 'vtc\_pattern')

    -   adds z transformed VOI time course and interactions between each
        task condition specified in settings.sdm.ppicond and VOI time
        course as regressors to each SDM (task conditions come from PRTs
        of type 'prt\_pattern')

    -   saves PPI SDMs that carry â€˜task\_ppiâ€™ and the VOI name in the
        file name

    -   adds MC parameters specified in 'MCparams' to PPI SDMs and saves
        resulting PPI SDMs

-   â€˜create\_mdmâ€™: creates an MDM containing a list of VTCs of type
    'vtc\_pattern' and a list of SDMs of type 'sdm\_pattern'(should
    correspond to PPI SDM file names), the generated PPI MDM file name
    will carry 'mdm\_prefix'

-   â€˜create\_glmâ€™: computes the PPI GLM based on the parameters
    specified in settings.mdm (see ne\_pl\_session\_settings), the
    resulting GLM file name will carry â€˜\_ppiâ€™ and the VOI name

Note: Currently, the deconvolution of the VOI time course is not
implemented!

Example:

settings.sdm.ppicond = {'fixation','fixation microstim', 'memory
right','memory right microstim', 'memory left', 'memory left microstim'}

settings.sdm.ppivoi =
'D:\\MRI\\Curius\\combined\\microstim\_20140409-20140528\_5\_3\_100uA\\microstim\_20140122-20140226\_5\_3\_250uA\_nobaseline\_TAL\_SfN2014.voi';

settings.sdm.ppivoiidx = 1; % right dorsal pulvinar

ne\_pl\_process\_one\_session\_3TUMG\_part2('D:\\MRI\\Curius\\20140226\_ppi',
'CU',

'Curius\_microstim\_20131129-now',â€¦

{'create\_ppi\_sdms', 'create\_mdm', 'create\_glm'},â€¦

'vtc\_pattern', '\*\_3-3-3.vtc',â€¦

'sdm\_pattern' '\*\_task\_ppi\*\_MC\*.sdm',â€¦

'mdm\_prefix', 'ppi\_session\_');

1.  Create multi-study design matrix (MDM), event-related average (AVG), and General Linear Model (GLM) of *multiple sessions*
    ==========================================================================================================================

    1.  Create multi-study design matrix (MDM) of multiple sessions
        -----------------------------------------------------------

Open MATLAB run function:

ne\_pl\_create\_mdm\_multisession(basedir,session\_list,mdm\_path,mdm\_name,

varargin)

> basedir: specifies path where data of all sessions that you want to
> combine are stored, e.g. â€˜D:\\MRI\\Curiusâ€™
>
> session\_list: list of sessions that you want to combine, e.g.
> {â€˜20140122â€™ â€˜20140124â€™ â€˜20140129â€™}
>
> mdm\_path: path where resulting combined MDM file is stored, e.g.
> â€˜D:\\MRI\\Curius\\combined\\microstim\_20140122-20140129â€™
>
> mdm\_name: name of resulting combined MDM file, e.g.
> â€˜CU\_20140122-20140129\_combinedâ€™
>
> varargin: variable inputs
>
> 'vtc\_pattern' : pattern/extension of VTC files, default â€˜\*.vtcâ€™,
> alternatively any other pattern of file naming
>
> 'sdm\_pattern' : pattern/extension of SDM files, default
> â€˜\*task\_\*\_\*.sdmâ€™, alternatively any other pattern of file naming

Example:  
ne\_pl\_create\_mdm\_multisession('D:\\MRI\\Curius',â€¦

> {'20140122' '20140124' '20140129'},â€¦
>
> 'D:\\MRI\\Curius\\combined\\microstim\_20140122-20140129', 'combined')

Create event-related average (AVG) of multiple sessions
-------------------------------------------------------

Open MATLAB run function:

ne\_pl\_create\_avg\_multisession(basedir,session\_list,avg\_path,avg\_add\_name,prt2avg\_script,varargin)

> basedir specifies path where data of all sessions that you want to
> combine are stored, e.g. â€˜D:\\MRI\\Curiusâ€™
>
> session\_list: list of sessions that you want to combine, e.g.
> {â€˜20140122â€™ â€˜20140124â€™ â€˜20140129â€™}
>
> avg\_path: path where resulting combined AVG file is stored, e.g.
> â€˜D:\\MRI\\Curius\\combined\\microstim\_20140122-20140129â€™
>
> avg\_add\_name: custom string that is added to AVG filename as prefix,
> current filename is name of the script used to create AVG (e.g.
> â€˜ne\_prt2avg\_fixation\_memory\_microstimâ€™, see specific
> prt2avg\_script), default â€˜*empty*â€™
>
> 'prt2avg\_script' specifies which script you want to use for creating
> the AVG file, default â€˜ne\_prt2avg\_genericâ€™, see
> Dropbox\\DAG\\Sources\\bv\_umg\\ne\_prt2avg for alternative options

varargin: variable inputs

> 'vtc\_pattern' : pattern/extension of VTC files, default â€˜\*.vtcâ€™,
> alternatively any other pattern of file naming
>
> 'prt\_pattern' : pattern/extension of PRT files, default â€˜\*.prtâ€™,
> alternatively any other pattern of file naming

Example:

ne\_pl\_create\_avg\_multisession('D:\\MRI\\Curius',â€¦

> {'20140122' '20140124' '20140129'},â€¦
>
> 'D:\\MRI\\Curius\\combined\\microstim\_20140122-20140129',â€¦
>
> 'combined\_',â€¦
>
> 'ne\_prt2avg\_fixation\_memory\_microstim');

Create General Linear Model (GLM) of multiple sessions
------------------------------------------------------

Open MATLAB run function:

ne\_pl\_createMultiStudyGLM(glm\_path, glm\_name, session\_settings\_id,
mdm\_file)

> glm\_path specifies path where GLM file should be saved, e.g.
> 'D:\\MRI\\Curius\\combined\\microstim\_rest\_20140409-20140521\_5\_3\_100uA'

glm\_name specifies the basis name of the resulting GLM file, e.g.

> â€˜combined\_spkern\_3-3-3â€™. Note that certain characters representing
> certain settings are added to this basis file name automatically.
>
> session\_settings\_id specifies settings for the dataset (see
> ne\_pl\_session\_settings), e.g. 'Curius\_microstim\_20131129-now'
>
> mdm\_file specifies the path where the datasetâ€™s MDM file is stored,
> e.g.
> â€˜D:\\MRI\\Curius\\combined\\microstim\_rest\_20140409-20140521\_5\_3\_100uA\\combined\_spkern\_3-3-3.mdmâ€™

Example:

ne\_pl\_createMultiStudyGLM('D:\\MRI\\Curius\\combined\\microstim\_20140409-

20140528\_5\_3\_100uA',â€¦

> 'combined\_spkern\_3-3-3',â€¦
>
> 'Curius\_microstim\_20131129-now',â€¦
>
> 'D:\\MRI\\Curius\\combined\\microstim\_20140409-20140528\_5\_3\_100uA\\combined\_spkern\_3-3-3.mdm')

Manual GLM computation using BVQX:

<img src="media/image11.png" style="width:5.4375in;height:2.80278in" />Open
high-resolution anatomical scan Analysis General Linear Model: Multi
Study â€¦ Load MDMâ€¦ Select MDM file for combination of session Optionsâ€¦
Enable mask Select individual mask for your monkey optionally: rename
GLM file that will be created Click â€˜GOâ€™ (note that creating the GLM may
take some time)

1.  Select ROIs and export time course data
    =======================================

    1.  BrainVoyager
        ------------

-   Open BVQX Open high-resolution anatomical scan Analysis Overlay
    General Linear Modelâ€¦ Load .GLMâ€¦ select GLM created in step 5/6

-   Set contrasts by clicking on predictor numbers Click â€˜OKâ€™

<img src="media/image12.png" style="width:4.78542in;height:3.46875in" />

-   3D Volume Tools Full Dialog Coregistration Mode: Single VMR (to
    display anatomical with and without GLM)

-   3D Volume Tools Full Dialog 3D Coords Options: Range (set size of
    selected VOIs, e.g. range of 7 limits the size of a selected VOI to
    7 voxels X 7 voxels X 7 voxels)

-   Analysis Region-of-Interest analysisâ€¦ to open Volume-Of-Interest
    Analysis window

-   Select ROI with cursor right click Show ROI Time Course right click
    on time course to show menu Define VOIâ€¦

-   Define all VOIs and save VOI file

<img src="media/image13.png" style="width:6.5in;height:5.14514in" />

-   Select ROI from VOI list right click Show ROI Time Course click on
    time course to show options menu Event-related averaging: Browseâ€¦
    Select AVG file created in step 5/6  
    check Enable

<img src="media/image14.png" style="width:5.61458in;height:4.74306in" />

-   Right click on Event-Related Averaging Plot Show Options dialogâ€¦
    Plot Options: Save Dataâ€¦ Save time course as .dat file:
    *FirstTwoLettersOfMonkey\_area\_hemisphere.*dat (e.g.
    CU\_LIPd\_r.dat)

<img src="media/image15.png" style="width:6.5in;height:2.47569in" />

NeuroElf
--------

-   Select VOIs using BrainVoyager (see chapter 7.1.)

-   Open MATLAB run function

\[era\] =
ne\_era\_mdm(voipath,avgpath,mdmpath,era\_settings\_id,varargin)

> voipath specifies path where VOI file containing VOI definitions
> coming from BVQX is stored
>
> avgpath specifies path where datasetâ€™s AVG file is stored
>
> mdmpath specifies the path where the datasetâ€™s MDM file is stored
>
> era\_settings\_id refers to the case used in ne\_era\_settings.m that
> contains specific settings for a particular dataset
>
> varargin: variable inputs
>
> 'ra\_bins\_sec': vector with data points of time course (in seconds,
> according to the event-related averageâ€™s time axis) that you want to
> average across to get mean response amplitudes. Will be overwritten by
> settings.ra\_bins\_sec as specified in ne\_era\_settings
>
> 'tc\_interpolate': resulting resolution of time course in milliseconds
> after interpolation. If set to 0, time course will be interpolated to
> the minimum (1000s) that is necessary to match time course resolution
> with AVG resolution
>
> 'datatrans': type of transformation that should be applied to time
> course data before event-related averaging (default: â€˜rawâ€™, â€˜zâ€™,
> â€˜pscâ€™). NOTE: Currently, only use of raw data (default) makes sense
>
> 'avg\_BaseDirectory\_replacement': for replacing Base Directory
> specified in AVG, cell array like {â€˜*oldBaseDir*â€™ â€˜*newBaseDir*â€™}

Output: era is a structure containing all event-related average data

avg: AVG object

TR: TR

RA: response amplitudes for each VOI and condition, for each trial and
averaged across trials

> raw: raw time courses during the period of interest specified as
> settings.ra\_bins\_sec for each VOI and condition
>
> psc: single-trial time courses during the period of interest specified
> as settings.ra\_bins\_sec in percent signal change relative to
> baseline specified in AVG
>
> peri\_run: time courses during the period of interest specified as
> settings.ra\_bins\_sec in percent signal change relative to baseline
> specified in AVG averaged across trials for each run/VTC separately;
> VOI x run/VTC x condition structure
>
> mean: mean time courses averaged across runs/VTCs; VOI x time point x
> condition matrix
>
> se: standard errors of mean
>
> n\_trials: number of trials per condition; VOI x condition matrix
>
> params: settings of varargin
>
> timeaxis: timeaxis after interpolation

NOTE: Program has not been tested yet with AVG resolution of data points
in â€˜Volumesâ€™

1.  Surface reconstruction
    ======================

2.  Volume Maps (VMPs) and Surface Maps (SMPs)
    ==========================================

    1.  Create VMPs
        -----------

-   Open BVQX Open high-resolution anatomical scan Analysis Overlay
    General Linear Modelâ€¦ Load .GLMâ€¦ select GLM

-   Set contrasts by clicking on predictor numbers Click â€˜OKâ€™

<img src="media/image12.png" style="width:4.05252in;height:2.9375in" />

-   Analysis Overlay Volume Maps â€¦ rename map, set options: Statistics
    Use FDR â€¦  
    Save .VMP

-   In order to overlay different maps together, click Add .VPMâ€¦ select
    VMP you want to add Advanced: Multiple selections

-   Always check if you use FDR (Statistics tab)

<img src="media/image16.png" style="width:4.17192in;height:2.59375in" />

Create SMPs
-----------

-   Open BVQX Open high-resolution anatomical scan Analysis Overlay
    Volume Mapsâ€¦ select VMP that you want to convert into a surface map
    (SMP)

-   Meshes Load Mesh â€¦ select surface reconstructed in step 8

-   Meshes Surface Mapsâ€¦ Create .SMP set options: Statistics Use FDR
    (for each part of the map separately), Advanced Multiple selections
    Save .SMP

<img src="media/image17.png" style="width:6.08071in;height:4.25845in" />

Create probability maps
-----------------------

-   Open BVQX Open anatomical image that was used to create VOIs
    Analysis Region-of-Interest Analysis Loadâ€¦ select VOI file with VOIs

-   If necessary, rename VOIs in such a way that the prefix defines
    subject/session

-   VOI Functions Probability maps: Createâ€¦ Select VOI(s) Map
    resolution: 1x1x1 click GO

<img src="media/image18.png" style="width:6.5in;height:5.91042in" />

-   To change VMP orientation from radiological/neurological to
    neurological/radiological view: Analysis Region-of-Interest Analysis
    Optionsâ€¦ VOI Functions Flip left/right: click Flip X Axis (flips
    orientation of VOIs) Probability maps: Createâ€¦ Select VOI(s) Map
    resolution: 1x1x1 click GO

<img src="media/image19.png" style="width:3.41667in;height:1.93027in" />

-   To edit map: Analysis Overlay volume mapsâ€¦

<img src="media/image20.png" style="width:3.94792in;height:2.43801in" />

Display VOIs as Surface Map
---------------------------

-   Open BVQX Open high-resolution anatomical scan Analysis
    Region-of-Interest Analysis Loadâ€¦ select VOI file with VOIs Optionsâ€¦
    Access Options: Subj-VOI naming convention

<img src="media/image21.png" style="width:7.25124in;height:3.76042in" />

-   VOI Functions Probability maps: Createâ€¦ Select VOIs you want to
    display Map resolution: 1x1x1 click GO

-   Analysis Overlay Volume Mapsâ€¦ each VOI is now shown as a single map

<img src="media/image22.png" style="width:2.00451in;height:3.15625in" />
<img src="media/image23.png" style="width:3.13288in;height:3.15483in" />

-   set all options like using normal VMPs Save .VMPâ€¦

-   you can now also create an SMP based on this VMP displaying all VOIs
    on the surface reconstruction (see 9.2.)

<img src="media/image24.png" style="width:6.5in;height:2.73194in" />

Display VMP on any other anatomical image
-----------------------------------------

-   Open BVQX Open anatomical image that was used to create VMP 3D
    Volume Tools: Coregistration VMR-VMR coregistration: select VMR you
    want to display VMP on Spatial Transf: Show secondary VMR,
    Coregistration: Show transformed Spatial Transf Load .TRF: select
    TRF that transforms one anatomical image into the other

-   Analysis Overlay Volume Mapsâ€¦ Load VMP: select VMP that you want to
    display

-   3D Volume Tools: Spatial Transf Transform .VMP Select correct
    Transformation direction (depends on direction of loaded TRF) check
    target folder and change resulting VMPâ€™s file name click GO

<img src="media/image25.png" style="width:6.23706in;height:5.66667in" />

<img src="media/image26.png" style="width:2.70833in;height:2.93633in" />

Create montage image
--------------------

-   Open MATLAB open NeuroElf GUI File Open anatomical image, then open
    map that you want to display in the montage image

-   Visualization Create montage images find your configurations Create
    montageâ€¦

<img src="media/image27.png" style="width:6.5in;height:4.87847in" />

<img src="media/image28.jpeg" style="width:3.92904in;height:1.91667in" />

1.  Extract GLM data
    ================

    1.  Extract beta values
        -------------------

-   Open BVQX Open high-resolution anatomical scan Analysis
    Region-of-Interest Analysis Loadâ€¦ select VOI file with VOIs Optionsâ€¦
    Access Options:

    -   Subj-VOI naming convention

    -   Design matrix file: Browseâ€¦ select MDM file

-   VOI GLM: check â€œBeta weightsâ€ and â€œBeta statisticsâ€ to extract beta
    values, standard errors, t values, and p values for all predictors
    File Outputâ€¦ Save VGD file

<img src="media/image29.png" style="width:3.96395in;height:2.24709in" />

Extract data, model, and residuals
----------------------------------

-   Open BVQX Open high-resolution anatomical scan Analysis
    Region-of-Interest Analysis Loadâ€¦ select VOI file with VOIs Optionsâ€¦
    Access Options:

    -   Subj-VOI naming convention

    -   Design matrix file: Browseâ€¦ select MDM file

-   VOI GLM: select VOI from VOI list click VOI GLM

<img src="media/image30.png" style="width:5.10417in;height:2.88691in" />

-   ROI GLM Specifications: General click Fit GLM

<img src="media/image31.png" style="width:3.86458in;height:3.50096in" />

-   Click on GLM â€“ Data, Model and Residuals Plot Options: Save Dataâ€¦

<img src="media/image32.png" style="width:3.22407in;height:1.86176in" />

<img src="media/image33.png" style="width:3.58333in;height:2.52028in" />

<img src="media/image34.png" style="width:2.86288in;height:4.13542in" />

1.  Plots (to be revised)
    =====================

    1.  Plot time courses and response amplitudes for single areas using data extracted from BVQX
        -----------------------------------------------------------------------------------------

-   Open MATLAB open ne\_era\_settings.m and set options

-   run function

> ne\_plot\_era\_onefile\_avg(fname,era\_settings\_id,avg\_path,varargin)
>
> fname specifies the path/name of the .dat file (see step 7)
>
> era\_settings\_id refers to the case used in ne\_era\_settings.m that
> contains settings specific for a particular dataset
>
> avg\_path specifies the path/name of the AVG file created in step 5/6
> (a few plotting settings will be extracted from this AVG file)
>
> varargin: variable inputs
>
> 'plot\_graphics' determines which kind of plot(s) you want to plot,
> 'tc' to plot time courses, 'bars' to make barplots of response
> amplitudes averaged across the data points specified in
> ne\_era\_settings, 'both' to plot both plots
>
> 'save\_figure' determines the format of the saved figure, '.png',
> '.pdf', '.ai', or '.eps', if left empty, figure will not be saved
>
> Example:
>
> ne\_plot\_era\_onefile\_avg('D:\\MRI\\Curius\\combined\\microstim\_20140122-20140226\_5\_3\\CU\_pulv\_r.dat','Curius\_microstim\_20131129-now',â€¦
>
> 'D:\\MRI\\Curius\\combined\\microstim\_20140122-20140226\_5\_3\\combined\_spkern\_3-3-3\_ne\_prt2avg\_fixation\_memory\_microstim.avg',â€¦
>
> 'plot\_graphics', 'both',â€¦
>
> 'save\_figure', '.ai')

<img src="media/image35.png" style="width:3.23611in;height:2.42708in" /><img src="media/image36.png" style="width:3.23264in;height:2.42448in" />

-   if you want to plot the difference(s) between certain conditions,
    use the settings.plot\_diff option in ne\_era\_settings which is a
    cell array containing the pairs of differences (if left empty, the
    function will plot normal time courses of all conditions), e.g.
    settings.plot\_diff = \[{2 1}; {4 3}; {6 5}\] will calculate and
    plot the following differences: condition 2 â€“ condition 1, condition
    4 â€“ condition 3, condition 6 â€“ condition 5

-   barplots will not be affected by settings.plot\_diff

-   always plot difference curves separately ('plot\_graphics','tc')

-   if you want to plot asterisks where the difference between two
    conditions is statistically significant (p &lt;= 0.05), set
    settings.plot\_asterisk to 1 in ne\_era\_settings

-   set period of interest for which you want to plot asterisks in
    settings.plot\_asterisk\_period in ne\_era\_settings

-   Example:

> ne\_plot\_era\_onefile\_avg('D:\\MRI\\Curius\\combined\\microstim\_20140122-20140226\_5\_3\\CU\_FEF\_r.dat',â€¦  
> 'Curius\_microstim\_20131129-now',â€¦
>
> 'D:\\MRI\\Curius\\combined\\microstim\_20140122-20140226\_5\_3\\combined\_spkern\_3-3-3\_ne\_prt2avg\_fixation\_memory\_microstim.avg',â€¦  
> 'plot\_graphics', 'tc',â€¦  
> 'save\_figure', '.png')

<img src="media/image37.png" style="width:4.28125in;height:3.21094in" />

Plot time courses and response amplitudes for single ROIs using NeuroElf (incomplete description)
-------------------------------------------------------------------------------------------------

-   Open MATLAB run function

> \[era, anova, settings, compare\] =
> ne\_plot\_era(voipath,avgpath,mdmpath,era\_settings\_id,save\_figure,varargin)

Summary plot with response amplitudes for all ROIs **(TO BE REVISED!)**
-----------------------------------------------------------------------

-   Open MATLAB open ne\_roi\_summary\_settings.m and set options

-   Run function

> ne\_plot\_roi\_summary(path, avg\_path, hem, format)
>
> path determines the directory where all time course data (.dat files)
> are stored
>
> avg\_path specifies the path/name of the AVG file created in step 5/6
> (a few plotting settings will be extracted from this AVG file)
>
> hem specifies the hemisphere you want to look at, 'r' = right
> hemisphere, 'l' = left hemisphere. Information is taken from .dat
> files' names: '\_r' in file name indicates right hemisphere, '\_l' in
> file name indicates left hemisphere (see step 7)
>
> format specifies the data format in which you want to save the figure,
> use '.pdf', '.png', '.ai', or '.eps'.
>
> Example:
>
> ne\_plot\_roi\_summary('D:\\MRI\\Curius\\combined\\microstim\_20140122-20140226\_5\_3',
> ...  
> 'D:\\MRI\\Curius\\combined\\microstim\_20140122-20140226\_5\_3\\combined\_spkern\_3-3-3\_ne\_prt2avg\_fixation\_memory\_microstim.avg',
> ...  
> 'r', ...  
> '.pdf')

<img src="media/image38.png" style="width:3.21in;height:2.41in" /><img src="media/image39.png" style="width:3.21in;height:2.41in" />

settings.plot\_continous = 1 settings.plot\_continous = 0

-   if you want to plot the difference(s) between certain conditions,
    use the settings.plot\_diff option in ne\_roi\_summary\_settings
    which is a cell array containing the pairs of differences (if left
    empty, the function will plot normal time courses of all conditions)
    (see 8.1.)

<img src="media/image40.png" style="width:3.18in;height:2.39in" /><img src="media/image41.png" style="width:3.21in;height:2.41in" />

settings.plot\_continous = 1 settings.plot\_continous = 0

Plot GLM beta values
--------------------

-   Open MATLAB open ne\_betastat\_settings.m and set options

-   Run function

ne\_plot\_betastat(fname, avg\_path, format)

> fname is a character string specifying the VGD file that contains the
> beta values and statistics.
>
> avg\_path is a character string that specifies the AVG file containing
> relevant conditions and color coding.
>
> format is a character string specifying the format in which you want
> to save the plot. Current options are '.png', '.ai', '.pdf', '.eps'.
> If left empty, the plot will not be saved.
>
> Example:
>
> \[betas, stderr, tvalue, pvalue\] =
> ne\_plot\_betastat('D:\\MRI\\Curius\\combined\\microstim\_20140409-20140417\_5\_3\_100uA\\microstim\_20140409-20140417\_5\_3\_100uA.vgd',
> ...
>
> 'D:\\MRI\\Curius\\combined\\microstim\_20140409-20140417\_5\_3\_100uA\\combined\_spkern\_3-3-3\_ne\_prt2avg\_fixation\_memory\_microstim.avg',
> ...
>
> '.png');

-   Output: NrOfPredictors X NrOfVOIs matrices with beta values,
    standard errors, t values, and p values, respectively

<img src="media/image42.png" style="width:4.34722in;height:3.26042in" />

Reconstruction of T2-weighted images
====================================

-   Open BVQX New Project in Create Project window select Project type
    Anatomical 3D data set (VMR), then Select First Source Fileâ€¦, then
    type in correct Number of slices (equal to number dicom files
    belonging to that image) Click GO

<img src="media/image43.png" style="width:2.96493in;height:3.78125in" />

-   Contrast And Brightness window: adjust Contrast and Brightness as
    you want, Options: disable Save 16 bit file (V16) (will not be used)
    Click OK Save VMR as *FirstTwoLettersOfMonkey\_Session*.vmr

<img src="media/image44.png" style="width:3.42698in;height:3.25in" />

-   Iso-voxel data: yes Target voxel size: 0.25 mm X 0.25 mm X 0.25 mm
    disable â€œApply same transformationâ€ (V16 data set) click â€œOKâ€ Save
    file: F*irstTwoLettersOfMonkey\_Session*\_ISO.vmr (e.g.
    CU\_20131122\_ISO.vmr)

<img src="media/image45.png" style="width:2.84375in;height:3.18562in" />

-   Transform to standard sagittal orientation: yes save file:
    *FirstTwoLettersOfMonkey\_Session*\_ISO\_SAG.vmr (e.g.
    CU\_20131122\_ISO\_SAG.vmr)

-   3D Volume Tools Full Dialog Spatial Transf To Sagâ€¦ continue: yes X:
    +90 save file (overwrite previously saved file):
    *FirstTwoLettersOfMonkey\_Session*\_ISO\_SAG.vmr (e.g.
    CU\_20131122\_ISO\_SAG.vmr)

> <img src="media/image46.png" style="width:4.25in;height:5.2072in" />

Reconstruction of T1-weighted whole-brain images
================================================

-   Open BVQX New Project in Create Project window select Project type
    Anatomical 3D data set (VMR), then Select First Source Fileâ€¦, then
    type in correct Number of slices (equal to number dicom files
    belonging to that image) Click GO

<img src="media/image47.png" style="width:2.97917in;height:3.84156in" />

-   Contrast And Brightness window: adjust Contrast and Brightness as
    you want, Options: disable Save 16 bit file (V16) (will not be used)
    Click OK Save VMR as *FirstTwoLettersOfMonkey\_Session*.vmr

<img src="media/image48.png" style="width:3.59375in;height:3.3927in" />

-   Iso-voxel data: no (Source voxel size already 0.5 mm X 0.5 mm X
    0.5 mm)

-   Transform to standard sagittal orientation: yes save file:
    *FirstTwoLettersOfMonkey\_Session*\_ SAG.vmr (e.g.
    CU\_20131122\_ISO\_SAG.vmr)

-   3D Volume Tools Full Dialog Spatial Transf To Sagâ€¦ continue: yes X:
    +90 save file (overwrite previously saved file):
    *FirstTwoLettersOfMonkey\_Session*\_SAG.vmr (e.g.
    CU\_20131122\_SAG.vmr)

<img src="media/image49.png" style="width:4.34375in;height:5.7969in" />

Reconstruction of electrode position (microstimulation)
=======================================================

-   Open BVQX open T2-weighted image of electrode (chamber angle), e.g.
    *FirstTwoLettersOfMonkey\_Session*\_ISO\_SAG.vmr

-   3D Volume Tools Full Dialog Coregistration VMR-VMR Coregistration:
    Select VMRâ€¦  
    choose previously created high-resolution T2-weighted chamber angle
    image (e.g.
    *FirstTwoLettersOfMonkey\_SeparateSession*\_chamber\_alignment\_T2\_corrForTAL.vmr)

-   3D Volume Tools Full Dialog Spatial Transf click â€œShow secondary
    VMRâ€

-   3D Volume Tools Full Dialog Coregistration click â€œShow transformedâ€

-   Align images manually: Coregistration Translation and Rotation (x,
    y, z)  
    Note: It may be easier if you load the TRF (3D Volume Tools Spatial
    Transf Load .TRFâ€¦) obtained from the same coregistration procedure
    of a previous session and starting coregistration of the current
    session from there

-   3D Volume Tools Spatial Transf Save .TRFâ€¦(e.g.
    *FirstTwoLettersOfMonkey\_Session*\_ ISO\_SAG\_TO\_
    *FirstTwoLettersOfMonkey\_SeparateSession*\_chamber\_alignment\_T2\_corrForTAL.trf)

-   3D Volume Tools Spatial Transf Transform .VMRâ€¦ save VMR (e.g.
    *FirstTwoLettersOfMonkey\_Session*\_chamber\_alignment\_corrForTAL.vmr)

<img src="media/image50.png" style="width:5.33333in;height:4.29003in" />

-   Create spherical VOI around Talairach coordinate (see section 15)

Create spherical VOI around Talairach coordinate
================================================

-   Open BVQX open VMR Change VMR Properties (header information) to
    1x1x1 voxel resolution and TAL (mm) space save VMR (e.g.
    *FirstTwoLettersOfMonkey\_Session*\_chamber\_alignment\_corrForTAL\_1mmTAL.vmr)

-   Open VMR (in TAL) 3D Volume Tools: Segmentation Draw with mouse:
    Enable, select 2D or 3D and size draw VOI (Ctrl + left click)
    Options Define VOI

<img src="media/image51.png" style="width:6.5in;height:5.21875in" />

-   Show VOI open Plugin Talairach Coordinate to Spherical VOIâ€¦ look up
    TAL coordinates of your VOI in 3D Volume Tools: 3D Coords enter TAL
    coordinates in Talairach Coordinate in the Dialog window â€œCreate a
    Spherical VOIâ€ set Radius (note that a radius of 1mm actually means
    radius of 1 voxel because header was changed) name VOI and VOI file
    name Start

<img src="media/image52.png" style="width:6.5in;height:5.43264in" />

-   NOTE: You need to make sure that the resulting Talairach coordinates
    of your VOI lie within the range of possible numbers that the Plugin
    can process (-68 â‰¤ X â‰¤ 68, -103 â‰¤ Y â‰¤ 69, -42 â‰¤ Z â‰¤ 76)