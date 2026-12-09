# Security

## Report a vulnerability

Use one of these two private ways:

- **GitHub.** Open the **Security** tab of this repository, then **Report a vulnerability**. This starts a private advisory that only you and I can read.
- **Email.** Send a message to **jakej985@gmail.com**.

Do not open a public issue for a security problem.

Put these facts in the report:

- What the problem is, and what a person could do with it.
- The app version. The release file name shows it, for example `GPS-Speedometer-v1.9.2-release.apk`. You can also read it in **Android Settings > Apps > GPS Speedometer**.
- Your Android version and your phone model.
- The steps that make the problem happen.
- Where the app came from: the Releases page, or a build of your own.

Please keep the report private until a fix is out. I answer as soon as I can, and I will tell you when the fix ships. I will name you in the release notes if you want that.

## What the app does with your data

- Trips, the speed limit cache and the diagnostics log stay on the phone.
- The app sends your position only to OpenStreetMap and its Overpass mirrors, to ask for the road data around you. It sends no account, no identifier and no trip history.
- Offline mode stops those calls.

The [Permissions](https://github.com/jakej985-rgb/GPS-speedometer/wiki/Permissions) page lists every permission and why the app asks for it.

## What is in scope

- A crash that another app on the phone, or a file you open, can cause.
- A way to read or change app data from outside the app.
- A way to make the app send data to a server that is not OpenStreetMap.
- A release APK with a broken signature, or a file that is not the one the workflow built.

## What is not in scope

- A crash or a wrong reading on its own, with no way for another app to cause it. Open a [bug report](https://github.com/jakej985-rgb/GPS-speedometer/issues/new?template=bug_report.yml) for that, not a security report.
- A speed limit that is wrong or missing in OpenStreetMap. The limit comes from OpenStreetMap, so report it there. See [Speed limit data](https://github.com/jakej985-rgb/GPS-speedometer/wiki/Speed-Limit-Data).
- A problem in Android itself.
- A test on a phone that you do not own.

## How a fix ships

A fix lands on `main` through a pull request with green checks, and the next release carries it with a higher version number. See [Releases](https://github.com/jakej985-rgb/GPS-speedometer/wiki/Releases).
