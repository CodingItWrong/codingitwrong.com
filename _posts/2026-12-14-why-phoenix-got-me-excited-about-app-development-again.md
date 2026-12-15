---
title: Why Phoenix got me excited about app development again
tags: [phoenix]
---

Over the years I've made a number of moves between different frameworks to use to build my personal apps. I’ve gone between Ruby on Rails, UIKit, React SPAs, and React Native including Web support. But lately I’ve landed on Phoenix with LiveView, and it’s been so appealing I’ve rewritten my three main side projects in it. Here’s a detailed breakdown of what’s so appealing to me about it.

First, what this blog post is not:

- I'm not trying to convince everyone or anyone to use Phoenix. I’m just laying out what works for my use case; I don’t know yours.
- I'm not saying that Phoenix is all upsides and no downsides. I’ve put frameworks on a pedestal in the past, but there are always or almost always tradeoffs. This article isn't a detailed analysis of the tradeoffs, although at the end I mention a few cases when I might not reach for Phoenix.
- I'm not trying to start an argument. I’m very interested to hear anyone’s experience or analysis, but not looking for a debate.

## Avoiding Major Problematic Associations

I thought about putting this section last, but really this was the main impetus for me to reconsider the technologies I was building on. For my side projects I want to be able to believe in the technology I'm building on. I don't need to put it on a pedestal, but I would like to not feel uncomfortable using it. And I would like to not have to wish for the success of a company whose values I disagree with.

I don't want my framework to depend on Meta, which has a tremendous history of surveillance and human rights abuses. Although React is now officially maintained by the React Foundation, I don't think this was intended to or will result in a reduction of influence by Meta.

I don't want it to depend on Vercel, which is backed by venture capital and is therefore incentivized to capture as much money as possible. This includes the continuing challenges of hosting Next.js apps off of Vercel's services: although the OpenNext project exists to host elsewhere such as Cloudflare, there are still challenges that incentivize hosting on Vercel.

I don't want it to depend on Apple, which despite some privacy benefits still has scanned email attachments, allows Siri AI to read whatever is on the screen and send it to Private Cloud Compute without prompting the user for permission to do so, offers an Apple Watch feature to listen to all conversations including strangers', and has donated to and cozied up to the Trump administration.

