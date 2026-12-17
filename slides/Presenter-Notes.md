# MCP Technical Seminar

## Presenter controls

Use **← / →** for slides, **Space** for the next reveal and **R** to replay the current sequence. The small counter at the bottom right also advances a reveal. The presentation stays on each slide until you navigate.

Press **S** to open the presenter window on your laptop. Keep the audience window on the projector. **T** resets the presenter timer. In the audience window, **F** toggles full screen, **O** opens the overview and **N** shows the notes on that screen. Use **Esc** to close a panel.

On slide 6 use Play, Pause, Next step or Replay. **P** toggles playback there. On slide 18, choose an app or press **1**, **2** or **3**. Press **V** during a case to return directly to the three choices on slide 18. When you have covered them all, press **C** from the menu or a case to compare the apps on slide 37.

Select **Evidence +** or press **E** on a case slide with that button to see a short extract from the supplied files. Press **E** again or **Esc** to close it. The toolbar in the presenter window also shows the shortcuts. If you are using PowerPoint, the excerpts are collected in [Sources.md](Sources.md).

PowerPoint uses the completed diagram states. The app choices and return badges link to slides in the same file. The timing cues below describe the HTML edition.

## Evidence key

A build finding comes from the supplied files. An earlier figure or example can motivate a question without establishing how a current app behaves. See [Sources.md](Sources.md) for the checks and their limits.

## 01 · What if AI could actually do things?

**Open**  How many of you have asked a chatbot for instructions, then spent longer following the instructions than asking the question?

**Explain**  Imagine asking for the title of a web page. The answer is two words. What interests me is whether the assistant actually opened the page, and whether I can check what it saw.

**Technical detail**  An AI application can give a model access to tools. The model proposes an action, the application decides whether to allow it, and a separate program carries it out. Today we’ll follow that path into a browser and then into three Android app packages.

**On screen**  Let the speech bubble settle. Point to the browser, the folder and the three icons. Those are the two kinds of evidence we’ll use and the three stories we’ll investigate.

**Evidence**  Everything you see runs as an offline illustration. The package findings come from particular versions. Nobody’s personal account or conversations are on screen.

**Audience question**  “Can an agent do anything on my computer?” Its reach depends on the tools, permissions and approval rules available to the host.

**Bridge**  Before I explain how we looked, let me get three predictions from you.

## 02 · Three questions you probably never asked

**Open**  Keep a mental score of your guesses. How certain are you about the mute button?

**Explain**  Raise a hand if you think mute stops all audio measurement. Now imagine the person beside you buying exactly the same virtual item for a different number of coins. Finally, picture scrolling back because you missed one word in a caption.

**Technical detail**  These are three separate engineering questions. One is about where a signal gets measured, one about how an application chooses settings, and one about how an interaction gets represented.

**On screen**  Pause after the first icon. Use Space twice, once for each new question. Let people change their minds. Leave the explanations for the case files.

**Evidence**  At this point each question is open. Guesses, personal anecdotes and a familiar interface tell us what to investigate. They cannot settle what the implementation does.

**Audience question**  “Are these the versions on our phones?” We have specific builds. Your version, region and account settings may differ.

**Bridge**  How could an AI assistant help us examine a question instead of guessing an answer?

## 03 · How does a chatbot become an agent?

**Open**  If I ask for the current price of a train ticket, how do I know the assistant looked it up?

**Explain**  A chatbot can produce a plausible answer from the conversation. In an agent workflow, the application can ask a tool for a fresh observation. If the train is unavailable, that observation changes the next decision. Imagine checking the next departure yourself.

**Technical detail**  The host passes an objective and allowed tool descriptions to a model. A model can propose a tool call with arguments. The host applies its rules and, if approved, executes the call. The result becomes new context. The loop ends at completion, a limit, an error or a request for clarification.

**On screen**  Reveal the boxes clockwise. Follow the return arrow with your finger and ask what should happen when the first result is empty.

**Evidence**  Many chat interfaces already support tools. This slide compares two behaviours that can occur inside the same product.

**Audience question**  “Does an agent always finish?” No. It needs a stopping rule and a way to report uncertainty.

**Bridge**  What lets the same host speak to a browser today and an app analysis tool tomorrow?

## 04 · What is MCP?

**Open**  How many different devices have you connected using the same USB-C port?

**Explain**  You can plug in a display, a drive or a keyboard. The common connector makes the introduction easier. Each device still has its own capabilities. Model Context Protocol plays a similar role for software.

**Technical detail**  Anthropic introduced MCP in 2024 as an open protocol. An AI application can connect to a server, discover the capabilities it offers and invoke supported operations with structured messages. The provider describes what each tool expects and what it does.

**On screen**  Reveal the apps, then the shared interface, then the two outputs. Stress that the centre represents a common specification. Each connection still has its own state.

**Evidence**  The analogy has a limit. Agreeing on message formats gives neither permission to use a tool nor a guarantee that its answers are reliable.

**Audience question**  “Is MCP a model?” No. Different AI applications and models can use the same protocol.

**Bridge**  Let’s zoom in on just one of these applications and count its connections.

## 05 · One host, two connections

**Open**  If Codex is talking to two servers, how many MCP clients would you expect to find inside the host?

**Explain**  Here Codex is the host. It manages the conversation, access rules and connections. The model suggests a useful action. The host’s client handles the protocol for that server. Think of two separate calls going out from the same college office.

