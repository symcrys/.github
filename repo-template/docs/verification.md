# Verifying a change

Run before a pull request is handed over, and report the result in the pull request. After a failure,
re-run what failed.

## 1. Checks

<Commands: types, lint, tests, build.>

## 2. Operate the app in a browser

Build, serve, and use what the change touches, as a user would:

- English and German, switching in both directions;
- light and dark;
- tablet (landscape and portrait) and phone width;
- with the keyboard;
- offline: load once, cut the network, reload;
- the browser console stays free of errors.

## 3. Report

What was run, with the result; what was operated, with screenshots where the look changed; what was
not checked (for example real devices).
