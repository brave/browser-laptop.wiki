- [I'm having a problem loading a website](https://github.com/brave/browser-laptop/wiki#im-having-a-problem-loading-a-website)

- [Contributing code or time](https://github.com/brave/browser-laptop/wiki#contributing)

- [Deep dive: technical documentation](https://github.com/brave/browser-laptop/wiki#deep-dive-technical-documentation)

- [Check out our development timeline](https://github.com/brave/browser-laptop/wiki/Brave-Development-Timeline)

- [Come join our community](https://community.brave.com/) :lion:

- [Read through our Frequently Asked Questions (FAQs)](https://github.com/brave/browser-laptop/wiki/End-User-FAQ)

*For other specific issues, see the navigation bar over here* =========>>

## I'm having a problem loading a website
If you're experiencing an error, let's try a few troubleshooting steps:

### Try going into Shields Down mode

1. Click the Brave logo in the top right to bring up the *Site Shield Settings* modal
2. Toggle the site from `Up` to `Down`
3. The page should reload itself (if it doesn't, refresh the page manually)

If this works and you don't want to leave shields off, consider turning them back on and then disabling features one at a time.  For example, [fingerprint protection](https://github.com/brave/browser-laptop/wiki/Fingerprinting-Protection-Mode) is a great feature, but it can cause problems with some websites.

### Check the development console
You can bring up the developer console to see if the page you're running has any JavaScript errors which are causing the page to fail.

* On Windows, you can bring this up with `F12`
* On macOS, you can bring the tools up with `Command+Option+I`

If you're using a dev channel build, you can open a console that will show application output (errors initializing electron, etc).  This can be brought up with `Shift+F8`.

### Let us know about it
There are always bugs creeping out there and we'll do our best job to address them :smiley: 

* Use the [issues tab here in GitHub](https://github.com/brave/browser-laptop/issues) to see if there's already an issue reported for the site you're having problems with. Since there are a lot of issues, you might find it handy to [filter based on the webcompat tag](https://github.com/brave/browser-laptop/issues?q=is%3Aissue+is%3Aopen+label%3Awebcompat).
* If there is already an open issue in GitHub:
  * Sometimes folks will describe a work-around. This might help you get back up and running!
  * use the new `Add your reaction` feature to give it a +1 or leave a comment letting us know. This helps us not only know about the issue, but how the problem impacts you.
  * consider sharing specific details- does the problem happen all the time? Are there any errors in the browser's developer console? Do you have a screenshot that might be helpful?

* If there is NOT an open issue in GitHub: 
  * Let's create an issue :smiley: Having an issue helps us become aware of the incompatibility so that we can start to look at understanding and fixing the issue.
  * When you create an issue, let's make sure we capture the following info
    * Version of Brave you're using (can be found in hamburger menu: `Help` > `About Brave`
    * Which OS you're using and which version (pro? 64 bit? for Linux, which window manager?)
    * Screenshots can be helpful

* If you'd rather contact us directly, you always have that option too
  * Use the built in Help menu (`Help` > `Report an Issue`) to describe your issue to us
  * Similar to reporting an issue, please try to include as many details as possible about your situation

## Contributing
We've got a great community and encourage everybody to help :smile:

### Help triage issues
  * One of the easiest ways to help is to [look through our issues tab](https://github.com/brave/browser-laptop/issues)
  * Does the issue still happen? Sometimes we fix the problem and don't always close the issue
  * Are there clear steps to reproduce the issue? If not, let's find and document some
  * Is the issue a duplicate? If so, share the issue that is being duplicated in the conversation

### Updating documentation
Documentation is extremely important. There are lots of areas we can improve:
* Having more clear or up-to-date instructions in our [README.md](https://github.com/brave/browser-laptop/blob/master/README.md).
* Updating the wiki pages here with helpful info

### Work on the code
  * The [repo's README.md](https://github.com/brave/browser-laptop/blob/master/README.md) has basic instructions on getting your development environment setup
  * Windows users will want to read the [Building on Windows](https://github.com/brave/browser-laptop/wiki/(setup)-Windows-build-guide) for specific details needed to get up and running
  * Check out the [troubleshooting page](https://github.com/brave/browser-laptop/wiki/Troubleshooting) if you get stuck
  * Once you're up and running, find an issue to fix
  * Check out our [contributors documentation](https://github.com/brave/browser-laptop/blob/master/.github/CONTRIBUTING.md) for helpful tips

## Deep dive: technical documentation
While detailed documentation is limited, we have a few great wiki entries which may help you understand the code-base and the behavior of Brave. Please feel free to edit them or add new pages as you learn more :smile: 

- [Overview of the siteDetail object](https://github.com/brave/browser-laptop/wiki/Overview-of-the-siteDetail-object)

- [How auto updates for Brave work on Windows](https://github.com/brave/browser-laptop/wiki/How-auto-updates-for-Brave-work-on-Windows)

- [Chromium Architecture](https://github.com/brave/browser-laptop/wiki/Chromium-Architecture)