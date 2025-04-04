# Welcome to the metta-examples wiki!

***
***

01/08/2024
Installed dependencies for repo to run virtually online
[![Lint](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml)

Attempting to install Python3.10 using Github Workflow but getting this error:  
[![Python Package using Conda](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/python-package-conda.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/python-package-conda.yml)

Installed CodeQL to help idenitify code instabilities
[![CodeQL](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/github-code-scanning/codeql)

01/09/2024

[![Lint](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml)

But still having issues of Run Workflow button not appearing and only lint8 workflow runs when asked to run all workflows.  Copilot suggested I check all settings and permissions for Repo, Organization and Individual Profile -- which I did and I don't see anything hindering me running workflows or actions or a repo ruleset hindering a run...  Next, Copilot suggested I go to GitHub Support.  SMH 

(NOTE:  Here is the error at the bottom of the WorkFlow Actions page:
1 error
[Error](https://github.com/Violet-Site-Systems/metta-examples/actions/runs/12702683631/workflow)
No event triggers defined in `on`)  but in the file,  python-package-conda.ym there is an on:  trigger -- 

'on: 
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
   workflow_dispatch:
'

[![.github/workflows/python-package-conda.yml](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/python-package-conda.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/python-package-conda.yml)

01/22/2025
Updating Workfow File to correct paths, but encountering more issues 
[![.github/workflows/python-package-conda.yml](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/python-package-conda.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/python-package-conda.yml)

Updated to correct path and Workflow is working now: 
[![Lint](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml)

02/11/2025
[![Lint](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml)

04/04/2025
Corrected small syntax mistake and workflow for updating dependencies runs now.
[![Lint](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml/badge.svg)](https://github.com/Violet-Site-Systems/metta-examples/actions/workflows/lint.yml)