# FSK-Lab Test workflows
These workflows are part of the FSK-Lab Test Pipeline. They use the [KNIME Testing Framework](https://www.knime.com/blog/enter-the-era-of-automated-workflow-testing-and-validation) to make sure, that workflows already in use are not compromized by potential errors in new FSK-Lab builds. 
The test workflows are executed by [Travis-CI](https://travis-ci.org/), both in a Linux & Windows environment.

### Location
- The workflows are currently hosted by bintray and are available here: [build_pipeline_test_wf](https://dl.bintray.com/silebat/build_pipeline_test_wf/).


### Structure & Constraints
- Workflow must be compatible to KNIME 3.7.2 & KNIME 4.1.2
- Self contained:
  - The Workflow needs to contain every resource file within itself.
  - All paths to resource files need to be relavive ([KNIME protocol](https://www.knime.com/knime-introductory-course/chapter2/section1/absolute-and-relative-paths-knime-protocol))
- Comparison to an expected result:
  - The workflow needs to have a result that can be validated (e.g. metadata table, image plot, file)
  - The validation is done by using the KNIME Testing Framework nodes (e.g. "Table Difference Checker")
  - The validation is against an already existing result (e.g. a previously created table)
  - The already existing result needs to be available within the workflow
- Output:
  - If the workflow produces the expected result, it will create a file "output.table".
  - The existence of this file is evidence of the successful test.


## Guide to create the Test Workflow

![Basic Test Workflow](https://user-images.githubusercontent.com/38949263/88805241-2e084f80-d1af-11ea-915f-1e47745535e2.PNG)

- **Annotation** (yellow):
  - The Test Workflow needs to have an annotation that explains its basic function and purpose.
- **Original workflow** (blue):
  - The part of the workflow, that creates the output that needs validation.
  - All external files or resources need to be available to the workflow.
- **Control table** (green)
  - The table containing the expected output of the original workflow
- **Comparison** (red)
  - Comparing the created output with the expected output
  - If comparison is successful: write file "output.table" to the base workflow directory.
