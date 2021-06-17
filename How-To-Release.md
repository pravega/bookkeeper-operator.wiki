The steps for preparing for a new release are the following:

# Create a Release on the GitHub
On the GitHub repository page, go to releases and create a new draft. On the draft:
* Mention Tag Version (e.g. v0.1.3)
* Mention Release title (e.g. 0.1.3)
* Describe the changes went into this release in terms of bug fixes and fetaures
* Select the `This is a pre-release` if you are making a Release Candidate
* Click `Publish Release` after reviewing the changes
Once the release is created, a new git tag will be automatically created.
# Publishing images on the docker hub
* Clone the repository and checkout to master branch(https://github.com/pravega/bookkeeper-operator.git)
* `git pull origin master`. Make sure that latest commit is in sync with master.
* Make sure all the docker images are deleted from your system
* Execute `make build` command
* Tag the image (e.g. pravega/bookkeeper-operator:0.1.3) If it is a stable release, tag the same image as latest as well.
* Push the image to docker hub and ensure that image is visible in Dockerhub
# Publishing Helm charts
* For releasing helm charts, follow the instructions mentioned in https://github.com/pravega/charts/wiki/How-to-Release
* Ensure that charts are updated with correct image tag that is published in docker hub(e.g. pravega/bookkeeper-operator:0.1.3)


