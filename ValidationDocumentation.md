Before running any UnitTest-based validations users need to configure certain options for the isetbioValidation project. This is done by adapting the `setIsetbioUnitTestPreferencesTemplate().m` file found in $isetbioRoot/validation.

The following fields need to match your local isetbio configuration:
* clonedWikiLocation
* clonedGhPagesLocation

There are two main types of validations: 'FAST' and 'FULL'. Ground truth data for 'FAST' validation are part of the the isetbio repository. Ground truth data for 'FULL' validattions are not part of the isetbio repository but can be obtained by emailing either brainard@psych.upenn.edu or cottaris@sas.upenn.edu . Users should update the 
* alternateFullDataDir
field to point to the location where the 'FULL' ground truth data set reside.

For more information about running UnitTest-based validations, please see https://github.com/isetbio/UnitTestToolbox/wiki