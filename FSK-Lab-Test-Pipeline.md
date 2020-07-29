## FSK-Lab Testing pipeline

- 
## KNIME Integration Tests

,  performing a number of integration tests:
  - check, if new FSK-Lab build can be installed into KNIME 3.7.2 & KNIME 4.1.2
  - check, if existing FSK-Lab installation can be updated to newest one
  - a number of KNIME test workflows are executed to make sure, the new build still runs existing workflows & models
  - all checks are done for Windows (win32_x64) & Linux (x64)
  

- the KNIME test workflows for FSK-Lab are available here: https://dl.bintray.com/silebat/build_pipeline_test_wf