I don't want it to depend on David Heinemeier Hansson, who has a history of very vocal public problematic views including racism, criticizing DEI, and demanding “no politics” at work. I feel sorry for Rails core team members who want to see their framework succeed and don't hold these views. But we all (myself included, as a longtime Rails user) have seen this coming for a long time, and could have acted sooner to excise these toxic influences from the project. (To this point, I wish the [Mosscap](https://lucas.dohmen.io/posts/2026/08/09/rails-is-done) project the best, and would consider it if/when it gets momentum.)

## Rich User Interaction

Most of my effort goes towards building interactive applications, not static web sites.
Because of that, for user experience it’s important to have a rich user interface, not just page reloads and form submissions. This is pretty obvious, though--any approach other than traditional server rendering attempts to do this.

## Simple UI Programming Model

The code I write to make LiveView interfaces is straightforward. All UI logic is in a simple declarative `render()` function, unlike imperative approaches like "just use the platform" vanilla JS and Apple's UIKit.

It avoids some of the complexities of frontend JS frameworks in general. To give a few examples of these, in React the `useEffect()` hook has caused a lot of confusion, and (I've heard) Next.js's RSC API is difficult to work with. Apparently I'm not the only one who feels this way about frontend JS frameworks, either: in the State of JS 2026 survey, the top [front-end frameworks pain point](https://share.devographics.com/share/prerendered?localeId=en-US&surveyId=state_of_js&editionId=js2026&blockId=front_end_frameworks_pain_points&params=&sectionId=libraries&subSectionId=front_end_frameworks) and [meta-frameworks pain point](https://share.devographics.com/share/prerendered?localeId=en-US&surveyId=state_of_js&editionId=js2026&blockId=meta_frameworks_pain_points&params=&sectionId=libraries&subSectionId=meta_frameworks) were both "cognitive overload."

I haven't worked extensively with [Ruby on Rails' Turbo](https://guides.rubyonrails.org/working_with_javascript_in_rails.html#turbo), but when I did, it seemed like it was a mix of separate approaches for different uses like page interactivity, form validation and submission, and navigation. By contrast, LiveView feels to me like it has a more unified programming model for all of those cases.

## Batteries Included

I like the philosophy of a well-maintained framework that includes everything needed for basic purposes. Phoenix follows this by including functionality like a database ORM, database migration support, authentication, and a CSS framework and component library. It also helps that the database layer has general approaches similar to Rails, so I was able to migrate my Rails projects to Phoenix with minimal database changes.

By contrast, the major React ecosystem projects are not opinionated about what database approach to use. RedwoodJS was one React-based batteries-included framework, but it has relaunched with an AI-first approach I don't want to use. The previous version of RedwoodJS continues on as [CedarJS](https://cedarjs.com/). Its adoption isn't the largest, but for any readers that want to work within the React ecosystem I'd recommend checking it out.

## No Data Layer to Write

For backends that serve different clients, especially from third parties, building an API layer makes sense. But for hobby web apps from a single developer, having to build a client/server architecture and write a custom API web service layer on the backend and a client layer on the frontend is unnecessary work that keeps me from focusing on features. With LiveView, there is no data layer to write: user interface elements are trivially able to send events to the server.

There are a number of different technologies that attempt to decrease the effort of building data layers, but all with significant downsides. OpenAPI specs allow generating a client to connect to the backend, but historically this generated code has not had consistently high quality. GraphQL had a lot of adoption in the web world for a while, but it generally couples you to third-party GraphQL libraries, which are not well supported on all platforms. ConnectRPC works very well to generate data layers, but that is still a third-party dependency that I would prefer to avoid if I can have a full-stack architecture instead of a client/server one with different technologies.

## Server Push Built In

LiveView has built-in functionality to broadcast updates to all connected clients. Thanks to the architecture that Elixir is built on top of, it doesn't even need a separate message database to support this. And broadcast is even included in generated LiveView scaffolds.

With many backends, including a custom Express one, you have to write WebSocket integration yourself. GraphQL includes subscription functionality, but it requires additional setup beyond the basics of GraphQL, and (as I said above) it relies on introducing a GraphQL library as a dependency.

Action Cable is the name of the Ruby on Rails functionality to use WebSockets, but because Ruby wasn't built for this kind of realtime functionality you need to choose between pub/sub adapters, either introducing Redis or using Solid Cable which relies on SQL database against the recommendations of most of the industry.

## Efficient Transport

When a LiveView event occurs, updates are sent down to the browser in a [minimized diff format](https://phoenixframework.org/blog/phoenix-liveview-1.0-released). It's able to accomplish this because the server keeps the previous assign data of the LiveView in a long-lived Elixir/BEAM process, so that it can detect what changed.

Ruby on Rails' Turbo is not currently able to do this. As of time of writing its latest approach is morphing with the `idiomorph` library, which [sends the full rerendered HTML page](https://fly.io/ruby-dispatch/turbo-8-in-8-minutes/) to the browser and then diffs on the client side. You can send portions of the page instead using Turbo Streams, but these are a different model that require explicitly programming for. This gets at what I was saying above about LiveView having a unified programming model but Rails having disparate ones.

HTMX, a lightweight JS framework that has gained some significant popularity in the last few years, also requires explicitly coding for the portions of the page to update, which is a more complex programming model.

## Efficient Client-Side

Phoenix LiveView makes efficient use of client-side resources because most of the logic happens on the server. This is helpful for running on lower-powered devices such as more affordable phones used around the world, older devices so that users don't have to upgrade unnecessarily, and on OSes and browsers that have fewer development resources for optimizing them. All of these are things I care about in terms of permacomputing and software sustainability.

By contrast, traditional Single-Page App JavaScript frameworks have to boot and run an entire application within your browser, which is processor-intensive. Even React Server Components approaches such as with Next.js still run the React runtime and client router.

## No Distributed System

A client-server architecture has data in two places, and now you have to worry about keeping data in sync between the two. LiveView avoids this by keeping the server the authoritative source of data and by streaming updates.

My apps don't have a lot of collaboration between users, so there is no source of changes from that. But my use case is accessing my personal data from a lot of different devices: phone, tablet, personal laptop, work laptop. That data needs to stay in sync. Over the years I've tried many different libraries for automatically handling this in client/server architectures, but none of them "just work" in a way that makes them feasible for my hobby projects.

## Choice of Programming Language

Although JavaScript isn't the most elegantly designed language, I don't think it's inherently terrible. But there are certainly some challenges to it. Lately, while trying out different software stacks to move to for my side projects, I was struck by the amount of complexity that still remains getting CommonJS and ESM modules to play nicely together.

If I want to be able to use a different language, Elixir is appealing to me for a few different reasons. As big as I was into object-oriented programming for a while, my time in React showed me that for web apps the functional programming paradigm works well for me. React is largely designed around immutability, but JavaScript and even TypeScript require you to use immutable APIs by convention, whereas Elixir is designed around immutable data structures, so there are many fewer footguns. Plus, Elixir has a simple readable syntax that is appealing to me as someone who appreciated the same in Ruby.

## Ecosystem Stability

Elixir is not a huge programming community compared to some others, but by 2026 it is certainly well-established, with a track record of stability. And Phoenix is the Elixir web framework with the most adoption, meaning it's easy to find Phoenix-compatible libraries, documentation, and help within the Elixir community. Although I'm encouraged by alternate Ruby web frameworks, the momentum behind Ruby on Rails means that it's harder for another Ruby web framework to get developer mindshare.

In the 2026 Stack Overflow survey, Elixir is one of the [most admired languages](https://survey.stackoverflow.co/2026/technology/data/da-language) (languages that the people using them want to keep using), and Phoenix is one of the [most admired web frameworks](https://survey.stackoverflow.co/2026/technology/data/da-webframe).

## Reasons I Might Go With Others

This doesn't mean I plan to use Phoenix LiveView for every project. Here are a few cases where, although it may be possible to use Phoenix, I might still reach for something else:

- For systems where offline use is essential, a client/server approach is likely more natural than LiveView's server-driven paradigm.
- If I had a mobile need that was pressing and I had no way to meet it with web tech, I might build it with native mobile technologies.
- If I was working on a system that needed the highest chance of the code continuing the longest with minimal changes or chance of necessary rewrites, I would probably assemble it from small stable libraries instead of building on a framework. This would probably entail a separate client and server.

*HT to [Mike Zornek](https://mikezornek.com/) for meeting with me to talk through my questions about Phoenix as I was trying it out!*
