The automated tests rely on the GitHub action system and are configured in the workflow file [`.github/workflows/build_and_test.yml`](https://github.com/google-research/kubric/blob/master/.github/workflows/build_and_test.yml).

The workflow first builds the kubruntu docker image and uploads it to [dockerhub](https://hub.docker.com/repository/docker/klausgreff/kubruntu) as `klausgreff/kubruntu:SHA` where SHA is the hash of the current commit. If the build is triggered by a push to the main branch (not just a PR) then the image is also tagged as `klausgreff/kubruntu:latest`. 
The second job then uses that container to run the automated tests which consist of (very basic) linting using `flake8` and the unittest as run by `pytest`. This job also uploads the test-coverage statistics to [codecov.io](https://codecov.io/github/google-research/kubric).