**Technical detail**  In this architecture one client maintains a connection to Playwright and another to REA. A server is a program. It can expose tools for operations, resources for readable context and prompts for reusable message templates. A server may implement a subset.

**On screen**  Reveal each route separately. Trace client one to Playwright and the browser. Follow client two to the analysis tools and APK files. The model sits inside the host’s logical boundary here even if inference is remote.

**Evidence**  Neither server automatically receives the other server’s files or results. What crosses a boundary depends on the application.

**Audience question**  “Can the model open a file directly?” Only if its surrounding software provides that capability and allows that operation.

**Bridge**  Let’s follow a single request along the upper path.

## 06 · Watch an MCP request travel

**Open**  Where do the words “open example.com” turn into something a program can execute?

**Explain**  Read the instruction aloud. Codex selects browser_navigate. Once the host permits it, the client creates a tools/call request. The tool name and URL live inside params. The server asks Playwright to drive the browser. Page information comes back, and Codex can answer “Example Domain”.

**Technical detail**  JSON-RPC uses an id to match a reply to its request. It works like the token at a canteen counter. The token stays the same even if someone else’s order arrives first. Only the client-to-server exchange uses MCP here. The browser speaks its own protocols.

**On screen**  Use Next step or Space to pause on the JSON. Point to id 1 and the URL. Play resumes the sequence. Follow the returning packet, then use Replay if the room wants a second look.

**Evidence**  This is a prepared illustration. A real tool result can contain a page snapshot, and another call may be needed to read a title.

**Audience question**  “Does example.com receive this JSON?” No. Playwright navigates the browser, which makes the web request.

**Bridge**  We skipped an important detail. How did the client know the tool existed?

## 07 · What happens underneath?

**Open**  How would you call a function if you had never seen its arguments?

**Explain**  Before the browser action, the client and server introduce themselves. In the lifecycle shown here the client sends initialize. The server responds with a compatible protocol version and its capabilities. The client follows with notifications/initialized. It can then request tools/list.

**Technical detail**  A tool definition includes a name, a description and an input schema expressed in JSON Schema. The host can pass relevant definitions to the model. The later tools/call carries actual arguments. Its result travels back in a JSON-RPC 2.0 response. A notification has no request id and expects no reply.

**On screen**  Reveal the arrows from top to bottom. The list response is condensed into the schema explanation. For a local JavaScript server, Node.js runs the program. Operating-system pipes connect the client’s writes to the server’s standard input and carry standard output back. Streamable HTTP can connect to a local or remote endpoint.

**Evidence**  This is the negotiated lifecycle from the November 2025 specification. Transports and capabilities vary.

**Audience question**  “Is a local server always offline?” It may still contact a website or service.

**Bridge**  What actually drives the browser once that request arrives?

## 08 · How does AI operate a browser?

**Open**  Is a language model moving the mouse pixel by pixel?

**Explain**  Picture a library catalogue. You ask for books on compiler design. The model proposes navigating, entering a term, activating Search and checking the returned titles. The host sends approved calls through its MCP client. The server uses Microsoft’s Playwright library to operate a browser.

**Technical detail**  Navigation, filling an input, activating a control and reading page information are distinct operations. A test might check that a results heading appears. A research task might extract the book titles. Both can use the same browser primitives.

**On screen**  Advance until the term appears. Follow the animated pointer, then point to the two matching titles. Ask what evidence would distinguish a successful search from a button that merely changed colour.

**Evidence**  The catalogue and result count are fictional. Playwright can also operate without a visible mouse pointer. No page is being submitted here.

**Audience question**  “Can it handle every website?” A slow page, unclear labels, missing access or an unexpected screen can interrupt the flow.

**Bridge**  So how could the software tell the Search button from everything else?

## 09 · How does AI know where to click?

**Open**  How many different ways can a browser describe the same Register button?

**Explain**  We see a yellow rectangle with a label. A browser parses HTML into a live Document Object Model, or DOM. Scripts may change that structure. The accessibility tree presents roles, names and states useful for understanding what a person can interact with.

**Technical detail**  Here the button has the role button and accessible name Register. A simplified Playwright MCP snapshot gives it the temporary reference e13. The server resolves that reference against page state. For a normal click, Playwright checks that the target is visible, stable, enabled and able to receive pointer events.

**On screen**  Reveal the page, HTML and snapshot. Trace the yellow button across all three representations. It’s like recognising a person from a photograph, a name tag or a roll number.

**Evidence**  The markup is a teaching example. References can change when a page updates. A stale reference calls for a fresh observation.

**Audience question**  “Does every element have a useful name?” No. Poorly labelled controls can be difficult for both software and people to distinguish.

**Bridge**  Now imagine doing this across a whole list of products.

## 10 · One instruction, many actions

**Open**  Would you trust the lowest price if the product was sold out?

**Explain**  Give the agent one sentence about keyboards under ₹3,000. It needs a website, a search, product details, comparable prices and an availability check. In this fictional catalogue K2 looks like the winner at ₹2,299. The stock check changes the answer to K1 at ₹2,499.

**Technical detail**  The useful part is the loop. The host returns an observation to the model, which can revise a choice or look for another listing. Five observed models and five available recommendations are different deliverables. To supply five available options, the agent still needs a replacement for K2.

