# FAQs

- [[Why is tvOS a fork and not a module?|#fork]]
- [[How many developers are using this?|#developers]]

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

#15

### What is the fork and release process?

#32

### How do you programmatically select and focus a touchable?

#87

### What are the dimensions and scales reported by different TV devices?

#111

### Will this repo support other TV devices (Roku, FireTV, etc.)

#122

### How do I convert an existing React Native project to work with the TV repo?

#181