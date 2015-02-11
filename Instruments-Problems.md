Documentation of Instruments problems

- [Issues](https://github.com/appium/appium/issues?q=is%3Aissue+instruments)

Problem | Workaround
     :--|:--
Frequently crashes on startup | Retry starting instruments multiple times
Frequently crashes during test execution | Retry tests multiple times
Consumes 100% CPU and hangs | End the instruments process after every test
Duplicates elements | Sometimes you can filter by visible, appium has limited dedupe
Unable to find certain elements | No known work around
Always sleeps 1 second every command | Swizzle out method on iOS simulator, physical devices have no work around
Impossible to fix instruments bugs | Use KIF/calabash-ios/ios-driver that don't rely exclusively on instruments
Large differences between iOS/Xcode versions | No known work around. Complexity passed on to end user.
Instruments leaks memory | No known work around