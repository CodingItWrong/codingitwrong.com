---
title: "The Costs of Mobile End-to-End Testing"
tags: [testing]
---

> *The following blog post was written as a draft in 2025 and was delayed from being published several times. Of course, a lot has changed in agentic software development since then. But since I still frequently reference the concepts in this post, I wanted to publish it for my reference and anyone else who might benefit. I haven't updated it for the AI software development age because, although coding agents change the tradeoffs, details haven't settled yet. Another development since this post was written was the release of the ["e2e" testing library](https://e2e.com/) -- I would recommend giving it a look.*

I’ve never found myself writing as many end-to-end tests in mobile application development as I do in web development, and I haven’t been sure why that is. After all, I tell myself I care a lot about testing. Is it because the mobile testing paths aren’t as well trod and I’m just following the trends? Do I not have the motivation to test unless the path is already laid out for me? On mobile does it make more sense to have a separate role/subteam to write end-to-end tests, and if so, why?

These are questions I’ve wondered about a lot, and if you’re a developer who values testing you might have had similar questions. On the other hand, if you’re a test automation professional you might have wondered why some developers want to write end-to-end tests themselves, when you know the specialized skills of your role can make these tests more effective.

Or if you’re in software development leadership you might be uncertain how to decide who will write end-to-end tests: the feature developers? A separate role or subteam of test automation engineers? Both? If both, how do the two relate?

This post is a summary of my thoughts on these questions. Because I haven’t worked as a test automation engineer I can’t speak from that perspective. What I can share is one way I’ve come to think about it, as a mobile developer who has worked on a number of projects across organizations.

## Definition
Testing terms are notoriously slippery, but for the sake of this article let’s define “end-to-end testing” to refer to tests against a running application that interact with it the way it’s interacted with in real use. For user interface applications, this involves automating user interactions like clicks, taps, and typing text, and checking what user interface elements are displayed on the screen. For web services, this involves sending in real HTTP requests and checking values in the responses.

This is in contrast to tests that operate at a lower level, exercising smaller portions of your code. For example, in a React application, you can test vanilla JavaScript/TypeScript functions by calling them directly from a test runner like Jest or Vitest. Testing individual UI components requires a component testing library like React Testing Library or React Native Testing Library.

For the sake of this article, I'll refer to tests as “end-to-end tests” whether they make calls to external systems or whether those calls are mocked. Either way, you’re testing one system “end-to-end.” I’ll mention mocking as one factor playing into the costs of testing different application types, but the overall assessments of this article stand whether you do or don’t use web service mocking.

## Benefits
Before we think about how end-to-end testing applies to mobile development in particular, let’s think about how it applies to software in general.

If you are building software, you will at least have the software development role on your team. Whether you’ll have a separate test automation role is more likely an open question, though. You may have already decided you’ll have that role, or you may not have the budget for it, or it may be up to you to make a case for it if you want it.

Regardless of the situation you’re in, one question often applies: can we find a way for developers to write end-to-end tests? Because if we can, there are benefits to doing so, regardless of whether or not we also have a test automation role.

When developers write end-to-end tests, they can be written at the same time as the code, which means the author has the context of the feature in their head. They will be able to write a test that better covers the core of the functionality with less effort. No coordination across two roles needs to happen: whether it’s one developer writing the code or two developers pairing, the code and tests can change in concert.

These tests will be part of the same pull request as the feature code. The first bit of feedback this can provide is by running the test on the PR and, if it fails, blocking merging. This is an automated way to ensure the test passes before manual review happens. If the test does pass, it can then be reviewed along with the application code to ensure that it’s accurate, easy to understand, and reliable. If changes are required to the test, the fact that they are happening closer to when the test was originally written means they will be quicker to fix than if the problem was caught later.

These benefits are not a new insight: they are often discussed under the concept of [shift-left testing](https://en.wikipedia.org/wiki/Shift-left_testing).

## Costs
Since there are benefits to developers writing end-to-end tests, to what extent can we get these benefits on a given project? It depends on the costs. The lower the cost (in time and effort) it is to write end-the-end tests, the more it’s a no-brainer to write them: even a little bit of benefit will help. But as the cost increases, we have to start thinking about whether we the benefit we’re getting is worth the cost.

So how much does it cost to write end-to-end tests? There are a few different costs:

- **Learning the test framework.** You need to learn the API for writing tests, the tooling that runs it, and any other supporting tooling.
- **Setting up test tooling in the app.** You need to get the test tooling actually configured and running within the application and its CI pipeline.
- **Initial writing of tests.**
- **The speed of running tests.** Slow tests are costly in terms of CI usage and time spent by the test author either waiting for the test or having to switch contexts when a test fails after they’ve moved on to something else.
- **Test maintenance.** You need to update the tests when the corresponding functionality changes, when they break due to changes in other parts of the app, and when flake (inconsistent failure) occurs.

These general categories of cost are the same whoever is writing the tests: developers or test automation professionals. But, as we’ll see, the way two roles handle those costs differs.

## Platforms
We’ve seen the types of cost to end-to-end testing, but how high are those costs? It varies significantly based on what kind of application you’re testing.

**Web service APIs** have a relatively low cost of end-to-end testing compared to other application types. At a basic level, their test tooling is straightforward: all you need is a test runner and a standard HTTP library. These tools are familiar to many developers, and setting them up is simple. Tests are straightforward to write because they make an HTTP request with certain inputs and assert on the response values. These tests tend to require little maintenance: flake is rare because the HTTP request/response cycle is synchronous, and breakage due to unrelated parts of the app is rare because web service endpoints tend to be stateless.

**Traditional server-rendered web applications** have a somewhat higher cost than APIs. Flake is still low because of the HTTP request/response cycle: when you’ve received a response, you know it isn’t going to change underneath you. But web applications tend to be stateful, so you need more complex test tooling that supports cookies, and it is more likely that a test will fail due to an unrelated part of the app. You don’t necessarily need to run in a browser, but if not, you need an API that can load web pages and interact with HTML elements, such as Ruby's Capybara testing library using its default `Rack::Test` driver. Some web frameworks like Ruby on Rails include end-to-end test tooling preconfigured in new applications, but other web application stacks will require the developers to do some setup.

Under **rich client-side web applications** let's include both single-page JavaScript apps and apps that use a hybrid server/client side model such as React Server Components. These apps have a higher cost than traditional server-rendered web apps. You will almost certainly need a way to run the tests in a real web browser. Your test tooling must handle the complexities of asynchronous user interfaces, where clicking a button can kick off an API request or timer that could take an indeterminite amount of time to return. This asynchrony can lead to race conditions where, depending on the speed of animations and network responses, the same test can succeed on one run on one computer and fail on another. One tool to help mitigate flake is mocking API responses to prevent failures due to server outages or inconsistent data. Another tool used by some frameworks such as Cypress is to run the test framework within the same browser context as your application, allowing a greater ability to control and understand the state of your application. Finally, your tooling can automatically rerun failing tests in case of flake, but this adds to the cost of CI usage and can mask flake unless you have tooling to report it. But none of these flake mitigation tools is perfect, and you will still need to give attention to detecting and correcting flake—even emerging out of the blue in a test that has run reliably in the past.

**Native mobile applications** have the highest cost for testing of all the application types we’ve discussed. Since they are asynchronous UIs just like rich web apps, they have the same possibilities for flake. Interacting with UI elements can be harder to set up and can break during upgrades because rather than the standards-based APIs of web browsers, each mobile platform has proprietary APIs that may not be documented, consistent, or exposed to test tooling. Mobile end-to-end tests tend to run slower than web tests—partially due to the prevalence of animations and swipe gestures, but also due to needing to give time to ensure actions’ results have taken place to attempt to mitigate flake. Mocking options are not built into any of the mobile end-to-end testing tools I’ve used, so mocking approaches are more indirect, more effort to write, and more liable to break as different parts of the application change. Finally, getting build and test tooling running on CI machines is more challenging than on the web: on any given CI platform, web browsers generally “just work,” whereas proprietary mobile development tooling may be unavailable, difficult to install, require custom configuration, or perform poorly.

## React Native
Now let’s zoom in to native mobile applications. End-to-end testing in mobile applications is always costly, but the costs may vary depending on what technology you use to build the application.

Professionally I have been focused on building mobile applications in React Native, so we’ll focus on tooling compatible with that framework—I can’t personally speak to other technologies such as Flutter or native SDKs from Apple and Google.

Apple and Google provide their own first-party user automation tooling, such as XCUITest for iOS and Espresso for Android. I haven’t heard of much effort into using them directly for React Native, probably because they use native technologies unfamiliar to most React Native developers, and you would have to write the tests twice.

The main end-to-end test frameworks I’ve worked with in React Native are Appium, Detox, and Maestro. Let's look at each in turn.

### Appium
The oldest of the three, originating in 2011. It is modeled after Selenium and built on top of WebDriver, a technology built for web testing. Appium has a large ecosystem of different tools that can be used together, but this entails the cost of learning this ecosystem to set up or maintain a tooling stack. It’s possible to write Appium tests in JavaScript, but since other languages can alternatively be used, not all examples you find online are written in JavaScript, requiring more work to understand and adapt these examples. Appium provides options for reusing code using patterns like [the Page Object pattern](https://martinfowler.com/bliki/PageObject.html), meaning you can build a toolkit functions that are tailored for your specific app, and when something in the application changes, you can change one function that fixes many different tests. But this toolkit you’ve built becomes something you need to take time to learn and understand to be able to work within it. Appium can run on any virtual or physical devices.

### Detox
First published in 2015. An all-in-one tool for React Native testing that allows writing tests in JavaScript (or TypeScript), which will be the most familiar to React Native developers. It’s a “gray box” testing framework in that it is built into test builds of your app and automatically synchronizes with network requests, animations, and other operations within your application to attempt to reduce flake. However, this technical integration means there are framework version dependencies: it can experience errors when new versions of React Native are released, and it isn’t officially supported the latest few version of React Native. It also has no official support for Expo, and now that the React Native core team itself recommends using a framework like Expo instead of using React Native directly, this introduces challenges for using Detox on the standard path. Detox can currently run on virtual devices and physical Android phones, but not physical iOS devices.

### Maestro
First published in 2020. An attempt to marry the simplicity of Detox with the black-box nature of Appium. Maestro tests are written in using a simple YAML-based API that is straightforward to learn. It’s possible to create reusable steps with Maestro, but it’s more challenging than with Appium. Like Detox tests, Maestro tests can currently run on virtual devices and physical Android phones, but not on physical iOS devices.

Maestro purports to help eliminate flake even though it isn’t integrated into your app, but in my use of Maestro this flake elimination hasn’t been perfect. I’ve had some challenges with an automatic double-tap functionality that they introduced to help make tests more reliable. On Android virtual devices, I’ve seen it frequently tap an element and then another element that appears at its same coordinates on the screen—even on fast development machines. There is not currently a way to turn this double-tap functionality for the whole test suite. The alternative is to add a `retryTapIfNoChange: false` option to every `tapOn` operation, but this takes away from the readability of the tests, and is easy to make a mistake and miss especially when copying `tapOn` commands from the Maestro Studio interactive tool. It’s possible that runing on an Android physical device would be more reliable, but this introduces challenges setting up on CI, especially cloud containers, as well as possible flake from persistent state on a physical device.

## Developer End-to-End Tests
Now that we’ve looked at all these tool options and their costs, we're ready to return to our original question: since we get benefits from developers writing end-to-end tests, how much benefit can we get on mobile given the costs?

For most React Native applications, I think Maestro is the best choice for an end-to-end test suite maintained by developers. Appium is too complex a stack to learn and maintain for developers you want focused on writing features. And Detox doesn’t support the latest Expo and React Native frameworks and with what it does support it’s more work to integrate.

Once you’ve selected Maestro as a tool, certain limitations come along with it, as we’ve discussed above:

- Your end-to-end tests are limited to **virtual iOS and Android devices and physical Android devices.**
- Because of the current Android double-tap issue, I’ve found that I **on Android virtual devices I can only run a simple smoke test.**
- On iOS, because of limited support for step reuse, you’re effectively limited to testing **major paths through the app**, not thoroughly testing all code and data edge cases.

Although these are significant limitations, these tests are still valuable. You’re getting assurance that your main functionality works on iOS, and that the app boots and runs on Android. And although you could mitigate some of those limitations with Appium or Detox, right now I don’t think the challenges are worth it for most developers.

If you don’t have a dedicated test automation role right now, Maestro tests give you significant coverage and confidence even with the limitations. Even if you get a dedicated test automation role later, it’s worth getting the test coverage you can until you have that role—and at many organizations you never know for *sure* if the role really will materialize.

And if you *do* have a dedicated test automation role, having a developer Maestro test suite still gives you the benefits of shifting some testing left, to get faster feedback.

### Test Automation Role End-to-End Tests
So how do dedicated test automation roles fit into all this? They provide a way to break out of the tradeoffs of mobile developer end-to-end testing.

Because I don’t work in test automation, I can’t make recommendations for how they should approach mobile testing, but what I can talk about is the possibilities a dedicated test automation role opens up for your team.

On the one hand, a dedicated test automation role might expand what you can test by using Appium: putting in the dedicated effort to learn it if they don’t know it already, set up the tooling, designing reusable code like Page Objects to allow more thorough testing of code and data edge cases, and monitoring the test suite over time to look for and address flake.

On the other hand, a dedicated test automation role might assess Maestro and find that it’s a good fit despite its limitations. They can put in the effort to design reusable steps even though they’re a bit more cumbersome in Maestro, defining test coding standards for reliability and review tests to ensure they’re followed, and addressing flake over time.

I’ve recommended against developers maintaining an Appium test suite, but that doesn’t mean developers shouldn’t write Appium tests at all. What I mean is, if a dedicated test automation role oversees Appium *tooling*, developers can write Appium *tests*. Most of the costs I listed at the start of this article are shifted onto the test automation role, and developers are provided with an Appium toolstack tailored to their application that “just works”—and when it doesn’t, the test automation role is available for support.

### Where do we go from here?
On the one hand, I've ended up making a pretty straightforward recommendation: React Native developers should prefer Maestro. But on the other hand, it’s not an easy choice: every option is fraught with tradeoffs. On mobile, the testing paths are not well-trodden.

What I hope this article provides is some perspective and encouragement. If you’re not sure why you or others aren’t writing as many end-to-end tests on mobile compared to the web, I hope the costs we’ve laid out show why. This should encourage you that if you encounter friction while setting up mobile end-to-end tests, that doesn’t mean you’re doing it wrong—it’s unavoidable.

Every project team needs to decide for themselves the right testing strategy among manual testing, end-to-end automated tests, and lower-level tests. But I hope you now feel equipped with a bit more information and confidence to explore React Native end-to-end testing.

*Thank you to Ross Brandes and Ryan Bigg for review and input into this post.*
