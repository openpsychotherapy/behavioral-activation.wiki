## Building

### Preparation
Building the application requires you to have [Node](https://nodejs.org/en/) and [Expo CLI](https://expo.io/tools#cli) installed.
To get started simply clone the repo, open a terminal at project root and run `npm ci` to install all dependencies.
You can now choose to build either a development build or an archive.


### Development

To build an interactive development version of the application run `npm start` in the project root.
This will build and launch an interactive version of the application that is accessible as either
a website or an Android/iOS app through [Expo Go](https://expo.io/tools#client).

### Building archive

To build an Android package or iOS archive run either `expo build:android` or `expo build:ios` in the project root.
This will open a prompt where you will be required to login to an expo account that will be responsible for the build.

**Note:** If you're the publisher of the application remember that `expo build` will run `expo publish` automatically if the build succeeds.

When the build is done the package or archive will be available on your Expo account through the link given by Expo CLI.
For more build options please check out the Expo [documentation](https://docs.expo.io/distribution/building-standalone-apps/#3-start-the-build).