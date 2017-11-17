so given that the documentation consists of a list of rules that are applied, I suppose the way I'd map the semver principles onto it is:

* if a new rule is added, that's a breaking change and so a new major release

* if a rule is _removed_ then it's (in a funny sort of way) a new feature, because something additional is allowed and so is a minor release

* if a rule is changed to be more permissive, then it's a minor release.

* if it's a change to fix an inconsistency between the documented rules and the actual rules then that'd be a bugfix and thus a patch release