**On screen**  Reveal each operation. Let the audience pick from the price row before showing availability. Pause as the last line appears.

**Evidence**  All prices and stock states here are examples. The demonstration ends at research. It makes no purchase and gives no live product recommendation.

**Audience question**  “What if two sites disagree?” Keep both sources and the time checked, then explain the discrepancy.

**Bridge**  What if AI could look inside the application itself?

## 11 · What is reverse engineering?

**Open**  Can you understand a program without its original source code?

**Explain**  Suppose you have a finished circuit board and no schematic. The labels and connections let you reconstruct part of its design. An Android app package gives us a similar opportunity. Some parts are structured data, some are instructions, and some retain names chosen by developers.

**Technical detail**  Reverse engineering studies a finished system to understand how it works. A readable reconstruction can help explain privacy behaviour, support interoperability between formats or teach us how a compiler transformed a program. Our examples use supplied offline artifacts and selected analytical outputs.

**On screen**  Follow the box as the readable pieces appear. Ask which piece might tell us what an app can request and which might tell us how it handles a value.

**Evidence**  We can show what exists in these builds. A static file can contain unused features, optional integrations and branches nobody in this room has ever reached.

**Audience question**  “Will we see the original project?” No. Comments, source history, build context and much of the original structure may be gone.

**Bridge**  To understand what survived, let’s first run the story forwards.

## 12 · How does code become a program?

**Open**  How much work does the processor do when a function always returns ten plus twenty?

**Explain**  Read the source line. Lexical analysis separates it into tokens such as return, 10, plus and 20. A parser groups those pieces into a syntax tree. The addition node has two constant children. The compiler can represent that operation in an intermediate form that is convenient to transform.

**Technical detail**  An optimisation called constant folding evaluates this expression during compilation. Later stages can generate machine instructions that return 30. Imagine printing the total on a canteen bill so nobody has to add the same two amounts again.

**On screen**  Reveal the two operands and follow them into the single answer. Ask whether someone who sees 30 can tell if it began as 10 plus 20 or 6 times 5.

**Evidence**  This is a possible pipeline for native code. The compiler, language rules and optimisation settings determine the actual output. The example illustrates the loss of source-level choices.

**Audience question**  “Does it work with two user inputs?” Only if the values are already known or can be proved in advance.

**Bridge**  Android adds an intermediate format before reaching the processor.

## 13 · How is an Android APK built?

**Open**  Where does a Kotlin class meet a Java class in an Android build?

**Explain**  Follow the top two routes. In a typical Android project, javac compiles Java and the Kotlin JVM compiler compiles Kotlin. Both can produce JVM class files. Gradle and the Android Gradle Plugin coordinate these tasks, dependencies and resource processing.

**Technical detail**  D8 turns class bytecode into DEX. In an optimised build R8 can remove unused code, simplify operations and shorten names while producing DEX. AAPT2 processes resources separately, compiling and linking things like layouts, strings and images. The build packages the relevant outputs and signs the APK.

**On screen**  Reveal the resource path after the DEX path. Both have to arrive for the app to display a useful screen. Think of the programme and the stage props arriving separately for a college fest.

**Evidence**  This is a simplified build. Native libraries, generated code and the app bundle publishing route introduce additional steps.

**Audience question**  “Does a signature guarantee good behaviour?” A signature establishes integrity and signer identity for an artifact. It cannot certify what every feature does.

**Bridge**  Let’s open the finished package and count what is actually there.

## 14 · What’s inside an APK?

**Open**  Why might one app on your home screen arrive as fourteen APKs?

**Explain**  Start with base.apk. AndroidManifest.xml declares components, permissions and other configuration. The classes.dex files contain bytecode. resources.arsc is a compiled resource table. The res directory holds resources, assets contains packaged files, and lib can contain architecture-specific native libraries.

**Technical detail**  A developer may publish an Android App Bundle. The store can deliver a base APK and selected splits for features, language, screen density or CPU architecture. Multidex is separate. A single APK can need several DEX files because an individual DEX has limits including 65,536 method references.

**On screen**  Reveal the branches one by one. Then read the APK and DEX columns separately. Subway Surfers has 4 APKs and 8 root DEX files in its base. WhatsApp has 14 and 15. Instagram has 5 and 31.

**Evidence**  I counted root classes files only. Embedded assets and DEX files inside other splits are outside that second count.

**Audience question**  “Does more DEX mean more tracking?” No. Libraries and code size also influence that count.

**Bridge**  What does the phone actually execute from those files?

## 15 · What does the processor execute?

**Open**  Does the processor understand the words return a plus b?

**Explain**  Think of a register as a numbered space on a rough sheet. In this DEX example v1 and v2 hold two integer values. The add-int instruction writes the sum into v0 and return sends that value back. DEX stands for Dalvik Executable.

**Technical detail**  Android Runtime, or ART, can interpret bytecode, compile frequently used code just in time and use ahead-of-time compilation guided by profiles. On an ARM64 phone, the CPU ultimately executes native instructions. When interpreting, those native instructions are part of the interpreter itself.

**On screen**  Point to each representation in turn. Let the audience follow one sum from names through numbered registers to the processor.

**Evidence**  The register choices here illustrate the format. They are independent of any particular app. Real compilation can combine operations, rearrange work or remove redundant calculations.

**Audience question**  “Why keep bytecode if native code runs on the CPU?” Bytecode lets a managed runtime adapt execution to different devices and actual usage.

