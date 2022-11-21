These are breaking changes to be expected for the v1 release of merkletreejs

- have methods `getProof`/`getHexProof` respect `hashLeaves` option; currently in v0 it doesn't respect this option (see [issue](https://github.com/merkletreejs/merkletreejs/issues/41))
- rename `verify` to `verifyProof`; method names will be more explicit 

if you have any more feedback, please let me know by creating an issue!