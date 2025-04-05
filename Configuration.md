Configuration for `csp-bot` classes is driven by [`ccflow`](https://github.com/Point72/ccflow).
`ccflow` leverages [Pydantic](https://docs.pydantic.dev/latest/) for type validation, and combines it with [Hydra](https://hydra.cc/) / [OmegaConf](https://omegaconf.readthedocs.io/en/2.3_branch/) for config-driven initialization.
The [`ccflow` examples](https://github.com/Point72/ccflow/wiki/First-Steps) provide a nice overview of its functionality.

In the context of `csp-bot`, this means that we can control commands, backends, and their respective configuration, all from a convniient and extensible set of yaml files.

Here is an example of a yaml-based configuration for the standard Slack-based chatbot:

TODO
