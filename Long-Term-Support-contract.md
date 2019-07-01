```
v<MAJOR>.<MINOR>.<PATCH>
```

## Patch releases 

When upgrading from X.Y.Z to X.Y.Z+1:

* nothing breaks 
* no new features are introduced. 
* changes aim to just fix minor bugs, typos, etc.

## Minor releases

When upgrading from X.Y.Z to X.Y+1.0:

* Pre-existing APIs never change _i.e._ broken APIs are *not* retired either, new ones are released to replace them. 
* CLI pre-existing commands inputs/outputs don't break, i.e. new flags can be added, not removed.
* State machine may break when severe bug fixes are required.
  * Step-by-step documentation will be provided, to help with the upgrade.
* No guarantee is provided for REST interfaces. REST interfaces inputs/outputs may change.
* Docs updated accordingly (with plenty of warnings and disclaimers)
* New features may be added and shall be maintained under the same contract conditions.
  * New APIs may be introduced
  * New CLI commands may be added.
  * Pre-existing commands may be shipped with new additional flags.

## Major releases

When upgrading from X.Y.Z to X+1.0.0:

* New features for both the SDK and client interfaces (CLI and REST)
* Extensive code refactors
* Breaking state machine and API changes

# Porting guide

Clients will be provided with extensive documentation on how to update their code from an LTS release to the next one.


# Comments
