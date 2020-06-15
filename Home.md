# Gym Partner Web Client Wiki

## About

This is the web client for the Gym Partner project. It's a React 16.12 single-page application whose purpose is to provide a web browser interface for Gym Partner, and properly communicate with the Gym Partner API as its back-end.

The other two applications involved in the Gym Partner project can be found here:
* [Gym Partner API repository](https://github.com/coped/gym-partner-api)
* [Gym Partner Android repository](https://github.com/coped/gym-partner-android)

## Setting up locally

Be sure to have a recent version of [Node.js](https://nodejs.org/en/), [npm](https://www.npmjs.com/get-npm), and [yarn](https://yarnpkg.com/) installed.

1. Navigate to your desired directory and clone this repository using the command `git clone git@github.com:coped/gym-partner-web-client.git`.
2. Navigate into the app's root directory and install the necessary dependencies with `yarn install`.
3. Run the app locally on your machine using `yarn start`

And now you have the Gym Partner web client running locally on your machine! You can visit it at `http://localhost:3000`.

### For testers:

This app uses the [Mock Service Worker](https://github.com/mswjs/msw) API mocking library for testing purposes. This requires the tester to have a setting enabled on their browser that updates their service workers on each reload, to ensure the browser is working with up-to-date logic. Read about this topic on [Mock Service Worker's documentation](https://redd.gitbook.io/msw/getting-started#update-on-reload).

## Contributions
If you'd like to make a contribution, open an issue or a pull request with a good explanation of your changes, and we can have a discussion from there.

## Contact
If you have any questions or concerns, feel free to send me an email at **dennisaaroncope@gmail.com**.


