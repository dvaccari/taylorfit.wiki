Welcome to the taylorfit wiki!
## What is TaylorFit?

TaylorFit is a multivariate polynomial regression application that fits data to
a predictive model consisting of a polynomial function, such as

`f(x, y) = ax + by + cxy`

where `x`, `y`, and `xy` are terms selected by the user, and `a`, `b`, and `c`
are coefficients determined using least squares regression.


## On the Web

The application works entirely client-side in your browser, so there's no need
to download or install anything and no need to create an account. In order to
be reasonably efficient, TaylorFit utilizes specific JavaScript primitives and
browser capabilities that emulate native execution.

## Where to Start
[Architecture](/dvaccari/taylorfit/wiki/Architecture) - 
Explains the way different parts of the program interact with each other. Read this before you start implementing.

[Installation](/dvaccari/taylorfit/wiki/Installation) - 
Explains how to set up a development environment.

[Data Treatment](/dvaccari/taylorfit/wiki/Data-Treatment) -
Discusses the processing of data after it is handed over to the engine. What goes on behind the scenes mathematically.

[Engine API](/dvaccari/taylorfit/wiki/Engine-API) -
Docs for interacting with the engine, whether via a web worker's `postMessage()` or with a WebSocket.