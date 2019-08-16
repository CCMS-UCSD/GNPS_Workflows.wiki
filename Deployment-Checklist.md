To test out a new release, here is a checklist to make sure we're doing it right for workflows that are tied to release cycles

1. Create a new release on GitHub, these will be incremented numerically
2. Remember the release number, update version in input.xml for workflows you are deploying to be "release_<version>"
3. Update tool.xml prefix for all tools found in the tool directory to be "<tool folder>/release_<version>/<actual tool>". For example for release 8, the scripts for molecular networking would be in metabolomicsnetsv2/release_8/scripts
4. Update the fab deployment script at the top with the VERSION tag to make sure to copy the tools into the correct location, this will copy the newest tools to "/data/cluster/tools/<tool folder>/release_<version>/<actual tool>"
5. Update the fab deployment script at the top with the VERSION tag to make sure to copy the workflow files into the correct location. Specifically, the workflow files will be copied into two locations, as the default and the specific version, for example, the workflow files for release 8 of molecular networking will go to "/ccms/workflow/metabolomics-snets-v2/" and "/ccms/workflow/metabolomics-snets-v2/versions/release_8"
6. Use fab to release to proteomics2
7. Run through all Jenkins Tests
8. Use fab to release to gnps and tag release
9. Run through all Jenkins Tests
10. Publish Release
11. Increment all version numbers in repo to make sure new code does not overwrite deployment code

Note, within the result.xml of your workflow, you should include a button that says "clone to latest version of workflow" which will simply link back to the workflow page with the workflow name with a specific version selected as "current". This will make sure to select the latest version of the workflow, whereas the clone button links back to the specific version that was cloned. 


## Versioning Behavior 

1. Cloning a workflow will default to the original version, example:

https://proteomics2.ucsd.edu/ProteoSAFe/index.jsp?task=42dd87f8ef8747aa8676c699cc1b0c11

If the version is not available, then the default workflow in the base directory will be chosen

2. Cloning a workflow to a specific version, example:

https://proteomics2.ucsd.edu/ProteoSAFe/index.jsp?task=42dd87f8ef8747aa8676c699cc1b0c11&params=%7B%22workflow%22%3A%22METABOLOMICS-SNETS-V2%22%2C%20%22workflow_version%22%3A%20%221.2.7%22%7D

3. Linking to a workflow, with a specific version, example:

https://proteomics2.ucsd.edu/ProteoSAFe/index.jsp?params=%7B%22workflow%22%3A%22METABOLOMICS-SNETS-V2%22%2C%20%22workflow_version%22%3A%20%221.2.5%22%7D

In the event the version is unavailable, it will default to the latest:

https://proteomics2.ucsd.edu/ProteoSAFe/index.jsp?params=%7B%22workflow%22%3A%22METABOLOMICS-SNETS-V2%22%2C%20%22workflow_version%22%3A%20%22current%22%7D
