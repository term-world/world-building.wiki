This page serves as a landing page/checklist for all of the work required to bring `term-world` to a `1.0.0`. It is organized into [Curriculuar](#Curriculum) and [Technical](#Techical) requirements. This project cannot achieve `1.0.0` status until all of the objectives identified here are met. This page is definitely subject to major change and discussion.

## Curriculum

`TODO`: Populate curricular needs. To be determined.

## Technical

### `TNN`

`Status`: nearing completion

Honestly, we need a better start page.

### `inventory` system

`Status`: nearing completion

The `inventory` system currently provides users the ability to "pick up" (`get`), "put down" (`drop`), destroy (`remove`; should update to `trash`), and use (`use`) items in `term-world`.

These items must be of `ItemSpec`, `FixtureSpec`, or `BoxSpec` types. Current inventory volume is limited to `10` slots.

#### Wishlist

* volume-expanding bags (i.e. backpacks)
* presents (`BoxSpec`) which have a random or hidden outcome
  * users can't know what they'll get until they open it

### `marketplace` system

`Status`: not started

Dependent on `inventory`; `chompchange`. System allows users to list items they've created for sale (direct profit via currency). Part terminal service, part VSCode web plugin.

### `governance` system

`Status`: proof-of-concept

All class votes need to take place via a student-developed and maintained governance system. There are vestiges of this development spread throughout the current code base, though nothing yet cohesive. This work leverages CouchDB, a noSQL database with arbitrary document-based record creation. This is available at [fauxton.cdr.theterm.world](https://fauxton.cdr.theterm.world). I (@dluman) have forgotten the password.

Again, specific development notes and discussion are housed on a separate wiki page.

### `chompchange` system

`Status`: not started

`ChompChange` is the cryptocurrency through which students are rewarded for contributions to `term-world`. This is a centralized blockchain, though we should/could be open to others running nodes to validate transactions. This currency structures itself around a model we call "Proof of Labor" which incentivizes regular, moderate `commit`s, rather than single-feature `commit`s which combine _all_ work into one major `push`. 

This work will be described on a separate wiki page.