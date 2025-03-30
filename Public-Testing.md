Welcome! We're opening up OpenStreetMap-NG for public testing and need your help to make it great. Your feedback is vital as we actively develop this new platform. Read on to see how you can contribute and potentially earn rewards.

## Important Notes

Before you jump in, please understand:

1.  **🚧 Test Environment:** You can access it at **[www.openstreetmap.ng](http://www.openstreetmap.ng)**. It's *separate* from the official OpenStreetMap.
2.  **🔒 Edits Stay Here:** Any changes you make on the test site **are NOT uploaded** anywhere else. Feel free to experiment, but please be respectful to other testers.
3.  **🎭 Use Fake Data:** This is a test environment. **DO NOT** use your real OpenStreetMap password, personal email (see point 4), or any real private information. Treat all data you enter as **publicly visible** and use test/fake information only.
4.  **📬 Receiving Emails:** Emails sent by the website (like account confirmations) won't arrive in your personal inbox. Instead, view all messages at the public mailbox webpage: **[mail.openstreetmap.ng](http://mail.openstreetmap.ng)**. During testing, you can use any proper email address and it will just work.
5.  **🔄 Periodic Resets:** The test site data (map, notes, accounts, etc.) will be reset periodically. Don't expect your edits or test account to be permanent.
6.  **👍 Disable Adblock:** Please disable your adblocker (if you have one) while testing. Ad blockers often prevent the site from sending useful diagnostic data back to us. Receiving this data is crucial for identifying issues and improving the project – which is the main purpose of this public test! We guarantee we are not serving any advertisements.
7.  **🎁 Earn Rewards:** We're offering **$5 bounties** (up to 100 testers) for quality feedback that leads to improvements, with an **extra $5 bonus** for the top 10 contributions! See bounty program details below.


## How to Access & Start Testing

1.  **Go to the Site:** Visit **[www.openstreetmap.ng](http://www.openstreetmap.ng)** (remember the `www.`).
2.  **Log In or Sign Up:** Use the special test account buttons on the login screen, or create a new test account (using fake info!). Remember to check **[mail.openstreetmap.ng](http://mail.openstreetmap.ng)** for the verification email if needed.
3.  **API Access (Optional):** For developers or advanced users, the API is available at **[api.openstreetmap.ng](http://api.openstreetmap.ng)**.

## A Note on Test Environment Performance

When testing, please keep the following context in mind:

* **Deliberately Limited Hardware:** The test server runs on intentionally less powerful hardware ([CloudFerro hmad.large](https://cloudferro.com/pricing/virtual-machines-vm-2/): 4 CPU threads, network-attached storage). This approach helps make performance bottlenecks more obvious during this testing phase.
* **Debug Mode is Active:** The application is currently running in a special 'debug mode'. This mode disables many performance optimizations in favour of gathering more detailed diagnostic information when errors occur. Later stages of the public test will run in the 'release mode', which will be faster.
* **Current Speed ≠ Final Speed:** Due to the hardware and debug mode, the performance you experience now is **not representative of the final production release.** The final version is expected to be significantly faster once deployed on production infrastructure with optimizations enabled. The underlying architecture is designed for high efficiency.

## What Feedback We Need

Please focus your testing on:

**✅ We Are Looking For:**

* **🐛 Bugs & Broken Features:** Things crashing or not working correctly? Tell us how to reproduce it (what clicks led to the problem?).
* **🐌 Performance & Visual Glitches:** Is any part of the site slow, unresponsive, or visually incorrect (e.g., layout issues, weird styling)?
* **♿ Accessibility Issues:** Problems using screen readers or keyboard navigation?
* **🛡️ Security Concerns:** See anything that looks like a security risk?
* **🗣️ General Feedback & Feature Thoughts:** What do you like? What's confusing?
* **💡 Improvement Ideas:** Your suggestions to make OSM-NG better.
* **🤝 Backwards Compatibility Issues:** (Mainly for developers) Does the API behave differently than the official OSM API?

**❌ We Are *Not* Looking For:**

* **Known Missing Features:** It's still in development; focus on what's *there*.
* **Low-Effort Reports:** "It's broken" isn't helpful without details!

## Submit Your Feedback

Choose the method that works best for you:

1.  **GitHub Issues:** This is our preferred way of tracking issues: **[https://github.com/openstreetmap-ng/openstreetmap-ng/issues](https://github.com/openstreetmap-ng/openstreetmap-ng/issues)**.
2.  **In-Site 'Report Issue' Button:** Best for reporting small problems directly from the relevant page. Find it always visible in the **bottom right corner**.
3.  **Discord Server:** Join our developer community on Discord to discuss issues and provide feedback directly: **[https://discord.gg/GM89hdjSCB](https://discord.gg/GM89hdjSCB)**.
4.  **Email:** Send details directly. Please see [my contact info](https://monicz.dev/#get-in-touch). Note that there will be delays in getting a response via email.


> [!IMPORTANT]
> To help us track contributions for the bounty program, please use a consistent identifier if you submit multiple reports. This could be the same email address (if using email or the optional field in the in-site reporter), the same Discord account, or the same GitHub account.

## Bounty Program

We value your time and effort!

* **Standard Bounty:** **$5** for quality feedback leading to tangible improvements (limit: 100 qualifying testers).
* **Bonus Bounty:** Extra **$5** (total **$10**) for the top 10 most valuable contributions.
* **Disclaimer:** This is a personal promise to show appreciation, not a legally binding contract. Rewards depend on our assessment of the feedback's impact.
* **Payouts:** Supported withdrawal methods are listed here: [Contributor Incentives/Withdrawal methods](https://github.com/openstreetmap-ng/openstreetmap-ng/wiki/Contributor-Incentives#withdrawal-methods).

---

Thank you again for helping us build a better OpenStreetMap experience. Happy testing 🦀!
