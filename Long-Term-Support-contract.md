```
vMAJ.MIN.PATCH
```

When upgrading from X.Y.Z to X.Y.Z+1, nothing breaks - no new features are introduced. Changes aim to just fix minor bugs, typos, etc.

When upgrading from X.Y to X.Y+1:

* State machine doesn't break unless for bug fixes which state-machine breaking changes are required. 
* No guarantee is provided for REST interfaces. REST interfaces inputs/outputs may change at any time.
* New features may be added and shall be maintained under the same contract conditions.
  * New APIs may be introduced
  * New CLI commands may be added.
  * Pre-existing commands may be shipped with new additional flags.
* Old APIs never change i.e. broken APIs are *not* retired either, new ones are released to replace them. Docs updated accordingly (with plenty of warnings and disclaimers)
* CLI pre-existing commands inputs/outputs don't break, i.e. new flags can be added, not removed.

When upgrading from X to X+1:

Expect new features, extensive code refactors, new state machine.

# Comments
