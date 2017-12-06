

### Requirements for packagers
Everybody needs their own accounts in each system: 
1. github
1. appveyor
1. travis
1. bintray

### Where to get templates
https://github.com/bincrafters/conan-templates

### General package workflow
1. Get a Conan recipe setup under your own github account
1. Use Bincrafters standard branch naming convention (testing/x.y.z)
1. Get help from the team via PR's to your own github account
1. Add Bincrafters standard CI recipes and scripts
1. Activate the repo in your own appveyor and travis 
1. Setup publishing to your own Bintray account
1. Once working and verified, create the equivalent repo in Bincrafters
1. Add the Bincrafters repo as a git remote and push
1. Have solvingj enable travis and appveyor on the repo 
1. Get Bintray credentials added in CI: [See This Card](https://trello.com/c/DkTGOghM)
1. Once the package appears on Bintray, add the metadata via Bintray UI
1. To make a contribution to a project, you must fork it and submit a PR

