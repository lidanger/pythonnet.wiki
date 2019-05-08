Requirements for PR reviews to merge faster the existing and new pull requests:

* If the pull request is a small bug fix with tests, then only one (1) core developer review is necessary.
* If the pull request is a feature or significant change then at least two (2) core developers should review.
* If the pull request is from core developers only another (1) core developer review is required unless that reviewer suggests more reviewers.
* If the pull request is a small bug fix with tests, then this core developer (author of this fix) can merge this without any reviews.
* In the case of conflicts voting is going to be performed.
* More PR reviewers without commit rights should be added!
* Each release is going to have one release manager to manage which PRs should be included.


How to prepare pull request for merging to main branch by doing "squash" or "rebase" on it:

https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request

## Building, installing, and testing locally

These assume the working directory is the root of the repository.
To build and install to system python on windows, with VS2015:
- `python setup.py install`

With VS2017:
- `python setup.py install --xplat`

To run clr tests:
- `python -m pytest`

## How to bump version

Install `bumpversion` (`pip install bumpversion`) and then bump version with one of:

- `bumpversion patch`: `0.1.0` -> `0.1.1.dev0`
- `bumpversion release`: `0.1.1.dev0` -> `0.1.1`
- `bumpversion minor`: `0.1.1` -> `0.2.0.dev0`
- `bumpversion major`: `0.1.1` -> `1.0.0.dev0`
- `bumpversion dev`: `0.2.0.dev0` -> `0.2.0.dev1`
- `bumpversion release`: `0.2.0.dev1` -> `0.2.0`

This will update all relevant and needed `version` strings in the source code. No need to update versions manually!

## TODO

* Debugging (PTVS and PyCharm)
* Code style and configuring IDE
* git workflow
* Testing (embedded tests)
* Travis CI and Appveyor
* PYPI Releases
* Chocolatey and nuget
* Design and implementation notes
* Third-party dependencies