**Bridge**  Could we take this chain backwards and recover exactly what a programmer typed?

## 16 · Can we reverse compilation?

**Open**  Two developers submit the same answer. Can you tell who wrote the longer version?

**Explain**  Look at these two fee functions. One adds 10 and 20. The other returns 30 directly. After optimisation the instructions can be identical. A decompiler has no reliable way to recover which expression the developer preferred.

**Technical detail**  Disassembly decodes instructions. Control-flow analysis groups them into blocks and connects possible branches in a control-flow graph. Data-flow analysis follows values between operations. Tools such as JADX use these clues and type information to construct readable, Java-like code from Android bytecode.

**On screen**  Reveal the two inputs before their shared output. Ask the room to identify the original, then let the ambiguity sit for a moment.

**Evidence**  The shared result demonstrates information loss. Comments, meaningful variable names and the exact source structure may be unavailable. A decompiler may also warn that a method could not be reconstructed correctly.

**Audience question**  “Can we trust a decompiled line?” Treat it as evidence with a confidence level. A matching literal or instruction can strengthen an interpretation.

**Bridge**  A game written in C# adds another complication.

## 17 · Why is a Unity game different?

**Open**  If you opened the Android bytecode of a Unity game, where might the actual game logic be?

**Explain**  Look at the two routes. A managed Android feature might travel through JVM bytecode and DEX into ART. Unity’s IL2CPP route compiles C# into managed intermediate language, converts that into C++, then uses a native compiler to produce code for the target architecture.

**Technical detail**  For this game the supplied inventory includes libil2cpp.so and global-metadata.dat. The prepared Il2CppDumper output recovers declarations. The selected Ghidra output gives approximate native pseudocode for a small set of functions. Think of a library catalogue and the pages of a book. The title alone cannot tell you the ending.

**On screen**  Advance the columns together. Stop when the Android Runtime and the native library appear side by side.

**Evidence**  An empty method stub in a recovered declaration does not mean that the game does nothing there. A Unity app can also include Android code for other features.

**Audience question**  “Does every game work this way?” Engine choice and build settings vary.

**Bridge**  Now we need a practical way for an assistant to work with several kinds of evidence.

## 18 · Meet REA MCP

**Open**  Which of these three apps do you trust the least? Hold that vote for just a moment.

**Explain**  REA exposes application analysis capabilities to an MCP client. Codex can ask a provider for evidence from an artifact and reason about the returned material. A provider is the component that knows how to work with a particular representation. Think of a librarian who knows which index answers which question.

**Technical detail**  Our supplied collections contain the original APKs and manifest trees, selected JADX output and searchable indexes. The game also has Unity declarations and selected native pseudocode. An event index can answer a counting question much more precisely than an isolated code fragment.

**On screen**  Reveal the route, then take a show of hands. Choose the winning icon. After that case, use V or the app badge to return here. Once all three are covered, go to slide 37.

**Evidence**  These files were prepared with several tools. REA gives the assistant access to analysis capabilities. It did not independently produce every artifact in the collection.

**Audience question**  “Can AI invent a convincing explanation?” Yes. Ask for an exact identifier, the file and the limits of the evidence.

**Bridge**  Let’s open the case you picked and put one prediction to the test.

## 19 · You thought you were just dodging trains

**Open**  If your only job is to dodge trains, why would the game need to know which character you picked last week?

**Explain**  A running game is also a commercial application. Alongside collision detection and animation, there can be rewards, virtual currency, time-limited offers and decisions about which players qualify. Imagine a college fest where entry rules, discounts and prize eligibility depend on different conditions.

**Technical detail**  Here are three numbers with very different origins. We can reproduce 158 by counting requirement names in this build and applying two explicit exclusions. The figure of 112 possible experimental variations remains unverified. The 3.33 multiplier comes from comparing two example prices.

**On screen**  Show the numbers first. Let someone guess what each represents. Reveal the captions individually and stress the wording printed above each explanation. Press E to show the local evidence, then E again to return.

**Evidence**  We have local evidence for the names. We do not have a live list of experiments or a record of which prices were offered to individual accounts.

**Audience question**  “Could two people really see different things?” Software can support variants. Whether these particular variants ran is a separate question.

**Bridge**  Start with the number we can reproduce directly.

## 20 · 158 ways to check a condition

**Open**  Why would a running game care whether another app was installed?

**Explain**  A requirement type is a named condition a rule might evaluate. RequirementType has 160 named constants. Excluding None and Unused_001 leaves 158. IsAppInstalled has the numeric value 44. That is its identifier, so it says nothing about how often a check ran.

**Technical detail**  Point to HoursSinceLastAdWatch, RunCounts, DeviceMemory and GeoRegion. A different enumeration, UserStatKind, has 54 names including TotalGames, TotalIAPs and TotalIAPCurrencySpent. These make previous gameplay, purchase count and purchase history reasonable questions. A named statistic and an eligibility check play different roles.

**On screen**  Watch the arithmetic settle, then reveal the highlighted entry. Imagine a cross-promotion that would be redundant if a companion app were already installed. That explanation is hypothetical. Press E to show the local evidence, then E again to return.

**Evidence**  Android limits which packages many apps can see, particularly when targeting Android 11 or newer. This name alone cannot show a full inventory scan, which apps were queried or whether results left the device.

