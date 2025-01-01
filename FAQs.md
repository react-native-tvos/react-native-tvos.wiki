# FAQs

- [What is the meaning of acronyms like RNTV, RN core, etc.?](#acronyms)
- [Why is RNTV a fork and not a module?](#fork)
- [How many developers are using this?](#developers)
- [What is the RNTV release process?](#release-process)
- [How do you programmatically select and focus a touchable?](#touchable-focus)
- [What are the different dimensions and scales of different TV devices?](#dimensions)
- [Will this repo support other TV devices (Roku, FireTV, etc.)?](#other-devices)
- [How do I convert an existing React Native project to work with the TV repo?](#conversion)

### <a name="acronyms">What is the meaning of acronyms like RNTV, RN core, etc.?</a>

- *RNTV*: Equivalent to "React Native for TV", and refers to the [`react-native-tvos` package](https://github.com/react-native-tvos/react-native-tvos) maintained here.
- *RN core*: Refers to the [original `react-native` package](https://github.com/facebook/react-native) from which this repo is forked.
### <a name="fork">Why is RNTV a fork and not a module?</a>

The key differences between TV support in React Native, versus other out of tree platforms like Windows and web, are:

- TV shares almost all its native code with mobile. iOS and tvOS have over 90% of their code in common, and similarly for Android mobile and Android TV.
- Unlike other RN repos supporting a single out of tree platform (e.g. MacOS, VisionOS, Windows), the TV repo supports several (iOS, tvOS, Android mobile, and Android TV)
- Because Android TV requires native Java and Kotlin file changes, RNTV must publish its own Android Maven artifacts under a different namespace than the one used by RN core

For these reasons, it is still simpler at this time for developers to use this repo in place of RN core, instead of adding it as an additional dependency on top of RN core.

### <a name="developers">How many developers are using this?</a>

It is difficult to know exactly how heavily RNTV is used. However, based on [download statistics](https://rn-versions.github.io/), usage appears to be roughly comparable to usage of other platforms like MacOS and Windows.

Issue [#15](https://github.com/react-native-tvos/react-native-tvos/issues/15) is a discussion where people may write about their React Native TV projects.

### <a name="release-process">What is the RNTV release process?</a>

When upstream RN does a major release, I do the following:

- Fetch the upstream stable branch with all its tags (e.g. 0.77-stable) and create a base branch in the RNTV repo (e.g. branch-v0.77.0).
- Create a new maintenance branch for the TV releases for that major version (e.g. tvos-v0.77.0).
- Start cherry-picking all the tvOS changes from the previous release, in the same order.  Depending on what the core team has done, this can involve a lot of conflict resolution and adjustments and testing.
- If the merge has too many conflicts, it is sometimes necessary to combine all TV-specific changes into a set of patch files, and carefully apply those patches manually.
- Use the [RNTV EAS CI project](https://github.com/react-native-tvos/react-native-eas-ci) to check that unit tests pass, cut a release branch, and build RNTester artifacts for testing.
- Once testing looks good, the CI project is again used to actually create and publish the RNTV-specific Android Maven artifacts, and create NPM tar archives for manual publication to NPM.

The above process guarantees that each major release of this repo starts with the exact commits in the corresponding release of react-native core.

For minor releases:

- Merge any upstream changes in their stable branch to the corresponding TV maintenance branch
- Use the [RNTV EAS CI project](https://github.com/react-native-tvos/react-native-eas-ci) to check that unit tests pass, cut a release branch, and build RNTester artifacts for testing.
- Once testing looks good, the CI project is again used to actually create and publish the RNTV-specific Android Maven artifacts, and create NPM tar archives for manual publication to NPM.

So minor releases are based on a previous minor release.

You can see this whole process by having a look at the release notes.

### <a name="touchable-focus">How do you programmatically select and focus a touchable?</a>

Use the `hasTVPreferredFocus` property.

See [Issue #87](https://github.com/react-native-tvos/react-native-tvos/issues/87) for an extended discussion.

### <a name="dimensions">What are the dimensions and scales reported by different TV devices?</a>

Apple TV reports dimensions of 1920 x 1080, with scale factor dependent on which Apple TV device is being used.  Android TV reports 960 x 512 with a scale factor of 2. See also these discussions on how to handle different screen dimensions in React Native:

- [Stack Overflow discussion](https://stackoverflow.com/questions/60745363/how-do-i-handle-scaling-issues-in-a-react-native-app-between-tvos-and-android-tv)
- [Issue #111](https://github.com/react-native-tvos/react-native-tvos/issues/111)


### <a name="other-devices">Will this repo support other TV devices (Roku, FireTV, etc.)</a>

See [Issue #122](https://github.com/react-native-tvos/react-native-tvos/issues/122) for a discussion on this, including info from the author of [the Renative project](https://renative.org/)

### <a name="conversion">How do I convert an existing React Native project to work with the TV repo?</a>

If the existing project is an Expo project, you should follow the [Expo TV documentation](https://docs.expo.dev/guides/building-for-tv/).

Instructions for other non-Expo projects will be added here shortly.

