# Welcome to the dead_time wiki!
---

The Dead Time Control Block is a simple VHDL block to ensure that devices don't experience [shoot through current](https://www.maximintegrated.com/en/glossary/definitions.mvp/term/shoot-through-current/gpk/1040). 

The block is fairly simple consisting of a state machine and a counter.

![Dead Time Block](https://raw.githubusercontent.com/aprgl/dead_time/master/docs/images/dead%20time%20block%20inkscape.png)

The state machine is also pretty straight forward. Need to update this with the new enable signals.
![Dead Time State Machine](https://raw.githubusercontent.com/aprgl/dead_time/master/docs/images/Dead%20Time%20State%20Machine%20-%20Dead%20Time%20State%20Machine.png)

Versioning: (Major version).(Minor version).(Revision number)