**Audience question**  “Is this 158 separate trackers?” No. It’s a count of remaining named conditions.

**Bridge**  Let’s put one of those names into a simple rule.

## 21 · When should you see an ad?

**Open**  If you watched an ad six days ago, would you qualify for this offer?

**Explain**  Read HoursSinceLastAdWatch as a quantity. In our example GreaterEqual means at least, and the comparison value is 168. Divide by 24. The test becomes true after seven full days. On day six it would still fail. Even on day seven another eligibility condition might prevent an offer.

**Technical detail**  A promotion can use a timer much like a coupon with a waiting period. Separately, an ad impression can have a placement, a provider, experiment information and an attributed revenue value. The example shows ad_impression, RewardDoubler, Unity, ab_list and revenue together to make that idea concrete.

**On screen**  Reveal the comparator, convert the units, then point to the example event. Ask which part decides eligibility and which describes an occurrence. Press E to show the local evidence, then E again to return.

**Evidence**  The supplied declaration confirms the hours-based requirement. Some individual strings also occur in package material. Their combination, the exact 168-hour threshold and a transmitted event remain unverified.

**Audience question**  “Would everyone get an ad on day seven?” That conclusion would require the actual configuration and observations.

**Bridge**  Now let’s vary a number players would notice immediately.

## 22 · Same hoverboard. Different price?

**Open**  Would you pay 1,000 coins if the person beside you paid 300 for the same hoverboard?

**Explain**  Imagine assignment to two randomly selected groups. Both see the same item. Only the coin price changes. The ratio is 1,000 divided by 300, approximately 3.33. The increase uses the original price as its base. Seven hundred divided by 300 gives approximately 233.33 percent.

**Technical detail**  An experiment could compare conversion, the fraction of eligible players who buy. It might also measure currency spent or later retention. Buying fewer units at a higher price can produce a different result from selling more at a lower price. This is one way to study willingness to pay in a virtual economy.

**On screen**  Reveal group A, ask for a fair price, then reveal group B. Keep the denominator visible when explaining the percentage.

**Evidence**  The identifiers hoverboard_single and ab_coin_price_consumables_D belong to the supplied example. This pairing and the prices are unverified for build 3.73.0.

**Audience question**  “Is that personalised pricing?” Random assignment alone would not demonstrate personalisation. We have no evidence of a per-player targeting rule.

**Bridge**  What happens if the changed value controls movement instead?

## 23 · Is the game getting faster?

**Open**  Could a change of about a tenth of a second make the same obstacle feel unfair?

**Explain**  Watch the markers start together. Both cover 100 game units. At 164 units per second the trip takes 100 divided by 164, about 610 milliseconds. At 204 it takes about 490 milliseconds. The speed rises by 40 divided by 164, or 24.4 percent. The available window falls by roughly 120 milliseconds.

**Technical detail**  A game can update position by multiplying speed by the elapsed time since the previous frame, often called delta time. At 60 frames a second the difference is about seven frames. Think how much later you could notice a speed breaker on a faster ride.

**On screen**  The animation runs at a quarter of real speed so everyone can see the gap. Reveal the times and then the difference. The positions in PowerPoint freeze as the faster marker arrives.

**Evidence**  This is idealised travel time. Input latency and perception also affect a response. The example speeds are unverified here. There is no evidence linking spending to speed.

**Audience question**  “Is that dynamic difficulty?” An assigned variant could stay fixed. Dynamic adjustment would respond to play over time.

**Bridge**  How many different games could one installed version support?

## 24 · Are we playing the same game?

**Open**  Could two people install the same app version and still receive different offers?

**Explain**  A remote configuration service can supply values after the app ships. A feature flag might enable a promotion. An experiment could assign a player to a group and keep that choice stable. Eligibility might depend on a condition such as having completed enough runs.

**Technical detail**  Imagine two stalls at a college fest testing different coupons. One experiment could contain several variations. Six configurable features could be part of a single variation. Counting settings, variations and running experiments would give three different answers.

**On screen**  Reveal the branches as possibilities. Invite someone to explain why 112 variations would not necessarily mean 112 simultaneous experiments. Press E to show the local evidence, then E again to return.

**Evidence**  Here is our verdict. The requirement names and the 158 count are reproducible. The price and speed cases illustrate how configuration could matter. Neither the proposed 112 variations nor live group assignment rules are established by these files.

**Audience question**  “Could the remote values change tomorrow?” Yes, if the app supports those parameters and receives a new configuration.

**Bridge**  Return to the case menu if needed. Next, consider an app where the content itself is encrypted.

## 25 · Your chats are encrypted. What’s left?

**Open**  If I send “Canteen?” to a friend, what can exist besides those eight characters?

**Explain**  For a personal end-to-end encrypted message, the sending device encrypts the content and the intended recipient’s device can decrypt it. The service helps deliver ciphertext. Separately, software may handle a timestamp, a delivery acknowledgement, call duration or a user interaction.

**Technical detail**  Think of a sealed courier envelope. You can track delivery without reading the letter. The analogy is imperfect because different systems may handle different information, and some operational information can itself be protected.

**On screen**  Follow the message across the five stages. Reveal the strip below only after the recipient sees the message. Ask the room which facts relate to content, which relate to delivery and which describe later app use.

**Evidence**  Personal message encryption and application analytics can coexist. This picture does not tell us which metadata a server receives. We need evidence about each event, its destination and its conditions.

