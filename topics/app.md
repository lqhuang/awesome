# App for Mobile or Desktop

## Resources

- [React Native 中文网](https://reactnative.cn/)
- [React Native](https://reactnative.dev/)
- [AirBuild, Your idea.](https://air.build/): Your idea, your AI team, and a working iOS app. AirBuild builds, submits, responds, fixes, and resubmits.

### Readings

- [Pre-built iOS Binaries: Reducing React Native Dev Start Time from Minutes to Seconds | Monarch Money](https://www.monarchmoney.com/blog/pre-built-ios-binaries-reducing-react-native-dev-start-time-from-minutes-to): Using pre-built binaries, we reduced our React Native app build time from minutes to seconds.
- [marioaguzman/toolbar](https://github.com/marioaguzman/toolbar): Programmatically constructing an NSToolbar
- [Automating the Release Process for a Desktop Application | DoltHub Blog](https://www.dolthub.com/blog/2025-09-11-automating-desktop-release-process/): We recently automated the release process for the Dolt Workbench desktop application using GitHub Actions. This article discusses how we did it.
- [The Complete Guide to React Native Build Optimization | The Mythical Engineer](https://themythicalengineer.com/the-complete-guide-to-react-native-build-optimization.html): If you’re building React Native apps on Linux or macOS, you’ve probably noticed that release builds for Android take far longer than they should. Open your system’s activity monitor during a build and you’ll likely see the surprising culprit: most build tools are utilizing only a single CPU core, leaving the rest of your powerful machine entirely idle.
- [Which React Native Animation Library Should You Use for Performance? • Andrei Calazans](https://andrei-calazans.com/posts/2026-07-15-which-react-native-animation-library/): I benchmarked Animated (native driver), Reanimated 4, and react-native-ease across four animation types on Android — measuring UI + JS frame drops, per-thread CPU, and memory. The winner depends on whether a gesture is involved — plus what Worklets Bundle Mode does to Reanimated's memory.
- [From pbxproj to xcproj - Xcode Project Configuration Gets a JSON Format](https://fatbobman.com/en/posts/from-pbxproj-to-xcproj/): Xcode 27.2 replaces the pbxproj build graph with JSON via project.xcproj. What really changes, how to migrate, and what it means for Tuist and XcodeGen.
- [Exposing SwiftUI Views to React Native: An Integration Guide](https://www.callstack.com/blog/exposing-swiftui-views-to-react-native-an-integration-guide): Learn how to seamlessly integrate SwiftUI views in React Native and enhance your app’s iOS capabilities with SwiftUI superpowers.
- [Performance Overview | React Native](https://reactnative.dev/docs/performance)
- [gh:LegendApp/framework-benchmarks](https://github.com/LegendApp/framework-benchmarks)
  - > Two release-mode macOS workloads compare desktop frameworks: a minimal Hello World app and a Chat History browser with Markdown and syntax highlighting.
  - > Implementations cover React Native, Electron, Tauri, Deno Desktop (WebView and CEF), Flutter, GPUI, Compose Multiplatform, SwiftUI, and AppKit. Each benchmark owns its apps, harness, charts, and latest results.

## SwiftUI

- [SwiftUI](https://developer.apple.com/xcode/swiftui/)
- [gh:unixzii/swiftui-for-react-devs](https://github.com/unixzii/swiftui-for-react-devs): A cheat sheet that helps React developers to quickly start with SwiftUI.
- [fastlane/fastlane](https://github.com/fastlane/fastlane): 🚀 The easiest way to automate building and releasing your iOS and Android apps <https://fastlane.tools>
- [bitrise-io/bitrise](https://github.com/bitrise-io/bitrise): Bitrise runner CLI - run your automations on your Mac or Linux machine - <https://www.bitrise.io/cli>
- [gingerbeardman/apple-human-interface-guidelines](https://github.com/gingerbeardman/apple-human-interface-guidelines): Apple Human Interface Guidelines, et al.
- [SKIP.tools](https://skip.tools/): Build native apps for iPhone and Android with Skip. Skip brings Swift app development to Android.
- [elementary-swift/elementary-ui](https://github.com/elementary-swift/elementary-ui): Build SwiftUI-style apps that run in the browser <https://elementary.codes>
- [sparkle-project/Sparkle](https://github.com/sparkle-project/Sparkle): A software update framework for macOS <https://sparkle-project.org>
- [gh:pluk-inc/markdown-preview](https://github.com/pluk-inc/markdown-preview): A simple Markdown viewer for reading .md files <http://markdownpreview.app>
- [gh:Lakr233/FlowDown](https://github.com/Lakr233/FlowDown): https://flowdown.ai/ <https://flowdown.ai/>
- [gh:Saivion/SwiftPieces](https://github.com/Saivion/SwiftPieces): Swift Pieces provides a library of designed SwiftUI components featuring integrated motion, haptics, and states. Developers can easily integrate these elements via a single Swift file, CLI tool, or AI-assisted installation. <https://swiftpieces.com>

### Utils

- [create-dmg/create-dmg](https://github.com/create-dmg/create-dmg): A shell script to build fancy DMGs
- [sindresorhus/create-dmg](https://github.com/sindresorhus/create-dmg): Create a good-looking DMG for your macOS app in seconds
- [sindresorhus/Defaults](https://github.com/sindresorhus/Defaults): 💾 Swifty and modern UserDefaults <https://swiftpackageindex.com/sindresorhus/Defaults/documentation/defaults>
- [gh:Kebechet/setup-apple-certificate](https://github.com/Kebechet/setup-apple-certificate): GitHub Action that manages Apple Distribution certificates and provisioning profiles via the App Store Connect API.
- [gh:tddworks/baguette](https://github.com/tddworks/baguette): Headless control for Apple's Simulators — 3D models, taps, swipes, multi-finger gestures, 60 fps streaming, and a multi-device farm <https://tddworks.github.io/baguette/>
- [gh:mgcrea/react-native-swiftui](https://github.com/mgcrea/react-native-swiftui): SwiftUI components for React Native <https://mgcrea.github.io/react-native-swiftui/>
- [gh:DrWhax/unfairplay](https://github.com/DrWhax/unfairplay): Decrypt IPA's on MacOS

## Electron like

- [gh:ionic-team/capacitor](https://github.com/ionic-team/capacitor): Build cross-platform Native Progressive Web Apps for iOS, Android, and the Web ⚡️ <https://capacitorjs.com>
- [gh:neutralinojs/neutralinojs](https://github.com/neutralinojs/neutralinojs): Portable and lightweight cross-platform desktop application development framework <https://neutralino.js.org>
- [gh:nwjs/nw.js](https://github.com/nwjs/nw.js): Call all Node.js modules directly from DOM/WebWorker and enable a new way of writing applications with all Web technologies. <https://nwjs.io>
- [gh:velopack/velopack](https://github.com/velopack/velopack): Installer and automatic update framework for cross-platform desktop applications <https://velopack.io>
- 🌟 [gh:daltonmenezes/electron-app](https://github.com/daltonmenezes/electron-app): 💅 An Electron app boilerplate with React 19, TypeScript 5, Tailwind 4, shadcn/ui, Electron Vite, Biome, GitHub Action releases and more.
- [gh:Elanis/web-to-desktop-framework-comparison](https://github.com/Elanis/web-to-desktop-framework-comparison): An objective comparison of multiple frameworks that allow us to "transform" our web apps to desktop applications.
- [gitlab:sciter-engine](https://gitlab.com/sciter-engine): Sciter Engine related projects
- [gh-org:sciter-sdk](https://github.com/sciter-sdk): Sciter SDK bindings
- [gh:saucer/saucer](https://github.com/saucer/saucer): 🛸 A modern, cross-platform C++ webview library <https://saucer.github.io/>

Direct GUI

- 🌟 [gh:webui-dev/webui](https://github.com/webui-dev/webui): Use any web browser or WebView as GUI, with your preferred language in the backend and modern web technologies in the frontend, all in a lightweight portable library. <https://webui.me>
- [gh:ocornut/imgui](https://github.com/ocornut/imgui): Dear ImGui: Bloat-free Graphical User interface for C++ with minimal dependencies
- [gh:floooh/dcimgui](https://github.com/floooh/dcimgui): All in one Dear ImGui source distro for C++, C and Zig.
- [gh:ppmpreetham/BUI](https://github.com/ppmpreetham/BUI): Blender's GPU Accelerated UI, Decoupled from it's original codebase. Supports Rust, Python, JS, React, C & C++. Twice as good as GPUI <https://bui.preetham.top>
- [gh:litehtml/litehtml](https://github.com/litehtml/litehtml): Fast and lightweight HTML/CSS rendering engine <http://www.litehtml.com/>
- [gh:TelegramMessenger/twidget](https://github.com/TelegramMessenger/twidget): Native renderers for Telegram's HTML widgets, built on a heavily optimized fork of litehtml.
- [gh:longbridge/nsh](https://github.com/longbridge/nsh): Native Shell is a native UI framework for iOS, Android, macOS, Windows, Linux and the web, built in Rust. <https://nsh.dev>

## React Native (cross platforms)

### Resources

- [The Future of React Native Graphics: WebGPU, Skia, and Beyond (2025) - Shopify](https://shopify.engineering/webgpu-skia-web-graphics#): In the last three years, React Native Skia has established itself as the go-to solution for 2D graphics on React Native. And we are seeing many users pushing the boundaries of what can be done with the library.

### Framework

- 🌟 [expo/expo](https://github.com/expo/expo): An open-source platform for making universal native apps with React. Expo runs on Android, iOS, and the web. <https://docs.expo.dev>
- 🌟 [nandorojo/solito](https://github.com/nandorojo/solito): 🧍‍♂️ React Native + Next.js, unified. <https://solito.dev>
  - [gh:shirakaba/expo-desktop](https://github.com/shirakaba/expo-desktop): Userland support for using Expo with out-of-tree platforms <https://expo-desktop-docs.vercel.app>
- [ultralight-ux/Ultralight](https://github.com/ultralight-ux/Ultralight): Next-generation HTML renderer for apps and games <https://ultralig.ht>
- [microsoft/react-native-windows](https://github.com/microsoft/react-native-windows): A framework for building native Windows apps with React. <https://microsoft.github.io/react-native-windows/>
- [microsoft/react-native-macos](https://github.com/microsoft/react-native-macos): A framework for building native macOS apps with React. <https://microsoft.github.io/react-native-windows/>
- [Snapchat/Valdi](https://github.com/Snapchat/Valdi): Valdi is a cross-platform UI framework that delivers native performance without sacrificing developer velocity. <https://discord.gg/uJyNEeYX2U>
- [gh:react/react-strict-dom](https://github.com/react/react-strict-dom): React Strict DOM (RSD) standardizes the development of styled React components for web and native. <https://react.github.io/react-strict-dom>
  - React Strict DOM lets you create user interfaces that look and feel right on every platform. Web apps are rendered to HTML and rely on static CSS. Native apps look and feel native because the UI is truly native, not a web view.
  - Strict CSS styling provides a battle-tested, predictable, optimized way to encapsulate component styles on both web and native. On the web this is powered by StyleX.
  - Not mature, but promising.
- [gh:react/react-native-web](https://github.com/necolas/react-native-web): Cross-platform React UI packages <https://necolas.github.io/react-native-web>
- 🌟 [gh:mrousavy/nitro](https://github.com/mrousavy/nitro): 🔥 Insanely fast native C++, Swift or Kotlin modules with a statically compiled binding layer to JSI <https://nitro.margelo.com>
- [Dactyl — build a real app by describing it](https://dactyl.dev/): Describe an app, watch it build live in your browser, then install it on your iPhone, iPad, or Android phone. Ship to TestFlight and the App Store. No Mac, no Xcode.
  - I hope to know could I download the whole project to local 🤔

### Libs

- [software-mansion/react-native-gesture-handler](https://github.com/software-mansion/react-native-gesture-handler): Declarative API exposing platform native touch and gesture system to React Native. <https://docs.swmansion.com/react-native-gesture-handler/>
- [software-mansion/react-native-reanimated](https://github.com/software-mansion/react-native-reanimated): React Native's Animated library reimplemented <https://docs.swmansion.com/react-native-reanimated/>
- [software-mansion/react-native-screens](https://github.com/software-mansion/react-native-screens): Native navigation primitives for your React Native app.
- [software-mansion/react-native-executorch](https://github.com/software-mansion/react-native-executorch): React Native ExecuTorch is a declarative way to run AI models in React Native on device, powered by ExecuTorch
- [software-mansion/react-native-svg](https://github.com/software-mansion/react-native-svg): SVG library for React Native, React Native Web, and plain React web projects.
- [software-mansion-labs/react-native-webgpu-worklets](https://github.com/software-mansion-labs/react-native-webgpu-worklets): ThreeJS + wgpu-matrix + TypeGPU for WebGPU on Reanimated Worklets
- [react-navigation/react-navigation](https://github.com/react-navigation/react-navigation): Routing and navigation for your React Native apps <https://reactnavigation.org>
- [infinitered/ignite](https://github.com/infinitered/ignite): Infinite Red's battle-tested React Native project boilerplate, along with a CLI, component/model generators, and more!
- [callstack/react-native-paper](https://github.com/callstack/react-native-paper): Material Design for React Native (Android & iOS) <https://reactnativepaper.com>
- [callstack/react-native-pager-view](https://github.com/callstack/react-native-pager-view): React Native wrapper for the Android ViewPager and iOS UIPageViewController.
- [callstack/react-native-testing-library](https://github.com/callstack/react-native-testing-library): 🦉 Simple and complete React Native testing utilities that encourage good testing practices. <https://callstack.github.io/react-native-testing-library/>
- [gh:callstackincubator/voltra](https://github.com/callstackincubator/voltra): Voltra lets React Native developers build native iOS Live Activities, Dynamic Island layouts, and widgets as React components without writing Swift. It supports hot reload, push updates, and includes a config plugin that wires everything automatically. <https://use-voltra.dev>
- [Shopify/react-native-skia](https://github.com/Shopify/react-native-skia): High-performance React Native Graphics using Skia <https://shopify.github.io/react-native-skia>
- 🌟 [NativeScript/NativeScript](https://github.com/NativeScript/NativeScript): ⚡ Empowering JavaScript with native platform APIs. ✨ Best of all worlds (TypeScript, Swift, Objective C, Kotlin, Java). Use what you love ❤️ Angular, Capacitor, Ionic, React, Solid, Svelte, Vue with: SwiftUI, Jetpack Compose, Flutter and you name it compatible. <https://nativescript.org/>
- [facebook/yoga](https://github.com/facebook/yoga): Yoga is a cross-platform layout engine which implements Flexbox. Follow https://twitter.com/yogalayout for updates. <https://yogalayout.dev/>
  - [facebook/litho](https://github.com/facebook/litho): A declarative framework for building efficient UIs on Android. <https://fblitho.com>
  - [facebook/componentkit](https://github.com/facebook/componentkit): A React-inspired view framework for iOS. <http://www.componentkit.org/>
- [andrew-levy/swiftui-react-native](https://github.com/andrew-levy/swiftui-react-native): Bringing SwiftUI features to your React Native app. It's like if React Native and SwiftUI had a child. <http://swiftui-react-native.vercel.app>
- [kishikawakatsumi/applelocalization-web](https://github.com/kishikawakatsumi/applelocalization-web): An unofficial Apple localization terms glossary that allows you to search for standard localization texts provided by the Apple platform. <https://applelocalization.com/>
- [margelo/react-native-filament](https://github.com/margelo/react-native-filament): 🐧 A real-time physically based 3D rendering engine for React Native <https://margelo.github.io/react-native-filament/>
- [margelo/react-native-quick-crypto](https://github.com/margelo/react-native-quick-crypto): ⚡️ A fast implementation of Node's `crypto` module written in C/C++ JSI <https://margelo.com>
- 🌟 [jaredh159/tailwind-react-native-classnames](https://github.com/jaredh159/tailwind-react-native-classnames): simple, expressive API for tailwindcss + react-native
- [mrzachnugent/react-native-reusables](https://github.com/mrzachnugent/react-native-reusables): Universal shadcn/ui for React Native featuring a focused collection of components - Crafted with NativeWind v4 and accessibility in mind. <https://rnr-docs.vercel.app>
- 🌟 [OP-Engineering/op-sqlite](https://github.com/OP-Engineering/op-sqlite): Fastest SQLite library for react-native by @ospfranco
- [nativewind/nativewind](https://github.com/nativewind/nativewind): React Native utility-first universal design system - powered by Tailwind CSS <https://nativewind.dev>
  - [Nativewind: Speeding up Styling in React Native](https://hashrocket.com/blog/posts/nativewind-speeding-up-styling-in-react-native): How Nativewind can speed up your React Native Development
- [LovesWorking/rn-better-dev-tools](https://github.com/LovesWorking/rn-better-dev-tools): Beautiful macOS app for debugging React Query in ANY React-based application (Mobile, Web, TV, VR). Monitor queries across devices in real-time with a gorgeous native interface. Features device management, query visualization, state simulation, and automatic production safety. Works with React Native, React Web, Next.js, Expo, and any platform where
- [WrathChaos/react-native-bounceable](https://github.com/WrathChaos/react-native-bounceable): 🚀 Animate and bounce any component with RNBounceable for React Native <https://freakycoder.com>
- [bbernag/react-native-date](https://github.com/bbernag/react-native-date): High-performance native date library for React Native, powered by C++ and [Nitro Modules](https://nitro.margelo.com/) <https://bbernag.github.io/react-native-date/>
- [gh:pioner92/react-native-turbo-base64](https://github.com/pioner92/react-native-turbo-base64): ⚡ The fastest base64 encoding/decoding library for React Native. Up to 10x faster with optimized C++ and JSI bindings.
- [gh:maplibre/maplibre-react-native](https://github.com/maplibre/maplibre-react-native): MapLibre React Native – Interactive vector tile maps with MapLibre Native in Expo and React Native supporting Android & iOS. <http://maplibre.org/maplibre-react-native/>

### UI

- [NativeBase: Universal Components for React & React Native](https://nativebase.io/): NativeBase 3.0 lets you build consistently across android, iOS & web. It is inspired by the Styled System and is accessible, highly themeable, and responsive.
- [akveo/react-native-ui-kitten](https://github.com/akveo/react-native-ui-kitten): 💥 React Native UI Library based on Eva Design System 🌚✨Dark Mode <https://akveo.github.io/react-native-ui-kitten/>
- [wix/react-native-ui-lib](https://github.com/wix/react-native-ui-lib): UI Components Library for React Native <https://wix.github.io/react-native-ui-lib/>
- 🌟 [gluestack/gluestack-ui](https://github.com/gluestack/gluestack-ui): Universal headless components for React Native, Next.js & React with beautiful & optional styling (alpha) <https://gluestack.io/>
- 🌟 [jpudysz/react-native-unistyles](https://github.com/jpudysz/react-native-unistyles): Level up your React Native StyleSheet <https://unistyl.es>
- [Unistyles-OSS/uniwind](https://github.com/Unistyles-OSS/uniwind): From the creators of Unistyles: The fastest Tailwind bindings for React Native <https://docs.uniwind.dev>
- [Shopify/restyle](https://github.com/Shopify/restyle): A type-enforced system for building UI components in React Native with TypeScript. <https://shopify.github.io/restyle/>
- [gh:margelo/react-native-graph](https://github.com/margelo/react-native-graph): 📈 Beautiful, high-performance Graphs and Charts for React Native built with Skia <https://margelo.com/>

### Examples

- [saulamsal/netflix-ui](https://github.com/saulamsal/netflix-ui)
