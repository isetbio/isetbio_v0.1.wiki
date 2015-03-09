Before running any UnitTest-based validations users need to execute the `setIsetbioUnitTestPreferencesTemplate().m` file, which is found in the `$isetbio/validation` directory. Typically, this file needs to be executed only once.

There are two main types of validations:
* 'FAST' 
* 'FULL' 

Ground truth data for 'FAST' validations are part of the the isetbio repository. 
Ground truth data for 'FULL' validattions are not part of the isetbio repository but can be obtained by emailing either brainard@psych.upenn.edu or cottaris@sas.upenn.edu . To run 'FULL' validation runs, users should set the 

* `alternateFullDataDir`

field of the p-struct (in setIsetbioUnitTestPreferencesTemplate().m), so that it points to the location where the 'FULL' ground truth data set reside.

For more information about running UnitTest-based validations, please see https://github.com/isetbio/UnitTestToolbox/wiki