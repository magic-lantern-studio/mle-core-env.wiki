The mle-core-env repository has three GitHub Actions workflows that act on all of the Magic Lantern repositories. They are only started manually; none of them runs on a push.

| Workflow | What it does |
|----------|--------------|
| [Build All CI](#build-all-ci) | Runs the Continuous Integration builds of all the repositories, in build order |
| [Run All Unit Tests](#run-all-unit-tests) | Runs the unit tests of all the repositories |
| [Generate All Docs](#generate-all-docs) | Generates the API reference pages of all the repositories again |

The repositories, in build order, are: mle-core-util, mle-core-math, mle-core-dwp, mle-core-dpp, mle-core-mlert, mle-parts, mle-atk, mle-loaders, mle-players and mle-titles.

# Starting a Workflow

On the [Actions page](https://github.com/magic-lantern-studio/mle-core-env/actions), select the workflow and choose **Run workflow**. With the [GitHub CLI](https://cli.github.com/):

~~~~~
gh workflow run build-all-ci.yml --repo magic-lantern-studio/mle-core-env
gh workflow run run-all-unit-tests.yml --repo magic-lantern-studio/mle-core-env
gh workflow run generate-all-docs.yml --repo magic-lantern-studio/mle-core-env
~~~~~

# Access Token

The token that GitHub gives a workflow only acts in the workflow's own repository. These workflows act in other repositories, so they need a personal access token, saved as the secret `MLE_WORKFLOW_TOKEN` of mle-core-env (**Settings > Secrets and variables > Actions**). A fine-grained token needs access to all of the repositories listed above, with these repository permissions:

| Permission | Needed by |
|------------|-----------|
| Actions: Read and write | Build All CI, Run All Unit Tests |
| Contents: Read and write | Generate All Docs |

A fine-grained token expires. When it does, create a new one and update the secret. Never commit a token to a repository.

# Build All CI

Workflow: [build-all-ci.yml](https://github.com/magic-lantern-studio/mle-core-env/blob/master/.github/workflows/build-all-ci.yml)

It runs the Continuous Integration builds of the repositories one after another, in build order, so that each build uses the artifacts that the one before it has just made.

* For each repository, it starts the Ubuntu 24.04 and the Windows (Visual Studio 2022) builds, which run at the same time, and waits for both.
* It stops at the first repository that fails. The repositories after it are not built.
* The log has a link to each run that it started.

A successful Ubuntu build also starts the unit tests of its repository.

# Run All Unit Tests

Workflow: [run-all-unit-tests.yml](https://github.com/magic-lantern-studio/mle-core-env/blob/master/.github/workflows/run-all-unit-tests.yml)

It starts the Ubuntu 24.04 unit tests of all the repositories at the same time, waits for all of them, and fails if any of them failed. The log has the result of each repository and a link to its run.

The tests use the newest Continuous Integration build of each repository. To test builds that are current, run Build All CI first and wait for it to finish.

# Generate All Docs

Workflow: [generate-all-docs.yml](https://github.com/magic-lantern-studio/mle-core-env/blob/master/.github/workflows/generate-all-docs.yml)

It generates the API reference pages of the repositories from the sources on their default branches. Each repository has its own job, so a failure in one doesn't stop the others.

* A job runs `doxygen/generate.sh` of the repository's `gh-pages` branch.
* If the pages changed, it commits and pushes them, and GitHub Pages publishes them.
* It fails if a file that the generator lists is missing from the sources, or if the pages contain paths of the runner.

The generator only knows the headers and sources that it is told about. A new directory or file may need to be added to `doxygen/Doxyfile` (or `doxygen/*.cfg`) on the `gh-pages` branch of its repository.
