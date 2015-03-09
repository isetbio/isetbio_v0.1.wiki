Before running any UnitTest-based validations users need to execute the `setIsetbioUnitTestPreferencesTemplate().m` file. Typically, this needs to run only once.

There are two main types of validations: 'FAST' and 'FULL'. Ground truth data for 'FAST' validation are part of the the isetbio repository. Ground truth data for 'FULL' validattions are not part of the isetbio repository but can be obtained by emailing either brainard@psych.upenn.edu or cottaris@sas.upenn.edu . To run 'FULL' validation runs, users should update the 

* `alternateFullDataDir`

field in setIsetbioUnitTestPreferencesTemplate().m so that it points to the location where the 'FULL' ground truth data set reside.

For more information about running UnitTest-based validations, please see https://github.com/isetbio/UnitTestToolbox/wiki