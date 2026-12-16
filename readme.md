# Awesome Performance Patches [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 🚀⚡ Awesome lists about performance related patches/PRs.

The purpose of this awesome list is to allow others to learn from performance improvements of the past 📝, so that you can submit your performance improvement sooner or later here as well 🤝.

<sub>The list also includes blog posts without PRs, if they contain enough code to make them useful for this purpose. 
<br>⭐ marks blog posts or articles covering a lot of areas with in-depth explanations.</sub>

**New here?** The [performance course](course/README.md) is a quick, self-paced intro to the findings in this list: 28 short lessons with diagrams and runnable demos.

For Web Performance, there are a few more lists of curated links of talks, newsletters, blogs and more:<br />
➡️ [fabkrum/web-performance-resources](https://github.com/fabkrum/web-performance-resources/blob/master/index.md)
➡️ [imteekay/web-performance-research](https://github.com/imteekay/web-performance-research)
➡️ [nucliweb/webperf-snippets](https://github.com/nucliweb/webperf-snippets)

<sub>Hint: What improves performance might change over time; always re-validate assumptions by using a reliable benchmarking tool such as [mitata](https://github.com/evanwashere/mitata) or [Tachometer](https://nolanlawson.com/2024/08/05/reliable-javascript-benchmarking-with-tachometer/).</sub><br />
<sub>Follow me on [Twitter](https://twitter.com/kurtextrem) for updates.</sub>

## Contents

- [JavaScript](#javascript)
  - [Caching / Doing less work](#caching--doing-less-work)
  - [Data Structures](#data-structures)
  - [Unsorted](#unsorted)
  - [Blog Posts with Code 📖](#blog-posts-with-code-)
    - [Algorithmic](#algorithmic-)
  - [Perf Audits 📝](#perf-audits-)
- [CSS & Rendering](#css--rendering)
  - [Blog Posts with Code 📖](#blog-posts-with-code--1)
    - [Animations 💫](#animations-)
- [HTML & Core Web Vitals](html--core-web-vitals-)
- [TypeScript](#typescript)
- [VSCode](#vscode)

## JavaScript

Patches focused on JavaScript performance improvements. Guides:
<small>

- [nodejs-bench-operations](https://github.com/RafaelGSS/nodejs-bench-operations) might be a good starting point to get an idea of what's fast.
- [MythBusters JS](https://mythbusters.js.org/) - A JavaScript Handbook exploring performance & readability.
- [v8-perf](https://github.com/thlorenz/v8-perf) - Notes and resources related to v8 and thus Node.js performance.
- [Optimizing Javascript for fun and for profit📖](https://romgrk.com/posts/optimizing-javascript) - Excellent post about micro-performance in JavaScript.
- [V8's strings: implementation and optimizations📖](https://iliazeus.github.io/articles/js-string-optimizations-en/) - Sliced strings, how to reduce memory consumption of strings.
- [V8. Working with Strings. Expanding Vocabulary📖](https://blog.frontend-almanac.com/v8-strings) - All of the V8 string types explained.

</small>

### Caching / Doing less work

- [pnpm](https://github.com/pnpm/pnpm/pull/6317) - cache results | [blog post📖](https://jakebailey.dev/posts/pnpm-dt-2/)
- [Speeding up the JavaScript ecosystem by Marvin Hagemeister📖](https://marvinh.dev/blog/speeding-up-javascript-ecosystem/) | ⭐
  - [postcss-plugins](https://github.com/csstools/postcss-plugins/pull/737) - avoid expensive RegExps
  - [svgo](https://github.com/svg/svgo/pull/1716) - avoid casting
  - [svgo](https://github.com/svg/svgo/pull/1717) - avoid double RegExps calls
  - and other topics, such as avoiding inline functions in functions, downtranspilation
- [esquery](https://github.com/estools/esquery/pull/134) - replace `String.prototype.split`, avoid downtranspilation of `for..of`, hoist constants. | [blog post📖](https://marvinh.dev/blog/speeding-up-javascript-ecosystem-part-3/)
- [joypixels/emoji-toolkit](https://github.com/joypixels/emoji-toolkit/pull/57) - cache expensive RegExps result | [blog post📖](https://marvinh.dev/blog/speeding-up-javascript-ecosystem-part-5/)
- [lucagez/slow-json-stringify](https://github.com/lucagez/slow-json-stringify/pull/31) - hoist RegExpses & functions, replace `Array.prototype.map` with `for` loops, use `?.` instead of `||{}`
- [jshttp/cookie](https://github.com/jshttp/cookie/pull/144) - cache `length` of string in `while` loop
- [recharts](https://github.com/recharts/recharts/pull/3953) - avoid expensive DOM calculations by using an early-exit math calculation | [blog post📖](https://belchior.hashnode.dev/improving-recharts-performance-clp5w295y000b0ajq8hu6cnmm)
- [microsoft/node-jsonc-parser](https://github.com/microsoft/node-jsonc-parser/pull/81) - cache frequently used characters in conditions to save memory and make runtime faster
- [ckeditor](https://github.com/ckeditor/ckeditor5/pull/17296) [(PR#2)](https://github.com/ckeditor/ckeditor5/pull/17586) - caches & binary search | [blog post📖](https://ckeditor.com/blog/how-we-made-our-rich-text-editor-load-faster-part-2/)
- [TanStack/start](https://github.com/TanStack/router/pull/6497) - skip React/Vue hooks on the server that aren't reactive during SSR ([PR #2](https://github.com/TanStack/router/pull/6482))

### Data Structures

- [fabian-hiller/valibot](https://github.com/fabian-hiller/valibot/pull/68) - convert `Set` to `Array`
- [pnpm](https://github.com/pnpm/pnpm/pull/6749) - convert objects to `Set` and `Map`
- [preact/signals](https://github.com/preactjs/signals/pull/136) - convert `Set` to Linked Lists, adds lazy value evaluation
- [TanStack/table](https://github.com/TanStack/table/pull/4495) - replace immutable spread calls with mutable arrays | [blog post](https://jpcamara.com/2023/03/07/making-tanstack-table.html)
- [rollup](https://github.com/rollup/rollup/pull/4862) - replace `Set` with `BigInt` | [Mastodon explainer](https://elk.zone/webperf.social/@lukastaegert@webtoo.ls/109882130404793578)
- [parcel-bundler/parcel](https://github.com/parcel-bundler/parcel/pull/9266) - convert graph to array of BitSets, avoid `new` calls, `Uint32Array` + Wasm instead of `BigInt`, array instead of hash map to avoid hashing cost, fast path stack-based depth-first search to avoid recursion | [Twitter explainer](https://twitter.com/devongovett/status/1712169214872867288)
- [parcel-bundler/parcel](https://github.com/parcel-bundler/parcel/pull/9444) - AdjacencyList tuning
- [xpl/ansicolor](https://github.com/xpl/ansicolor/pull/20) - avoid `delete`, optimize for [v8 hidden classes](https://v8.dev/docs/hidden-classes), use JS generators to allow more frequent GC collection
- [Fast JavaScript with Data-oriented Design📖](https://docs.google.com/presentation/d/1yn87uVuB7oXmRX5uMsdu9_DQP7M5a2jO2xKuRl1ERIo/edit#slide=id.g2b61cb63bcc_0_32) - converts `Map` to typed arrays, uses "parallel arrays" for more efficient CPU cache usage | [Video](https://fosdem.org/2024/schedule/event/fosdem-2024-2773-fast-javascript-with-data-oriented-design/)
- [A 400% faster Performance panel through perf-ception📖](https://developer.chrome.com/blog/perf-panel-4x-faster) - replace `Set` with array to reduce memory consumption if uniqueness is guaranteed, discusses downsides of `Map` for frequent and large data sets, because of rehashing | ⭐
- [kikobeats/superlock](https://github.com/Kikobeats/superlock/pull/7) - switches a large array to a linked list to make `shift` an `O(1)` operation
- [microsoft/typescript](https://github.com/microsoft/TypeScript/pull/58928) - makes objects monomorphic by splitting them into 2 objects: one with common properties, one with the rest
- [tldraw](https://github.com/tldraw/tldraw/pull/7364) - encode x,y,z coordinates as 6 bytes (3 Float16 values) = 8 base64 characters to save storage | [Twitter Thread](https://x.com/tldraw/status/1999621373241458699)
- [TanStack/router](https://github.com/TanStack/router/pull/6456) - avoid `delete` ([PR #2](https://github.com/TanStack/router/pull/6515))
- [rocicorp/mono](https://github.com/rocicorp/mono/pull/5801) - replace polymorphic object with monomorphic tuple array

### Unsorted

- [node-semver](https://github.com/npm/node-semver/pull/536/files) - Bit flags instead of string manipulation
- [node-semver](https://github.com/npm/node-semver/pull/528) - `Object#freeze` for lower memory consumption at around equal perf
- [typescript](https://github.com/microsoft/TypeScript/pull/52656) - `var` is faster than `let/const` in the specific use case of TypeScript
- [three.js](https://github.com/mrdoob/three.js/pull/9680) - prevent memory leak from sliced strings
- [graphql-js](https://github.com/graphql/graphql-js/pull/3687) - `for..of` downtranspilation & destructuring optimization
- [preact/signals](https://github.com/preactjs/signals/pull/160) - convert ES6 classes to ES5 classes for higher performance
- [fabianhiller/valibot](https://github.com/fabian-hiller/valibot/pull/104) - lazy evaluation, "is object" check via `var?.constructor !== Object`, array tuples to flat array
- [nodejs/node](https://github.com/nodejs/node/pull/49745) - replace N boolean props with one bitmap
- [fabianhiller/valibot](https://github.com/fabian-hiller/valibot/pull/180#issuecomment-1751250891) - avoid (negative) look-aheads for faster regexp execution
- [ai/nanoid](https://github.com/ai/nanoid/pull/310/files) - re-ordered alphabet for smaller brotli compression
- [astro](https://github.com/withastro/astro/pull/9614) - `AsyncIterable` instead of a `ReadableStream`
- ~[TanStack/query](https://github.com/TanStack/query/issues/6489) - avoid too frequent `setTimeout` & `cancelTimeout`~ -> `setTimeout` appears more expensive than it truly is in DevTools, [see this](https://github.com/TanStack/query/pull/9827#issuecomment-3530614157)
- [react](https://github.com/facebook/react/pull/28569/) - maintain the same object key across the code to avoid causing de-opts
- [typescript](https://github.com/microsoft/TypeScript/pull/58045/files) ([PR #2](https://github.com/microsoft/TypeScript/pull/57977/files)) - ensure objects have a consistent set of properties with a consistent initialization order ("monomorphism"), related to [hidden classes](https://x.com/sebmarkbage/status/1774082541357592739). See also [Monomorphic AST Nodes](https://github.com/microsoft/TypeScript/issues/59198)
- [microsoft/vscode-js-debug](https://github.com/microsoft/vscode-js-debug/pull/2002/) - faster stream splitting
- [fastify](https://github.com/fastify/fastify/pull/5400) - `indexOf` -> `slice` to reduce worst-case runtime duration
- [vitejs/vite](https://github.com/vitejs/vite/pull/12721) - caches repeated `import()` calls ([see also](https://github.com/nodejs/node/issues/52369#issuecomment-2071643229), [tweet](https://twitter.com/cyyynthia_/status/1782152295821492402))
- [nodejs/undici](https://github.com/nodejs/undici/pull/3302) - converts object argument to plain arguments (see also [DevTools & Preact hotpath](https://x.com/Jack_Franklin/status/1763824436799492340), Fastify, [Hermes](https://x.com/tmikov/status/1763790902458560658))
- [unjs/unhead](https://github.com/unjs/unhead/pull/368) - reduces `Promise` use, optimizes arrays to `Set`, replaces `string.split` with `string.indexOf()` + `string.substring()` and more
- [vuejs/core](https://github.com/vuejs/core/pull/11340) - improve SSR perf by avoiding `Promise` creation
- [astro](https://github.com/withastro/astro/pull/13195) - improve SSR perf by avoiding `Promise` creation
- [astro](https://github.com/withastro/astro/pull/10765/changes) - avoid spread
- [ariakit](https://github.com/ariakit/ariakit/pull/4212) - React: avoid too frequent calls to `useSyncExternalStore` ([blog](https://newsletter.ariakit.org/i/151844568/usesyncexternalstore))
- [ariakit](https://github.com/ariakit/ariakit/pull/4860) - Avoid high amount of calls to `addEventListener`
- [mrousavy/nitro](https://github.com/mrousavy/nitro/pull/767) - Replace `path.join` with `str.join`
- [typescript](https://github.com/microsoft/TypeScript/pull/61822/) - Avoid "pass-through" function expressions (`const foo = (str) => bar(str)` -> `const foo = bar`)
- [remix-run/react-router](https://github.com/remix-run/react-router/pull/14084/) - Avoid writing to `new URL().searchParams`, use `new URLSearchParams()` instead.
- [immerjs/immer](https://github.com/immerjs/immer/pull/1188) - At >1020 props (in v8), `{…base}` is faster than `Object.keys()`
- [astro](https://github.com/withastro/astro/pull/15123/) - calling `TextEncode#encode` N times with small strings is slower than 1x with a large string
- [TanStack/router](https://github.com/TanStack/router/pull/6447) - `new URL` can be expensive; use simple checks to prevent obj alloc ([PR #2](https://github.com/TanStack/router/pull/6442), [PR #3](https://github.com/TanStack/router/pull/6516))
- [Tweet](https://x.com/CherryJimbo/status/2026826252787564567) - `os.cpus().length` is slow, prefer `os.availableParallelism()`
- [open-telemetry/opentelemetry-js](https://github.com/open-telemetry/opentelemetry-js/pull/6514) - prefer plain `for..in` and [pre-allocated arrays](https://github.com/open-telemetry/opentelemetry-js/pull/6287) (`new Array(len)`) over `Object.entries` ([PR #2](https://github.com/open-telemetry/opentelemetry-js/pull/5866))
- [rocicorp/mono](https://github.com/rocicorp/mono/pull/5834) - replace Iterators with manual implementation (for loop under the hood)
- [ai/nanoid](https://github.com/ai/nanoid/pull/602) - faster string generation via `Buffer#toString` instead of `str += char` [explainer](https://x.com/sitnikcode/status/2076690054362050811)
- [react](https://github.com/react/react/pull/37086) - `Error.stackTraceLimit = 10` to make throwing `Error` cheaper/faster to run
- [cometkim/unicode-segmenter](https://github.com/cometkim/unicode-segmenter/pull/144) - micro-optimization for the various v8 compilers (turbofan, meglev)
- [oxc-project/oxc](https://github.com/oxc-project/oxc/pull/27816) - prefer `Object.create` over `__proto__`
- [nodejs](https://github.com/nodejs/undici/pull/6366) - avoid `Object.defineProperty(target, "name", ...)` (use Rolldown instead of esbuild) - similar PR: [Skip defining `length`](https://github.com/open-telemetry/opentelemetry-js/pull/7409)

### Blog Posts with Code 📖

- [Adventures in the land of substrings and RegExps](https://mrale.ph/blog/2016/11/23/making-less-dart-faster.html) - replaces regex with manual parsing, lazy getter to avoid string allocation
- [Don’t attach tooltips to document.body](https://atfzl.com/articles/don-t-attach-tooltips-to-document-body/)
- [Bluebird](https://www.reaktor.com/articles/javascript-performance-fundamentals-make-bluebird-fast) - minimize function object allocation, use bit flags
- [Maybe you don't need Rust and WASM to speed up your JS](https://mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-js.html) - post covering insights into various JavaScript engines and low level optimizations | ⭐
- [Confluence Whiteboards](https://www.atlassian.com/engineering/rendering-like-butter-a-confluence-whiteboards-story) - DOM event delegation, Finite State Machines, Entity Component System, WebGL optimization | ⭐
- [That time I 10x'd a TI-84 emulator's speed by replacing a switch-case](https://artemis.sh/2022/08/07/emulating-calculators-fast-in-js.html) - avoid really big `switch..case` statements, replace by manual instruction tables (using arrays)
- [Understanding why our build got 15x slower with Webpack 5](https://www.tines.com/blog/understanding-why-our-build-got-15x-slower-with-webpack-5) - avoid `Symbol.isConcatSpreadable`
- [A Tale of a JavaScript Memory Leak](https://www.just-bi.nl/a-tale-of-a-javascript-memory-leak/) - when working with global RegExp's (`/g`) and very large strings, make sure to check for memory leaks in V8/Chromium (possibly also includes other string functions like `substring`, `slice`, `trim` due to [v8/2869](https://bugs.chromium.org/p/v8/issues/detail?id=2869)
- [High-performance input handling on the web](https://nolanlawson.com/2019/08/11/high-performance-input-handling-on-the-web/) - avoid layout trashing by splitting `requestAnimationFrame` into one for DOM reads and one for DOM writes
- [[Typia] Hidden Class Optimization of v8 Engine](https://dev.to/samchon/secret-of-typia-how-it-could-be-20000x-faster-validator-hidden-class-optimization-in-v8-engine-1mfb) | ⭐
- [npm scripts](https://marvinh.dev/blog/speeding-up-javascript-ecosystem-part-4/) - see also [Reducing overhead of npm run](https://viniciusl.com.br/posts/2024/06/29-reducing-overhead-of-npm-run/) - load modules lazily (_caution: switching to `Intl.Collator` might nowadays be slower._)
- [How to optimize Date format operations](https://webperf.tips/tip/date-formatting/) - prefer `Intl.DateTimeFormat` over `Date.toLocaleDateString`
- [My Node.js is a bit Rusty](https://gal.hagever.com/posts/my-node-js-is-a-bit-rusty) - replaces a JS based file parser with a Rust napi implementation for faster execution speed and less memory usage
- [Dragging React performance forward](https://medium.com/@alexandereardon/dragging-react-performance-forward-688b30d40a33) & [Introducing Pragmatic drag and drop 🎥](https://www.youtube.com/watch?v=5SQkOyzZLHM)
- [Template engine with streaming capability](https://lorenzofox.dev/posts/html-streaming-part-2/) - avoid creating too many promises, avoid creating too many `ReadableStream`'s
- [The story of a V8 performance cliff in React](https://v8.dev/blog/react-cliff) - initialize `Double`s via `Number.NaN` instead of `0` or `null`, initialize numeric fields with `0` instead of `null`
- [Sneaky React Memory Leaks II: Closures Vs. React Query](https://schiener.io/2024-05-29/react-query-leaks) - avoid memory leaks in React by using custom hooks
- [Promise chaining memory leak](https://cribl.io/blog/promise-chaining-memory-leak/) - avoid creating too long promise chains; as those cannot be garbage collected
- [Canvas optimization & guide to chrome performance devtools tab](https://blog.jiayihu.net/comprenhensive-guide-chrome-performance/)
- [Why is spawning a new process in Node so slow?](https://blog.val.town/blog/node-spawn-performance/) - various methods to improve the performance of spawning subprocesses / threads on Deno/Node/Bun
- [Lazy Fields for 30x speedup without Decorators or Transforms](https://joist-orm.io/blog/lazy-fields/) - `Object.create(Foo.prototype)` over `new Foo()` plus getters to reduce initialization overhead
- [The fastest JS color library](https://romgrk.com/posts/color-bits/) - Fast hex parsing, lookup arrays to avoid repeated string allocs, avoid `>>> 0` | ⭐
- [5x SSR Throughput: Profiling SSR Hot Paths in TanStack Start](https://tanstack.com/blog/tanstack-start-5x-ssr-throughput) - how to profile, multiple perf PRs & explanations | ⭐
- [Making React Testing Library Tests 43% Faster](https://sigh.dev/posts/making-react-testing-library-faster/)
- [TanStack Virtual just got a lot faster, and finally handles iOS](https://tanstack.com/blog/tanstack-virtual-perf-and-ios) - various things, e.g. Float64Array
- [How we accidentally made route matching more performant by aiming for correctness](https://tanstack.com/blog/tanstack-router-route-matching-tree-rewrite) - Bitmasks, Uint16Array
- [Optimizing objects with null prototypes](https://adventures.nodeland.dev/archive/optimizing-objects-with-null-prototypes/) - prefer `Object.setPrototypeOf({ ... }, null)` or classes with a null prototype over `Object.create(null)`

#### Algorithmic 📖

- [High Performance Text Parsing Using Finite State Machines](https://hackernoon.com/high-performance-text-parsing-using-finite-state-machines-fsm-6d3m33j9) - replace RegExps with Finite State Machines
- [How to Compare Arrays in JavaScript Efficiently](https://dev.to/doabledanny/how-to-compare-arrays-in-javascript-efficiently-1p0) - use Frequency Counter Objects to reduce the Big O complexity from `O(n²)` to `O(n)`

### Perf Audits 📝

- [Web performance case study: Wikipedia page previews](https://techblog.wikimedia.org/2020/11/23/web-performance-case-study-wikipedia-page-previews/) - avoid layout trashing
- [npm install is slower with a progress bar](https://github.com/npm/npm/issues/11283#issuecomment-175246823) - the curious case where a progress bar made `npm i` significantly slower, due to expensive CLI/draw calls - solved by throttling
- [CNet, Times, Wikipedia, Google Play perf audits](https://docs.google.com/document/d/1K-mKOqiUiSjgZTEscBLjtjd6E67oiK8H2ztOiq5tigk/view#heading=h.hz6e7660btmo) - 2015
- [NYTimes perf audit](https://docs.google.com/document/d/1Oax3j0-wsYlNQCfgJTtPHlOWJ-ilRvk-I9E3mhiyl5I/edit#heading=h.mxlya9axneww) - 2017
- [Notion perf audit](https://3perf.com/blog/notion/) - defer JS, Babel tweaks, code splitting, caching and more
- [Walmart perf audit](https://iamakulov.com/notes/walmart/) - remove old polyfills, CSS & font tweaks
- [Causal perf audit](https://3perf.com/blog/causal/) - React performance tweaks
- [Uber Eats](https://webperf.tips/tip/uber-eats-dom-parsing/) - avoid too many frequent calls to `DOMParser`

## CSS & Rendering

Patches focused on CSS performance improvements.

- [nuka-carousel](https://github.com/FormidableLabs/nuka-carousel/pull/796) - removes huge layers by fixing negative `z-index`
- [mui/mui-x](https://twitter.com/olivtassinari/status/1774145311419634101) - collection of MUI improvements:
  - [recalculate style](https://github.com/mui/mui-x/pull/12019) - avoiding updating CSS variables on parents for shorter "recalculate style" tasks
  - [layerize](https://github.com/mui/mui-x/pull/11924) - make "layerize" tasks shorter by avoiding creating many layers
  - [scroll direction](https://github.com/mui/mui-x/pull/12353) - emphasize scroll direction for optimistic updates
- [nolanlawson/emoji-picker-element](https://github.com/nolanlawson/emoji-picker-element/pull/445) [(#2)](https://github.com/nolanlawson/emoji-picker-element/pull/450) - [Improving rendering performance with CSS content-visibility📖](https://nolanlawson.com/2024/09/18/improving-rendering-performance-with-css-content-visibility/)
- [anomalyco/opencode](https://github.com/anomalyco/opencode/pull/42952) - replace CSS opacity animations with APNG to reduce CPU usage

### Blog Posts with Code 📖

- [FLIP Your Animations](https://aerotwist.com/blog/flip-your-animations/) - Must read article for understanding CSS animation performance. | ⭐
- [Selector performance](https://blogs.windows.com/msedgedev/2023/01/17/the-truth-about-css-selector-performance/) - guidelines for performant CSS selectors
- [Need cheap paint? Use getComputedStyle().opacity](https://webventures.rejh.nl/blog/2022/getcomputedstyle-element-opacity/) - replace double `requestAnimationFrame` callbacks for higher perf
- [Style performance and concurrent rendering](https://nolanlawson.com/2022/10/22/style-performance-and-concurrent-rendering/) - analyzes frequent style inserts with React concurrent rendering
- [Style scoping versus shadow DOM: which is fastest?](https://nolanlawson.com/2022/06/22/style-scoping-versus-shadow-dom-which-is-fastest/) - shadow DOM styles are slightly faster than class-prefixes
- [CSS runtime performance🎥](https://nolanlawson.com/2023/01/17/my-talk-on-css-runtime-performance/) - summary presentation of the 2 links above
- [Benchmarking the performance of CSS `@property`](https://web.dev/blog/at-property-performance) - registering `@property`'s has a cost, but once done is faster than regular props
- [View Transitions Applied: More performant `::view-transition-group(*)` animations](https://www.bram.us/2025/02/07/view-transitions-applied-more-performant-view-transition-group-animations/) - Optimize View Transition performance by calculating animation delta's upfront
- [On Rendering diffs](https://pierre.computer/writing/on-rendering-diffs) - master class on very fast virtualization, including a novel "Inverse Sticky Technique" | ⭐
- [border-radius can cost you 45 MB of GPU](https://x.com/penzington/status/2098513892460708142) - use an equal border-radius for less GPU usage

#### Animations 💫

- [Animation performance](https://motion.dev/guides/performance) - guidelines for performant CSS/JS animations
- [Animating a blur](https://developer.chrome.com/blog/animated-blur/) - animating blur's the performant way
- [CSS Box Shadows and Optimize Performance](https://www.sitepoint.com/css-box-shadow-animation-performance/) - animating box shadows the performant way
- [Text shimmer animations](https://x.com/devongovett/status/2092991811157463500) - use `translate` and `mask` instead of `background-position` to render text shimmers

## HTML & Core Web Vitals 📈

Patches focused on HTML & Core Web Vitals performance improvements.

- [sentry](https://github.com/getsentry/sentry/pull/64165) - replaces React's `autofocus` implementation with manual focus in the next task for improved INP
- [radix-ui/primitives](https://github.com/radix-ui/primitives/pull/2855) - sets CSS inline style on `<body>` _after_ giving the browser a chance to paint for improved INP
- [nkzw-tech/athena-crisis](https://github.com/nkzw-tech/athena-crisis/pull/32) - moves rendering of 1000 images from `<img>` to canvas to drastically reduce memory footprint

Guides: 
- [SVG icon stress test📖](https://cloudfour.com/thinks/svg-icon-stress-test/) - benchmarks the best way to embed `<svg>`s
- [Avoid an excessive DOM size📖](https://developer.chrome.com/docs/lighthouse/performance/dom-size/)
- [Redirect Liquidation📖](https://calendar.perfplanet.com/2021/redirect-liquidation/) - remove redirects using the Edge
- [Fastest Way of Passing State to JavaScript, Re-visited📖](https://kurtextrem.de/posts/state-revisited) - use `JSON.parse` and fake script tags for passing states from server to client
- [Techniques for bypassing CORS Preflight Requests to improve performance📖](https://webperf.tips/tip/optimizing-cors/) - optimize CORS requests by avoiding `OPTIONS` requests
- [Use text-wrap: balance; to improve design and INP📖](https://www.erwinhofman.com/blog/use-text-wrap-balance-to-improve-inp/) - replace JS based text balancers with the CSS prop
- [INP on HTTPArchive📖](https://twitter.com/rick_viscomi/status/1754882706951864731) - defer offscreen components to improve early-load INP
- [How PubTech reduced INP by up to 64%📖](https://web.dev/case-studies/pubconsent-inp) - "lazy de-rendering", by setting `display:none` first and then remove DOM nodes using `requestIdleCallback`; yield functions for high and background priority
- [Optiming INP: Deep Dive 🎥](https://www.youtube.com/watch?v=cmtfM4emG5k) - yield to main thread, avoid layout trashing, avoid expensive polyfills and css props
- [Speed up your Playwright tests📖](https://argos-ci.com/blog/speed-up-playwright)
- [Speed Up Your Playwright Scripts with Request Interception📖](https://www.checklyhq.com/blog/speed-up-playwright-scripts-request-interception/) - intercept and cancel requests unrelated to your tests
- [Better Code Rendering Through Virtualization📖](https://sentry.engineering/blog/better-code-rendering-through-virtualization) - virtualization with a textarea for Ctrl+F, disabling Pointer Events for Smoother Scrolling
- [How Preply improved INP on a Next.js application (without React Server Components and App Router)📖](https://medium.com/preply-engineering/how-preply-improved-inp-on-a-next-js-application-without-react-server-components-and-app-router-491713149875)


## TypeScript

Patches focused on TypeScript runtime performance improvements (e.g. running `tsc`). The TS team also has a dedicated [wiki page](https://github.com/microsoft/TypeScript/wiki/Performance). [Attest](https://github.com/arktypeio/arktype/tree/2.0/ark/attest#benches) can help you benchmark.

- [sentry](https://github.com/getsentry/sentry/pull/30847) - avoid large unions in favor of `interface`s
- [tRPC](https://twitter.com/s4chinraja/status/1570658634039984128) - avoid disabling the lazy evaluation of TypeScript types
- [TanStack/router](https://github.com/TanStack/router/pull/1453)

Guides 📖:
- [An approach to optimizing TypeScript type checking performance](https://www.edgedb.com/blog/an-approach-to-optimizing-typescript-type-checking-performance)
- [TypeScript Performance in TanStack Table V9](https://tanstack.com/blog/tanstack-table-v9-typescript-performance) - How to benchmark types; use interfaces over conditional-intersection aliases; annotate invariant type parameters with `in out` where possible; and more

## VSCode

- [Speeding up VSCode extensions in 2022📖](https://jason-williams.co.uk/posts/speeding-up-vscode-extensions-in-2022/)

## Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.