**Audience question**  “Does encryption protect a message on an unlocked recipient’s screen?” A recipient device needs to display the decrypted content. Device access is a separate boundary.

**Bridge**  The first thing we can count in our package is the vocabulary of events.

## 26 · Can WhatsApp log 1,001 events?

**Open**  When someone says “a thousand events”, are they counting things that happened or things the software has names for?

**Explain**  An earlier figure gives 1,001 for version 2.26.45.71. In 2.26.46.82 our index lists methods called getEventNameForFalco that return a constant string directly. Counting distinct returned strings yields 1,007. It is like counting possible entries on a menu before any orders arrive.

**Technical detail**  An event schema describes possible fields. A running app may populate values, serialise them into a record, batch records and optionally transmit them. Eligibility or sampling can affect which events fire. Names assembled dynamically fall outside this count.

**On screen**  Reveal our count and its definition. Ask whether the difference proves that six events were added. Different versions and counting methods prevent that conclusion. Press E to show the local evidence, then E again to return.

**Evidence**  The proposed figure of 17 on-device models also remains unverified. Scam detection, translation, search embeddings, contact ranking and call-quality prediction are candidate tasks. A runtime library or model-related asset alone cannot count active models.

**Audience question**  “Is 1,007 a daily total?” No. Each distinct literal counts once, even if no user ever triggers it.

**Bridge**  Let’s take one field apart instead of relying on a large number.

## 27 · What happens when you press mute?

**Open**  When you press mute, does everyone imagine the same thing happens inside the phone?

**Explain**  Suppose a microphone supplies 48,000 samples per second on one channel. A 20-millisecond frame then holds 960 samples. A simple detector could square the sample values, average them and compare that energy with a threshold. Even a fan or a chair scraping could cross it.

**Technical detail**  A call pipeline can measure local activity and separately decide what outgoing audio to pass. Imagine a sound-level meter that lights up without keeping a recording. That is one possible design, and the illustrated ordering is hypothetical.

**On screen**  Watch twelve frames go past. Six turn green and increase our counter. Reveal the arithmetic and finally record_non_silence_frame_count_during_mute. The literal occurs in the supplied WamCall material. Press E to show the local evidence, then E again to return.

**Evidence**  The name supports a field concerning non-silent frames during mute. It cannot establish the actual sample rate, detector, recording, retention or transmission of a conversation. This animation uses synthetic samples and never opens a microphone.

**Audience question**  “So can it hear the words?” A count alone contains no words and does not identify the sound source.

**Bridge**  Another field raises a surprisingly tricky question about time.

## 28 · How long did it take to regret that message?

**Open**  Have you ever deleted a message so quickly that you hoped nobody saw it?

**Explain**  Imagine sending that samosa confession to your flatmates, waiting three seconds and choosing Delete for everyone. The selected material includes WamRevokeMessageSend and the field revoke_duration. It sounds like a timer. But when exactly did that timer start?

**Technical detail**  One possibility is the interval from sending the message to requesting deletion. Another is the time the deletion operation took to finish. A stopwatch beside two runners is only meaningful when we know which start and finish lines it used.

**On screen**  Reveal the fictional chat first. Take a vote on the two definitions before showing the screenshot identifiers. The event index includes wam_view_once_screenshot_actions and wam_screenshot_blocked. The selected event code also has vo_ss_action. Press E to show the local evidence, then E again to return.

**Evidence**  An unsuccessful screenshot action could generate an event. These identifiers alone cannot demonstrate that an event fired, that an image was stored or that a sender was alerted.

**Audience question**  “Is the value three seconds?” That belongs to the fictional chat. The unit and timer boundaries require evidence from the calculation.

**Bridge**  Even without reading a message, can patterns of contact tell a story?

## 29 · Who do you interact with most?

**Open**  Would Asha or Dev appear first if the app suggested someone to contact?

**Explain**  Asha has more chats in our fictional table. Dev shares more groups. A recency-based ranking could put Ira first if she was the last person you contacted. The same observations can produce different rankings depending on the objective and weights.

**Technical detail**  The base package contains strings including is_favorite, has_status, time_since_last_online, total_common_groups, frequents_no and recents_no. Frequency, who starts conversations and the duration of Status views are examples of questions one could ask when studying interaction patterns.

**On screen**  Reveal the names after the audience votes. Then draw attention to num_available_pogs and num_unseen_pogs. They appear in request-building material and raise a question about available and unwatched Status items. Press E to show the local evidence, then E again to return.

**Evidence**  The strings do not define a single contact-ranking formula. The precise unit of a pog remains unclear here. Patterns can hint at social ties without establishing friendship, identity or the content of a conversation.

**Audience question**  “Would lots of chats prove two people are close?” They could simply be organising a class project.

**Bridge**  Let’s look at where some of those unusual keys appear together.

## 30 · What goes into a Status ad request?

**Open**  Which would surprise you more in a request builder, battery level or a field called encrypted_yob?

**Explain**  The supplied WamoRequestManager.java contains map writes for battery_level, is_charging, connection_type, device_model, push_name, encrypted_yob and num_unseen_pogs. The names suggest device state, a display name and an encrypted year of birth. The literal alone cannot tell us who could decrypt a value or what every user supplies.

