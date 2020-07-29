## FSK-Lab Testing pipeline

Thes is an automated process to check if a new FSK-Lab build can be installed into KNIME without breaking functionality of existing workflows.

- The process is executed on a daily basis (CRON job) by [TRAVIS-CI](https://travis-ci.org/).
- The project containing the bash scripts for Travis are hosted by [Github](https://github.com/)
  - It is available here: https://github.com/RakipInitiative/nightly_deployment
- The testing process executes a number of **test workflows** that are available here: https://dl.bintray.com/silebat/build_pipeline_test_wf/

## KNIME Integration Tests
- check, if new FSK-Lab build can be installed into KNIME 3.7.2 & KNIME 4.1.2
- check, if existing FSK-Lab installation can be updated to newest one
- a number of KNIME test workflows are executed to make sure, the new build still runs existing workflows & models
- all checks are done for Windows (win32_x64) & Linux (x64)
  

