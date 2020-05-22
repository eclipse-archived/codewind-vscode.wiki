# Changelog

## 0.12.0 (May 2020)
- Remote Container Shell
    - Remote/Kubernetes projects now have the Open Container Shell action available.
        - The user must have kubectl or oc installed locally.
        - The current kubectl context must point to the cluster with the Codewind instance.
        - The user must be logged in, have permissions on that cluster to run kubectl exec into the Codewind application pods.
    - https://github.com/eclipse/codewind/issues/822
- Codewind projects that are also VS Code workspace folders are now removed from the workspace when the project is deleted.
    - https://github.com/eclipse/codewind/issues/2662
- Add a warning when no template sources are enabled, and fix a bug when creating a project with no template sources enabled.
    - https://github.com/eclipse/codewind-vscode/pull/563
- Improve error message when trying to restart a project in an invalid state.
    - https://github.com/eclipse/codewind-vscode/pull/568

### Bugfixes
- Fix a problem with a connection getting stuck in a loop trying to log in with the wrong credentials, if created with incorrect credentials.
    - https://github.com/eclipse/codewind-vscode/pull/566
- Show a progress message if the cwctl build.properties message takes unexpectedly long
    - https://github.com/eclipse/codewind/issues/2610
- Fix broken links in welcome page
    - https://github.com/eclipse/codewind/issues/2843
- Fix a problem where Local Codewind could wrongly report it was still running if Docker quits while Codewind is open
    - https://github.com/eclipse/codewind/issues/2840

## 0.11.0 (April 2020)
- The Codewind extension has gone on a diet, and should now download and activate significantly faster.
  - Reduced extension size from 76.7MB in VS Code and 38.5MB in Che to 1.6MB in both cases (a reduction of 98% !)
  - The cwctl and appsody binaries are now fetched from the internet when the extension is activated for the first time,
      or if there is a new cwctl version that matches the extension version (after the release, users will only have to download both binaries one time, since there will be no updates)
      - https://github.com/eclipse/codewind/issues/1060
      - https://github.com/eclipse/codewind-vscode/pull/506
  - The extension is now bundled through Webpack which reduces the number of JavaScript files loaded from ~2000 to ~100
    - VS Code and theia should activate (load) the extension significantly faster.
    - https://github.com/eclipse/codewind/issues/2280
    - https://github.com/eclipse/codewind-vscode/pull/536
- Image registries can now be managed on the local connection.
  - This means projects can now be created locally that have to pull from private image registries.
  - There is no ‘push registry’ for the local connection, because the images are managed by docker for desktop and never leave the user’s machine.
  - https://github.com/eclipse/codewind/issues/1306
  - Outstanding bug: https://github.com/eclipse/codewind/issues/2588
- Appsody projects no longer show a build status, since it was misleading. Appsody projects do not have a “build” phase.
  - https://github.com/eclipse/codewind/issues/2052

### Bugfixes
- Fix webview font not loading on some systems
  - https://github.com/eclipse/codewind-vscode/pull/507
- Remember last used directory after creating or adding a project
  - https://github.com/eclipse/codewind/issues/2413
- Fix project name and registry namespace input boxes not grabbing keyboard focus
  - https://github.com/eclipse/codewind/issues/2330
