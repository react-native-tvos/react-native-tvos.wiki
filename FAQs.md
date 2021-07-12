# FAQs

- [Why is tvOS a fork and not a module?](#fork)
- [How many developers are using this?](#developers)
- [What is the fork and release process?](#release-process)
- [How do you programmatically select and focus a touchable?](#touchable-focus)
- [What are the different dimensions and scales of different TV devices?](#dimensions)
- [Will this repo support other TV devices (Roku, FireTV, etc.)?](#other-devices)
- [How do I convert an existing React Native project to work with the TV repo?](#conversion)

### <a name="fork">Why is tvOS a fork and not a module?</a>

The key difference between tvOS support in React Native, versus other out of tree platforms like Windows and web, is that tvOS shares almost all its native code with iOS. The tvOS-specific native code can be generally divided into these types:

Preprocessor directives in common Objective-C files to stub out code that won't compile on tvOS
Xcode project changes (or podspec additions) to exclude iOS-only features (like sliders and switches) from tvOS targets
tvOS-only files to implement basic functionality (RCTTVView, RCTTVEventHandler, etc.)
tvOS-only files to implement special features needed for some apps (RCTTVFocusGuideView, etc.)
Ideally, the core repo would have all the first three types of changes, and react-native-tvos could be a module that adds the special TV add-on features. However, the core team does not want to support tvOS there any more, and can't guarantee that the core repo will not be broken on tvOS at any given time.

(When I originally merged the tvOS changes, I added tvOS testing to the CI scripts run in open source; however, at the time, FB had a process that routinely merged changes only after running their own internal CI that didn't include tvOS.)

I could provide a tvOS module that would apply a giant patch to all the iOS files in core, but that would be a VERY large patch, probably very brittle to small changes in core, etc., etc.

So the best option I can see at the moment is running a fork, where I release versions based on specific core releases. The release notes for each tvOS version show exactly the commits applied on top of the base core release.

[See also the discussion here.](https://github.com/react-native-tvos/react-native-tvos/issues/11)

### <a name="developers">How many developers are using this?</a>

Issue [#15](https://github.com/react-native-tvos/react-native-tvos/issues/15) is a discussion where people may write about their React Native TV projects.

### <a name="release-process">What is the fork and release process?</a>

When upstream RN does a major release, I do the following:

- Fetch the upstream repo with all its tags
- Take the latest upstream release tag (e.g. v0.61.2), and create a base branch with those exact commits (e.g. branch-v0.61.2).  Then I make a new branch (e.g. tvos-v0.61.2) to start applying the tvOS-specific changes.
- Start cherry-picking all the tvOS changes from the previous release, in the same order.  Depending on what the core team has done, this can involve a lot of conflict resolution and adjustments and testing.
- Run the automated tests (`scripts/test-tvos.sh`).
- Cut a release tag and publish.

The above process guarantees that each major release of this repo starts with the exact commits in the corresponding release of react-native core.

For minor releases:

- Fetch the upstream repo with tags.
- Look at all the upstream commits between the latest react-native-tvos release and the current core release.
- Cherry-pick all those changes, in order, to the existing release branch (e.g. tvos-v0.61.2), which may have additional commits to fix bugs, etc.
- Run the automated tests.
- Cut a release tag and publish.

So minor releases are based on a previous minor release.

You can see this whole process by having a look at the release notes.

See also

- [Fork and release process (Issue #32)](https://github.com/react-native-tvos/react-native-tvos/issues/32)
- [Upgrade to 0.64.2 (Issue #188)](https://github.com/react-native-tvos/react-native-tvos/issues/188)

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

This is certainly possible.  Besides changes in `package.json` to pick up the TV version of React Native, the Podfile and Xcode projects for a react-native-tvos project are very different from those in RN core -- the Xcode project has additional targets for tvOS, and the Podfile has a separate section for the tvOS targets.

There are a couple of approaches you can take:

1. Take a look at the template files in this repo (e.g. package.json and Podfile) and copy over the relevant sections to your existing project. You would also have to manually add tvOS targets to your existing Xcode project.
1. Create a new tvOS supported project (see instructions for that in the README file in this repo). Then copy your code from the old project to the new one.

If you already have a very complex Xcode project, (1) might be best, but if this is a project you recently created using the react native CLI, and most of your code is Javascript, I'd recommend (2).

See [Issue #181](https://github.com/react-native-tvos/react-native-tvos/issues/181)