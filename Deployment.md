### Deploying
  **Please Be Cautious, this part should be done by someone who is knowledgeable in deploying, as these steps are for pushing changes to _LIVE_ website**
  
  1. Ensure you are added to Firebase Console
  2. Make sure there has been testing on changes
  3. Keep track of a changelog for release with Feature adds or changes and a separate section for bug fixes
  4. Make sure on machine that you have latest pull from master
  5. To deploy changes ``` firebase deploy ```
  6. Wait and ensure website received deployment
  7. Create new release in Github with Changelog as description
  8. Make sure version number follows [semantic versioning guidelines](https://semver.org/) | Major version, Minor version, Patch version
  9. Publish release

  **There is still some things that can make the deployment process easier and automated, should be looked into.**

### Deprecated
As of right now this process is deprecated, deployment has been made automated through GitHub Actions. A test site will be built when a PR is created with the changes on the PR, this should be used for testing. Once the PR is approved and merged then it will automatically deploy to the live site so there is no need for this previous process unless GitHub Actions is not working properly. If this is the case contact Christian Sheridan. For documentation and auditing purposes, please perform steps 7-9 as to keep the site up to date.