**Technical detail**  Think of a courier form. A form can contain a box, a particular form can have a value in that box, and a parcel can be dispatched. These are separate events. A program may populate a map conditionally, serialise selected fields, attempt delivery and get a server response.

**On screen**  Follow the packet. The green boxes represent construction evidence. The white boxes illustrate what would need separate confirmation. Some fields appear in different maps or branches. Press E to show the local evidence, then E again to return.

**Evidence**  We cannot conclude that a particular Status ad request contained every key, reached a server or was retained. Personal message encryption addresses a different question.

**Audience question**  “Is push_name the text of my chat?” Its name suggests a display name. There is no message body in that identifier.

**Bridge**  Return to the case menu if needed. Now let’s see what a simple scroll can express.

## 31 · You didn’t like it. You just watched

**Open**  Did you just tell Instagram what you’re interested in without touching Like?

**Explain**  Watch this fictional feed. Suppose the thumb stops on a music clip, watches it again, scrolls back to check the venue and skips the next post. None of those gestures carries the explicit message “I enjoyed this”.

**Technical detail**  A like is an explicit action with a fairly clear label. A pause or a return visit is implicit evidence. A recommender can use behaviour to estimate interest, yet the reason for an action remains uncertain. Imagine pausing only because a friend interrupted you.

**On screen**  Advance through scroll, pause, replay, back and skip. Ask the audience which action they found most persuasive and whether they can think of another explanation.

**Evidence**  The animation is fictional. Later slides show actual field names from one build. Those names can support the existence of a representation without revealing a production ranking formula or proving a particular gesture was recorded.

**Audience question**  “Could ignoring a post count too?” Systems can represent skips, elapsed time and exits. Whether a particular model uses them depends on the implementation.

**Bridge**  Before interpreting a gesture, we need to know exactly what we counted.

## 32 · 642 signals about you and your phone?

**Open**  If somebody tells you an app has 642 signals, what is a signal in that sentence?

**Explain**  An earlier figure of 642 refers to version 454.0.0.54.77. In build 458.0.0.58.163 we can reproduce a more precise count. The numbered r3 array in X.09sG.java contains 735 distinct keys. The index excludes earlier dictionaries and a later type array that could duplicate entries.

**Technical detail**  Watch the number change. Think of a form with 735 named boxes. A particular request could populate a subset or use another form. The transition illustrates two figures. We cannot infer exactly 93 additions because the original counting methods may differ.

**On screen**  Advance once more for the question about 40 models. Content classification, short-video ranking, advertising prediction, image understanding, object recognition, facial processing and video processing describe possible tasks. One model could cover several tasks. Press E to show the local evidence, then E again to return.

**Evidence**  The app set includes machine-learning infrastructure. That does not establish 40 active models or the use of every key on every request.

**Audience question**  “Can the phone download models later?” Software can deliver assets separately. A package inventory alone cannot settle the deployed count.

**Bridge**  Let’s inspect a few names that sound more like a phone settings menu.

## 33 · Why care how hot your phone is?

**Open**  Why might a video app care that your phone is getting hot?

**Explain**  Imagine watching high-resolution video outdoors while charging. As the device heats up it may reduce processing speed to control temperature. That’s thermal throttling. A media app could adjust work to improve playback or reduce heat. Audio routing and output volume can change the viewing experience too.

**Technical detail**  Reveal the device signals in pairs. The r3 registry includes ranking_session_thermal_state, ranking_session_output_volume_level and app_session_video_headphone_view_count. The dark-mode field and font scale in parts per thousand describe display context. A scale of 1,000 per mille corresponds to the baseline.

**On screen**  Point out the difference between a current state and a count of views with headphones. Charging is general device context here. We should not assume that every displayed phrase maps to a specific registry entry. Press E to show the local evidence, then E again to return.

**Evidence**  These identifiers support the presence of fields. They do not establish a specific advertising motive, real-time monitoring or which values were sent.

**Audience question**  “Does headphone use mean it recorded sound?” Audio routing describes the output path. It does not imply microphone capture.

**Bridge**  One of the most interesting signals comes from the movement of your thumb.

## 34 · Your thumb is generating data

**Open**  How would you tell a quick flick from a careful read using only positions and timestamps?

**Explain**  Divide displacement by elapsed time. A 600-pixel change in 0.2 seconds gives 3,000 pixels per second. Spread the same distance over two seconds and it becomes 300. We take forward scrolling as positive. A reversal crosses below zero and a stop sits on the axis.

**Technical detail**  Follow the dot while the feed moves. Its display is scaled to fit. Let the slow interval finish before advancing. The replay leaves the scroll position unchanged. A negative value tells us which way the feed moved.

**On screen**  IG_ADS_ODML_SCROLLING_SPEED appears as a literal in classes2.dex. The registry separately names app_session_scroll_reversal_count, fg_session_scroll_reversal_count and ranking_session_scroll_reversal_count. Their names suggest several session scopes. Exact reset rules need additional evidence. Press E to show the local evidence, then E again to return.

**Evidence**  Scrolling back could mean interest, a missed word, confusion or a slip. A measured direction is easier to establish than an intention.

**Audience question**  “Is velocity the same as speed?” Speed is magnitude. The sign on our one-dimensional velocity graph preserves direction.

**Bridge**  What happens when the item we scroll past is the same advertisement again and again?

## 35 · Even ignoring an ad can be feedback

**Open**  How long would you watch the same popcorn ad the fifth time you saw it?

