# Design Methodology

This page explains the design decisions and rationale behind the architecture of the simulation engine.

TODO - this page is incomplete

## Why "goalspace"?
- Can handle goal space with different structures
    - Eg. dynamic goal change, simultaneous, conflicting goals, etc.
- Goal scale: self, environment, abstract space/infinite
- Goal structure/complexity: conflicting, simultaneouss


## Why narrative/textual (vs 3D, etc or using other existing simulation enginees)

- Explain how we can add other models that coarse grain data and become part of the system…configurable agents. - presently just alms


# Why scenario-based?

## Why DCS instead of spectific tasks like "grab that X"

## Why not task completion?
...do you get it and can you do it are different

## Why synchronous responses? (ie. turn-taking)
If its useful in later versions we can add simultaneous responses...this is more natural for many cog systems but for a first proof of concept its not necessary to see if it can work and test the viability of the system. However it may be a better design....or it may add unnessessary complication that doesn't add value. If we add it we need to ask/answer how it adds value. it will requre updating some core modules and interface since both can talk/reply simultaneiously. It also makes recording/reviewing transcripts easier for now.
