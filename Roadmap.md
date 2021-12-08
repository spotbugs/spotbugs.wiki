2021/Dec/8 UPDATE: This roadmap page is inactive.

# Roadmap (WIP)

## [4.0.0](https://github.com/spotbugs/spotbugs/milestone/2)

* [TypeQualifier series should be supported by spotbugs-annotations](https://github.com/spotbugs/spotbugs/issues/437)
* [Make SpotBugs annotation supporting Type Parameter](https://github.com/spotbugs/spotbugs/issues/470)
* [Remove dependency on JSR305 annotations](https://github.com/spotbugs/spotbugs/issues/421)

## Backlog

* Run analysis in parallel, to use multiple CPU cores
* Try to get rid of BCEL and migrate detectors one by one to ASM (BCEL is memory/perofomance killer)
* [SpotBugs detector targeting static files](https://github.com/spotbugs/spotbugs/issues/186)
* [Move built-in detectors to plugin](https://github.com/spotbugs/spotbugs/issues/193)
* Support Incremental Build (to run in pull-request build etc.)
* Support [JSR330](https://jcp.org/en/jsr/detail?id=330) and [JSR250](https://jcp.org/en/jsr/detail?id=250) for detector (e.g. use `@Inject` for `BugReporter` and `AnalysisContext`)
* Support [ServiceLoader](https://docs.oracle.com/javase/9/docs/api/java/util/ServiceLoader.html) to load plugin and/or detector
* Support plugin developers to use Jigsaw module system
