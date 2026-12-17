# Hollow March artifacts

The artifact catalogue shared by Hollow March and the Hollow March 3D world: one million procedural artifacts, each rebuilt from its number with its own look, description, rarity, perks and effect.

```js
import {artifact, dropFor, artifactRanks} from './src/artifact.mjs'

artifact(7).name             // "Chain Diver’s Sealed Quicksilver Idol"
dropFor('seed:42|depth:3')   // the artifact a finished run drops
```

`npm test` walks the whole catalogue and checks that every id, look and description is unique.

The rules are in [docs/SPEC.md](docs/SPEC.md).
