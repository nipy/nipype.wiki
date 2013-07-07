# Roadmap for 1.0 release (Tentative timeframe: Sept)

## Immediate Targets
- Reporting and provenance tracking
- Workflow
  - Semi Auto-connect
  - Nipype workflow grammar: Extend to old yaml spec??
  - Auto-convert
  - Move workflows to [BIPS](http://github.com/INCF/BrainImagingPipelines)
  - Utility workflows (e.g., see: 
- Interfaces
  - Auto-name: Move general functionality to base classes
  - Versioned traits
  - autotesting of metadata to catch spelling mistakes
- Regression and unit tests
  - Use nipy platform testing and travis
  - full coverage on base classes
  - regression tests using [testkraut](http://github.com/neurodebian/testkraut)
- Installation check scripts

## Additional architecture changes
- AutoClone (a la NodeWrapper) + AutoName
- Merge Node, MapNode into a single class (consider integration into BaseInterface)
- Allow for `reducibles` that will aggregate across `iterables` in some way
- Cleanup MapNode parallelization
- Make `iterable` expansion more intelligent

## Doc cleanup
- Clearer but detailed architecture guidelines for developers
- Integrate all tutorials
- Convert all tutorials to IPython notebooks

## OS/Platform updates
- Py3k compatibility
- Windows compatibility

## Miscellaneous
- Take a look at [pypreprocess](https://github.com/neurospin/pypreprocess)
- Additional discussion on BIPS and its future
- Keep backward compatibility in mind
