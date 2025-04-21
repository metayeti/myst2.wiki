[&larr; Back to Table of Contents](Home)

---

# About myst2

myst2 is a lightweight, highly extensible 2D HTML5 game engine for the modern web.

A continuation of [myst.js](https://github.com/metayeti/myst.js) (a historical project by yours truly), it is a much improved and modernized version with a cleaner architecture, more effective API built on ES6-style classes, and easier integration into modern environments.

This is a pure `<canvas>` engine. It does not deal with any DOM element other than the provided `<canvas>` which the game is rendered to, and virtual (invisible) `<canvas>` elements used under the hood to represent drawable surfaces. If your game includes DOM elements, you will have to manage that on your own.

This engine does not attempt to do anything overly fancy. Its main goals are efficiency, ease of use and providing a robust yet intuitive, class-based and extensible API. It also aims to provide a lot of useful features out of the box, such as math features and common game algorithms.

Since this is a young, fledgling library, your favorite feature may not yet be supported. Users are encouraged to extend functionality, or push a PR if your implementation is of sufficient quality so that your new feature may be enjoyed by all. Please see [CONTRIBUTING.md](https://github.com/metayeti/myst2/CONTRIBUTING.md) for more information.

# Quick Start

There are several ways to create a myst2 project.

## Traditional (distributed .js only)

You can use myst2.js directly from the browser by using the dist/myst2.min.js file which contains the complete library, ready to use.

## Using node + esbuild

This is the recommended approach if you want lightning-fast build times and ease of use.

### Using a node package (recommended for engine users)

This will give you the latest myst2 version to work with.

### Using engine sources directly (recommended for engine developers)

This will let you work with myst2 sources directly.



