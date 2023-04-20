1. Choose "[Manual Release](https://github.com/make-software/casper-wallet/actions/workflows/ci-cd-manual.yml)" in the Action tab.
2. Click on "Run workflow."
3. Choose and define:
-  branch 
-  version of the Casper Wallet 
-  action of release (one of: upload, publish, testers)
    
   | Action    | Description                                                                     |
   |:----------|:--------------------------------------------------------------------------------|
   | `upload`  | uploads zip file to developer console; manual publish from console is required  |
   | `publish` | uploads zip file and submits publish request automatically                      |
   | `testers` | uploads zip and requests publish to testers (unavailable for public extensions) |
4. Launch workflow.