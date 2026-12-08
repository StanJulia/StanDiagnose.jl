# StanDiagnose

StanDiagnose.jl wraps `cmdstan`'s `diagnose` method, which compares the
gradients of a Stan Language Program's log density computed by automatic
differentiation with those computed by finite differences.

`CMDSTAN_HOME` is taken from the environment variable `CMDSTAN` (or
`JULIA_CMDSTAN_HOME`); use `set_cmdstan_home!` to set it otherwise.
StanDiagnose re-exports StanBase.

## API

```@autodocs
Modules = [StanDiagnose]
```
