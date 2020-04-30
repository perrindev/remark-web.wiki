## BUILDING REMARK

(required for Windows/OSX)
- git cli
- nodejs
- yarn

(if compiling for OSX)
- requires OSX
- xcode
- brew (to install yarn)
- apple developer account
- xcode cli tools (can be got from developer.apple.com)

### 1 - install above dependencies

### 2 - clone required repositories
    - https://github.com/perrindev/remark.git
    - https://github.com/perrindev/matrix-react-sdk.git
    - https://github.com/matrix-org/matrix-js-sdk.git

### 3 - install/link repositories
    - cd into matrix-js-sdk
    - run `yarn link`
    - run `yarn install`

    - cd into matrix-react-sdk
    - run `yarn link`
    - run `yarn link matrix-js-sdk`
    - run `yarn install`

    - cd into remark
    - (optional, not default as of 3/11 - to use spell check build) run `git checkout spellcheck` then `git pull`
    - run `yarn link matrix-js-sdk`
    - run `yarn link matrix-react-sdk`
    - run `yarn install`
    - run `cp config.perrin.json config.json`

### 4 - set up developer credentials (skip to step 5 if not using OSX)
    - the password for the apple developer ID must be set up in the keychain
        - open keychain access
        - goto File > New Password Item
        - name the new password NOTARIZE_CREDS, set the user to the email of the developer account being used, supply that account's password
        - open the new keychain item after creating, click on 'access control'
        - 'altool' needs to be listen here. add it by:
            - find the path to altool by running `xcrun -find altool`
            - open the path to this file in explorer
            - click + in the keychain access control window
            - when the finder window pops up, drag the altool item from the first finder window into this one, this will set the path to altool
            - click 'add'
            - click 'save changes'

### 5 - build application
    - cd into remark
    - (OSX only) before building, we will want to set the 'NOTARIZE_APPLE_ID' variable (assuming it has not been set globally)
    - (OSX only) run `export NOTARIZE_APPLE_ID=<developer.email>`
    - (OSX only) test the variable by running `echo $NOTARIZE_APPLE_ID`, which should print out the developer email you set it to
    - NOTE: as of writing these instructions, the app fails to verify after building. This is normal right now and should not prevent the package from building.
    - NOTE: all packages will be exported to the 'remark/electron_app/dist' folder
    - to build for windows, run `yarn build:electron:windows`
    - to build for osx, run `yarn build:electron:macos`