**Explain**  The first exposure lasts eight seconds. The next four last five, two, 0.8 and 0.3 seconds. Imagine an advertiser seeing that pattern across many comparable sessions. It might suggest fatigue. It could also reflect placement, timing or someone rushing to a lecture.

**Technical detail**  Watch the same creative return while each new bar appears. Length encodes viewing time. The animation advances quickly so we can compare all five exposures side by side.

**On screen**  The registry contains fg_session_ad_repetition_fatigue_count. A second key, ranking_session_unengaged_surface_exit_after_ad_count, suggests a count concerning leaving a surface after an ad without engagement. Frequency capping limits repeat exposures. An optimisation system could compare that policy against engagement or session abandonment. Press E to show the local evidence, then E again to return.

**Evidence**  All five times are fictional. The names do not reveal a threshold for fatigue or prove a particular cap is in force. Leaving one surface need not mean closing the app.

**Audience question**  “Does scrolling past teach the system I disliked it?” It may be evidence of low engagement. The reason is still uncertain.

**Bridge**  Now follow a few possible signals into a ranking model.

## 36 · How does it pick your next video?

**Open**  Who decides which video arrives after this one?

**Explain**  A simplified recommender starts with candidate items. It turns relevant observations into features, uses a model to predict outcomes such as watching or engaging and orders candidates for display. Other stages may apply eligibility, safety or diversity rules. Imagine shortlisting fest performances before choosing the running order.

**Technical detail**  Follow the five boxes. Watch duration, scroll reversals, screenshots, recent engagement, device context and ad interactions illustrate possible inputs. The field ranking_session_time_since_last_any_engagement_incl_sleep raises a neat clock question.

**On screen**  If I engaged at 10 am, put my phone to sleep and returned at 11 am, subtracting timestamps on a suitable clock can yield an hour. The app need not run continuously for the whole gap. Press E to show the local evidence, then E again to return.

**Evidence**  The field exists in the supplied registry. Intent-aware advertising and ad-request construction are possible applications of inferred context. These artifacts cannot establish a specific production model, weights or which fields cross the network.

**Audience question**  “Do organic and paid content use the same ranking?” They may share infrastructure while serving different objectives. We cannot infer the implementation here.

**Bridge**  If we’ve visited all three apps, put their numbers side by side. Otherwise return to the case menu.

## 37 · Three apps. Three different questions.

**Open**  Which of these three numbers looks most worrying? Now read the unit below each one.

**Explain**  For Subway Surfers we counted the names remaining in a requirement enumeration after two exclusions. For WhatsApp we counted distinct literal event names returned directly by a particular method. For Instagram we counted entries in one numbered field registry.

**Technical detail**  It would be like comparing the number of rules in a college handbook, the number of event names on the academic calendar and the number of columns in an attendance system. Even the largest number cannot tell us which system reveals the most about a person.

**On screen**  Reveal one column at a time. Invite someone to explain why the numbers differ before showing the final line. Bring back our first three questions about prices, mute and scrolling backwards.

**Evidence**  These counts are reproducible within the supplied files. Privacy impact also depends on values, frequency, sensitivity, who receives them and retention.

**Audience question**  “Can we compare versions of one app?” Yes, if we keep the same definition and examine what changed in comparable artifacts.

**Bridge**  Let’s turn that habit of checking definitions into a test for stronger statements.

## 38 · What did we actually prove?

**Open**  How many steps separate finding a field name from knowing what a server keeps?

**Explain**  Read the ladder upwards. A declaration establishes a name. A reference can show code using it. A possible execution path adds context. A runtime observation shows something happened under particular conditions. A verified transfer and a confirmed retention policy or record are further questions.

**Technical detail**  Imagine finding a printed courier label. It is stronger evidence of preparation than of delivery. Even a delivery receipt would not tell you how long the recipient kept the parcel.

**On screen**  Reveal the first two rungs, then the rest. Read each statement before revealing its verdict. The mute counter cannot prove stored conversations. A spending-related name cannot prove a difficulty rule. A registry cannot establish the contents of every ad request.

**Evidence**  Green marks supported observations. Amber marks a plausible but incomplete connection. All three sweeping statements get red because each requires evidence we lack. Red leaves the question open. It means we need more evidence.

**Audience question**  “Would seeing one request settle it?” It could confirm that specific instance. It cannot establish all users, all requests or backend retention.

**Bridge**  Let’s end with the question we should carry into every app we use.

## 39 · What else is your software doing?

**Open**  What else is your software doing, and what evidence would change your mind?

**Explain**  We started with a browser title. The host could ask a tool to inspect a page and return an observation. We then changed the tool and asked questions about application files. MCP organised the exchange. The interpretation still depended on knowing how the artifact was built.

**Technical detail**  Return to the three icons. Ask somebody to choose one and describe a finding in a single precise sentence. “The build contains a mute-related counter” is an example we can defend. To say more, we would have to explain how the value was used.

**On screen**  Let the closing line settle. A well-labelled piece of evidence is like a lab reading with its units attached. It becomes useful when the scope is clear.

**Evidence**  The examples leave open questions about actual execution, recipients and retention. Those limits are part of the result.

**Audience question**  “Which question should I ask an AI assistant first?” Ask what it observed directly and what it inferred from that observation.

**Bridge**  Invite questions. If someone challenges a number, return to its case and read the counting rule together.
