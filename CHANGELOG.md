# v1.5.0 (Fri Dec 04 2026)

#### 🚀 Enhancement

- NEWT-3232: Sign with X-Newton-Auth [#214](https://github.com/newt-foundation/newton-sdk/pull/214) ([@wesl-ee](https://github.com/wesl-ee))

#### Authors: 1

- wesl-ee ([@wesl-ee](https://github.com/wesl-ee))

---

# v1.4.2 (Fri Nov 27 2026)

#### 🐛 Bug Fix

- ci: keep working tree clean for auto canary; skip secret-dependent jobs for Dependabot [#216](https://github.com/newt-foundation/newton-sdk/pull/216) ([@denniswon](https://github.com/denniswon))
- ci: publish via npm trusted publishing (OIDC), drop NPM_TOKEN [#215](https://github.com/newt-foundation/newton-sdk/pull/215) ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v1.4.1 (Wed Nov 18 2026)

#### 🐛 Bug Fix

- Merge pull request #213 from newt-foundation/dh/intent-domain-fixed [#213](https://github.com/newt-foundation/newton-sdk/pull/213) ([@Dizigen](https://github.com/Dizigen))
- docs: align the CLI guide with newton-cli 0.7.6 [#212](https://github.com/newt-foundation/newton-sdk/pull/212) ([@Dizigen](https://github.com/Dizigen))
- docs: align VaultKit pages with vaultkit 3.0.0 [#208](https://github.com/newt-foundation/newton-sdk/pull/208) ([@denniswon](https://github.com/denniswon))
- docs: drop em dashes and tighten prose across the site [#209](https://github.com/newt-foundation/newton-sdk/pull/209) ([@denniswon](https://github.com/denniswon))

#### 📝 Documentation

- docs: name Newton Labs and Newton Foundation [#210](https://github.com/newt-foundation/newton-sdk/pull/210) ([@denniswon](https://github.com/denniswon))
- docs: spell onchain and offchain as one word [#207](https://github.com/newt-foundation/newton-sdk/pull/207) ([@denniswon](https://github.com/denniswon))

#### Authors: 2

- David He ([@Dizigen](https://github.com/Dizigen))
- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v1.4.0 (Wed Nov 04 2026)

#### 🚀 Enhancement

- fix: align the SDK, docs and zkTLS example with the gateway [#201](https://github.com/newt-foundation/newton-sdk/pull/201) ([@denniswon](https://github.com/denniswon))

#### 🐛 Bug Fix

- docs: remove the zkTLS guide and tutorial pack [#202](https://github.com/newt-foundation/newton-sdk/pull/202) ([@denniswon](https://github.com/denniswon))
- docs: fix stale policy types and precomputePolicyId reference [#200](https://github.com/newt-foundation/newton-sdk/pull/200) ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v1.3.1 (Sun Nov 01 2026)

#### 🐛 Bug Fix

- fix: drop Buffer from the policy Bytes type [#199](https://github.com/newt-foundation/newton-sdk/pull/199) ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v1.3.0 (Sun Nov 01 2026)

#### 🚀 Enhancement

- feat: delegator support in the SDK [#195](https://github.com/newt-foundation/newton-sdk/pull/195) ([@alecsavvy](https://github.com/alecsavvy) [@denniswon](https://github.com/denniswon))

#### 🐛 Bug Fix

- build: resolve declaration aliases before copying .d.mts [#198](https://github.com/newt-foundation/newton-sdk/pull/198) ([@denniswon](https://github.com/denniswon))
- docs: update the Xerberus pack pages for the /mcp endpoint [#196](https://github.com/newt-foundation/newton-sdk/pull/196) ([@alecsavvy](https://github.com/alecsavvy) [@denniswon](https://github.com/denniswon))
- docs: port privacy language to Vocs and name Newton Labs as operator [#197](https://github.com/newt-foundation/newton-sdk/pull/197) ([@denniswon](https://github.com/denniswon))
- fix(docs): correct signingKey type in createSecureEnvelope [#180](https://github.com/newt-foundation/newton-sdk/pull/180) ([@CryptAm](https://github.com/CryptAm))
- docs: match the favicon to the landing page [#192](https://github.com/newt-foundation/newton-sdk/pull/192) ([@alisonhu-magic](https://github.com/alisonhu-magic))
- docs: fix storeEncryptedSecrets sample (policyAddress) [#194](https://github.com/newt-foundation/newton-sdk/pull/194) ([@drlnewton](https://github.com/drlnewton))
- docs: add Q3 2026 transparency report [#193](https://github.com/newt-foundation/newton-sdk/pull/193) ([@drlnewton](https://github.com/drlnewton))
- docs: align the docs site with the landing-page brand [#191](https://github.com/newt-foundation/newton-sdk/pull/191) ([@alisonhu-magic](https://github.com/alisonhu-magic))
- docs: document ordered policy sets [#190](https://github.com/newt-foundation/newton-sdk/pull/190) ([@vmathur](https://github.com/vmathur))
- docs: add the three Xerberus policy pack pages [#189](https://github.com/newt-foundation/newton-sdk/pull/189) ([@alecsavvy](https://github.com/alecsavvy))

#### Authors: 6

- [@alecsavvy](https://github.com/alecsavvy)
- [@drlnewton](https://github.com/drlnewton)
- Alison Hu ([@alisonhu-magic](https://github.com/alisonhu-magic))
- cryptam ([@CryptAm](https://github.com/CryptAm))
- Dennis Won ([@denniswon](https://github.com/denniswon))
- Vishal Mathur ([@vmathur](https://github.com/vmathur))

---

# v1.2.2 (Fri Sep 25 2026)

#### 🐛 Bug Fix

- Document the Explorer API and dashboard API key access [#188](https://github.com/newt-foundation/newton-sdk/pull/188) ([@alecsavvy](https://github.com/alecsavvy))

#### Authors: 1

- [@alecsavvy](https://github.com/alecsavvy)

---

# v1.2.1 (Thu Sep 24 2026)

#### 🐛 Bug Fix

- fold NewtonPolicyData into NewtonPolicy across the SDK [#187](https://github.com/newt-foundation/newton-sdk/pull/187) ([@wesl-ee](https://github.com/wesl-ee))

#### Authors: 1

- wesl-ee ([@wesl-ee](https://github.com/wesl-ee))

---

# v1.2.0 (Tue Sep 22 2026)

#### 🚀 Enhancement

- send wasmArgs as an array + regenerate bindings [#186](https://github.com/newt-foundation/newton-sdk/pull/186) ([@wesl-ee](https://github.com/wesl-ee))

#### 🐛 Bug Fix

- docs: update Arkham API links [#185](https://github.com/newt-foundation/newton-sdk/pull/185) ([@vmathur](https://github.com/vmathur))
- docs: add Agent Skills onboarding flow [#183](https://github.com/newt-foundation/newton-sdk/pull/183) ([@vmathur](https://github.com/vmathur))

#### Authors: 2

- Vishal Mathur ([@vmathur](https://github.com/vmathur))
- wesl-ee ([@wesl-ee](https://github.com/wesl-ee))

---

# v1.1.1 (Wed Sep 02 2026)

#### 🐛 Bug Fix

- docs: add the six Arkham and Pharos policy pack pages (NEWT-2489) [#184](https://github.com/newt-foundation/newton-sdk/pull/184) ([@alecsavvy](https://github.com/alecsavvy))
- docs: add Q2 2026 transparency report [#182](https://github.com/newt-foundation/newton-sdk/pull/182) ([@vmathur](https://github.com/vmathur))
- docs: update VaultKit and Rego compatibility guides [#181](https://github.com/newt-foundation/newton-sdk/pull/181) ([@vmathur](https://github.com/vmathur))

#### ⚠️ Pushed to `main`

- chore: isolate Claude and Codex guidance files ([@denniswon](https://github.com/denniswon))
- chore: ignore agent-owned sync paths ([@denniswon](https://github.com/denniswon))
- chore(agent-ignore): ignore unified agent transport ([@denniswon](https://github.com/denniswon))

#### Authors: 3

- [@alecsavvy](https://github.com/alecsavvy)
- Dennis Won ([@denniswon](https://github.com/denniswon))
- Vishal Mathur ([@vmathur](https://github.com/vmathur))

---

# v1.1.0 (Fri Jul 24 2026)

#### 🚀 Enhancement

- docs: migrate documentation site from Mintlify to Vocs + Vercel [#179](https://github.com/newt-foundation/newton-sdk/pull/179) ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v1.0.7 (Fri Jul 17 2026)

#### 🐛 Bug Fix

- docs: point docs at newton.xyz and drop legacy protocol pages [#176](https://github.com/newt-foundation/newton-sdk/pull/176) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v1.0.6 (Mon Jul 06 2026)

#### 🐛 Bug Fix

- additional addresses [#175](https://github.com/newt-foundation/newton-sdk/pull/175) ([@alecsavvy](https://github.com/alecsavvy))

#### Authors: 1

- [@alecsavvy](https://github.com/alecsavvy)

---

# v1.0.5 (Thu Jun 25 2026)

#### 🐛 Bug Fix

- feat(sdk) - Sync contract addresses from newton-contracts deployments [#168](https://github.com/newt-foundation/newton-sdk/pull/168) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v1.0.4 (Tue Jun 23 2026)

#### 🐛 Bug Fix

- NEWT-1625: policy packs dashboard tut [#174](https://github.com/newt-foundation/newton-sdk/pull/174) ([@alecsavvy](https://github.com/alecsavvy))
- docs: clarify Newton task manager address [#172](https://github.com/newt-foundation/newton-sdk/pull/172) ([@vmathur](https://github.com/vmathur))
- docs: add Ethereum mainnet production addresses [#170](https://github.com/newt-foundation/newton-sdk/pull/170) ([@vmathur](https://github.com/vmathur))

#### ⚠️ Pushed to `main`

- chore: gitignore update ([@denniswon](https://github.com/denniswon))

#### 📝 Documentation

- Docs: add VaultKit and policy-pack documentation [#161](https://github.com/newt-foundation/newton-sdk/pull/161) ([@vmathur](https://github.com/vmathur) [@albertnbrown](https://github.com/albertnbrown))

#### Authors: 4

- [@alecsavvy](https://github.com/alecsavvy)
- Albert Brown ([@albertnbrown](https://github.com/albertnbrown))
- Dennis Won ([@denniswon](https://github.com/denniswon))
- Vishal Mathur ([@vmathur](https://github.com/vmathur))

---

# v1.0.3 (Thu Jun 18 2026)

#### 🐛 Bug Fix

- Add mainnet policy allowlist guidance to docs [#167](https://github.com/newt-foundation/newton-sdk/pull/167) ([@vmathur](https://github.com/vmathur))

#### Authors: 1

- Vishal Mathur ([@vmathur](https://github.com/vmathur))

---

# v1.0.2 (Wed Jun 17 2026)

#### 🐛 Bug Fix

- rm table of addresses [#166](https://github.com/newt-foundation/newton-sdk/pull/166) ([@alecsavvy](https://github.com/alecsavvy))
- docs: update developer terms effective date [#164](https://github.com/newt-foundation/newton-sdk/pull/164) ([@vmathur](https://github.com/vmathur))
- docs: add developer terms of service [#163](https://github.com/newt-foundation/newton-sdk/pull/163) ([@vmathur](https://github.com/vmathur))
- docs: clarify intent signature signing [#160](https://github.com/newt-foundation/newton-sdk/pull/160) ([@vmathur](https://github.com/vmathur))
- pr comments [#160](https://github.com/newt-foundation/newton-sdk/pull/160) ([@alecsavvy](https://github.com/alecsavvy))
- docs: clarify gateway rpc usage [#160](https://github.com/newt-foundation/newton-sdk/pull/160) ([@vmathur](https://github.com/vmathur))
- docs update [#160](https://github.com/newt-foundation/newton-sdk/pull/160) ([@alecsavvy](https://github.com/alecsavvy))
- wit update [#160](https://github.com/newt-foundation/newton-sdk/pull/160) ([@alecsavvy](https://github.com/alecsavvy))

#### Authors: 2

- [@alecsavvy](https://github.com/alecsavvy)
- Vishal Mathur ([@vmathur](https://github.com/vmathur))

---

# v1.0.1 (Thu Jun 11 2026)

#### 🐛 Bug Fix

- check SPENT_SENTINEL instead of scanning logs in getTaskStatus [#162](https://github.com/newt-foundation/newton-sdk/pull/162) ([@wesl-ee](https://github.com/wesl-ee))

#### Authors: 1

- wesl-ee ([@wesl-ee](https://github.com/wesl-ee))

---

# v1.0.0 (Sat Jun 06 2026)

#### 💥 Breaking Change

- feat!: rename npm package to @newton-xyz/sdk [#159](https://github.com/newt-foundation/newton-sdk/pull/159) ([@denniswon](https://github.com/denniswon))

#### 🚀 Enhancement

- fix: sync contract ABIs from newton-contracts [#157](https://github.com/newt-foundation/newton-sdk/pull/157) ([@wesl-ee](https://github.com/wesl-ee) [@denniswon](https://github.com/denniswon))

#### ⚠️ Pushed to `main`

- chore: gitignore update ([@denniswon](https://github.com/denniswon))

#### Authors: 2

- Dennis Won ([@denniswon](https://github.com/denniswon))
- wesl-ee ([@wesl-ee](https://github.com/wesl-ee))

---

# v0.9.0 (Fri May 08 2026)

#### 🚀 Enhancement

- feat(zktls): add zkTLS Twitter/X SDK, demo app, and tutorial docs [#151](https://github.com/newt-foundation/newton-sdk/pull/151) (jinhypark@newt.foundation [@sigridjineth](https://github.com/sigridjineth) [@denniswon](https://github.com/denniswon) [@jinhypark](https://github.com/jinhypark))

#### Authors: 4

- [@jinhypark](https://github.com/jinhypark)
- Dennis Won ([@denniswon](https://github.com/denniswon))
- jinhypark (jinhypark@newt.foundation)
- Sigrid Jin (ง'̀-'́)ง oO ([@sigridjineth](https://github.com/sigridjineth))

---

# v0.8.3 (Thu Apr 30 2026)

#### 🐛 Bug Fix

- fix: remove stale PolicyData.attestation field from ABI, types, and site docs ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.8.2 (Mon Apr 27 2026)

#### 🐛 Bug Fix

- Newton Protocol key contributor and token characteristic updates [#153](https://github.com/newt-foundation/newton-sdk/pull/153) ([@mintlify[bot]](https://github.com/mintlify[bot]))
- docs: vc docs updates [#147](https://github.com/newt-foundation/newton-sdk/pull/147) ([@hcote](https://github.com/hcote))

#### ⚠️ Pushed to `main`

- docs: sync SDK, CLI, and site docs against protocol source ([@denniswon](https://github.com/denniswon))

#### Authors: 3

- [@mintlify[bot]](https://github.com/mintlify[bot])
- Dennis Won ([@denniswon](https://github.com/denniswon))
- Hunter Cote ([@hcote](https://github.com/hcote))

---

# v0.8.1 (Wed Apr 08 2026)

#### 🐛 Bug Fix

- fix: add policyClient to registerUserData and update HPKE docs [#148](https://github.com/newt-foundation/newton-sdk/pull/148) ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.8.0 (Tue Apr 07 2026)

#### 🚀 Enhancement

- feat: migrate storeEncryptedSecrets from KMS to HPKE [#146](https://github.com/newt-foundation/newton-sdk/pull/146) ([@denniswon](https://github.com/denniswon))

#### ⚠️ Pushed to `main`

- docs: fix about page image alt text, remove duplicate files, restore trailing newline ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.7.1 (Thu Apr 02 2026)

#### 🐛 Bug Fix

- Enhance About page with problem/solution images [#145](https://github.com/newt-foundation/newton-sdk/pull/145) ([@mintlify[bot]](https://github.com/mintlify[bot]))

#### ⚠️ Pushed to `main`

- chore: gitignore plans/ and superpowers/ dirs (managed by .claude sync) ([@denniswon](https://github.com/denniswon))
- docs: add Mintlify AI Assistant instructions and llms.txt ([@denniswon](https://github.com/denniswon))
- docs: fix stale references found in full-repo docs-sync audit ([@denniswon](https://github.com/denniswon))

#### Authors: 2

- [@mintlify[bot]](https://github.com/mintlify[bot])
- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.7.0 (Wed Mar 18 2026)

#### 🚀 Enhancement

- feat: add registerIdentityData writeContract wrapper for identity data registration ([@denniswon](https://github.com/denniswon))

#### 🐛 Bug Fix

- Merge pull request #140 from newt-foundation/feature/sdk-identity-module-v2 [#140](https://github.com/newt-foundation/newton-sdk/pull/140) ([@denniswon](https://github.com/denniswon))
- Merge pull request #141 from newt-foundation/docs/rego-identity-extensions [#141](https://github.com/newt-foundation/newton-sdk/pull/141) ([@denniswon](https://github.com/denniswon))

#### ⚠️ Pushed to `main`

- chore: sync IdentityRegistry ABI with deployed contract (PR #450) ([@denniswon](https://github.com/denniswon))
- docs: update identity docs to match deployed IdentityRegistry contract ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.6.1 (Sat Mar 14 2026)

#### ⚠️ Pushed to `main`

- Revert "feat: add identity module with sendIdentityEncrypted and identityDomainHash" ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.6.0 (Sat Mar 14 2026)

#### 🚀 Enhancement

- feat: add identity module with sendIdentityEncrypted and identityDomainHash ([@denniswon](https://github.com/denniswon))

#### ⚠️ Pushed to `main`

- docs: sync sdk-reference with source, fix error codes, update IDE config ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.5.4 (Fri Mar 13 2026)

#### 🐛 Bug Fix

- Add Newton Verifiable Credential documentation [#136](https://github.com/newt-foundation/newton-sdk/pull/136) ([@vmathur](https://github.com/vmathur) [@Dizigen](https://github.com/Dizigen))

#### Authors: 2

- David He ([@Dizigen](https://github.com/Dizigen))
- Vishal Mathur ([@vmathur](https://github.com/vmathur))

---

# v0.5.3 (Fri Mar 13 2026)

#### 🐛 Bug Fix

- add initialization timestamp to task and task response [#138](https://github.com/newt-foundation/newton-sdk/pull/138) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.5.2 (Thu Mar 12 2026)

#### 🐛 Bug Fix

- enforce typing for kyc user data [#137](https://github.com/newt-foundation/newton-sdk/pull/137) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.5.1 (Thu Mar 12 2026)

#### 🐛 Bug Fix

- feat: implement newton vc methods [#112](https://github.com/newt-foundation/newton-sdk/pull/112) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.5.0 (Wed Mar 11 2026)

#### 🚀 Enhancement

- Merge pull request #116 from newt-foundation/feature/sdk-privacy-apis [#116](https://github.com/newt-foundation/newton-sdk/pull/116) ([@denniswon](https://github.com/denniswon))

#### 🐛 Bug Fix

- docs: restore wasmArgs in frontend integration example [#117](https://github.com/newt-foundation/newton-sdk/pull/117) ([@denniswon](https://github.com/denniswon))
- docs: fix viem imports and plaintext type accuracy in privacy docs [#117](https://github.com/newt-foundation/newton-sdk/pull/117) ([@denniswon](https://github.com/denniswon))
- docs: add privacy API reference, fix console.log leak, correct sdk-reference types [#117](https://github.com/newt-foundation/newton-sdk/pull/117) ([@denniswon](https://github.com/denniswon))
- docs: add pubkey fields and fix stale privacy data flow descriptions [#117](https://github.com/newt-foundation/newton-sdk/pull/117) ([@denniswon](https://github.com/denniswon))
- docs: add privacy layer developer integration guide (NEWT-179) [#117](https://github.com/newt-foundation/newton-sdk/pull/117) ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.4.0 (Wed Mar 11 2026)

#### 🚀 Enhancement

- Merge pull request #115 from newt-foundation/feature/sdk-privacy-module [#115](https://github.com/newt-foundation/newton-sdk/pull/115) ([@denniswon](https://github.com/denniswon))

#### ⚠️ Pushed to `main`

- chore: update gitignore ([@denniswon](https://github.com/denniswon))
- docs: fix broken README examples, secure API key exposure, add missing intent field ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.3.21 (Tue Mar 10 2026)

#### 🐛 Bug Fix

- Mintlify Docs Edits [#130](https://github.com/newt-foundation/newton-sdk/pull/130) ([@mintlify[bot]](https://github.com/mintlify[bot]) [@denniswon](https://github.com/denniswon))
- docs: Search Console verification, image alt text, README links [#129](https://github.com/newt-foundation/newton-sdk/pull/129) ([@denniswon](https://github.com/denniswon))

#### ⚠️ Pushed to `main`

- chore: update package.json author and homepage to newton.xyz ([@denniswon](https://github.com/denniswon))
- docs: fix SDK reference accuracy, migrate gateway URLs, correct license ([@denniswon](https://github.com/denniswon))

#### Authors: 2

- [@mintlify[bot]](https://github.com/mintlify[bot])
- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.3.20 (Mon Mar 09 2026)

#### 🐛 Bug Fix

- make esm outputs explicit .mjs and update exports [#127](https://github.com/newt-foundation/newton-sdk/pull/127) ([@Dizigen](https://github.com/Dizigen))
- docs: SEO optimization across docs site [#128](https://github.com/newt-foundation/newton-sdk/pull/128) ([@denniswon](https://github.com/denniswon))
- docs: fix SEO — unblock per-page titles, add keywords and descriptions [#126](https://github.com/newt-foundation/newton-sdk/pull/126) ([@denniswon](https://github.com/denniswon))
- chore: standardize auth header to Authorization Bearer [#124](https://github.com/newt-foundation/newton-sdk/pull/124) ([@denniswon](https://github.com/denniswon))

#### Authors: 2

- David He ([@Dizigen](https://github.com/Dizigen))
- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.3.19 (Mon Mar 09 2026)

#### 🐛 Bug Fix

- docs: fix security issue, stale signatures, and misleading notes in guides [#125](https://github.com/newt-foundation/newton-sdk/pull/125) ([@denniswon](https://github.com/denniswon))
- docs: remove stale SDK version pins and add demo links [#123](https://github.com/newt-foundation/newton-sdk/pull/123) ([@denniswon](https://github.com/denniswon))
- docs: optimize funnel to reduce quickstart-to-integration drop-off [#122](https://github.com/newt-foundation/newton-sdk/pull/122) ([@denniswon](https://github.com/denniswon))
- docs: import foundation-docs into site/ for co-located documentation [#121](https://github.com/newt-foundation/newton-sdk/pull/121) ([@denniswon](https://github.com/denniswon))
- chore: eliminate all noExplicitAny biome warnings [#120](https://github.com/newt-foundation/newton-sdk/pull/120) ([@denniswon](https://github.com/denniswon))
- test: add unit tests, type-level tests, and attw CI check [#119](https://github.com/newt-foundation/newton-sdk/pull/119) ([@denniswon](https://github.com/denniswon))
- chore: add package quality tooling and fix stale configs [#118](https://github.com/newt-foundation/newton-sdk/pull/118) ([@denniswon](https://github.com/denniswon))

#### ⚠️ Pushed to `main`

- docs: update README to reflect current tooling and fix stale content ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.3.18 (Sat Mar 07 2026)

#### 🐛 Bug Fix

- chore: migrate tooling to Biome, Vitest, and simple-git-hooks [#114](https://github.com/newt-foundation/newton-sdk/pull/114) ([@denniswon](https://github.com/denniswon))

#### Authors: 1

- Dennis Won ([@denniswon](https://github.com/denniswon))

---

# v0.3.17 (Thu Mar 05 2026)

#### ⚠️ Pushed to `main`

- test change ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.16 (Wed Mar 04 2026)

#### 🐛 Bug Fix

- update gateway rpc urls [#111](https://github.com/newt-foundation/newton-sdk/pull/111) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.15 (Tue Feb 17 2026)

#### 🐛 Bug Fix

- update task manager + attestation validator abis to protocol 0.2.0 [#110](https://github.com/newt-foundation/newton-sdk/pull/110) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.14 (Fri Feb 13 2026)

#### 🐛 Bug Fix

- newton public actions supports base sepolia as well [#109](https://github.com/newt-foundation/newton-sdk/pull/109) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.13 (Tue Feb 10 2026)

#### 🐛 Bug Fix

- add prod addresses for base sepolia [#108](https://github.com/newt-foundation/newton-sdk/pull/108) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.12 (Mon Feb 09 2026)

#### 🐛 Bug Fix

- use the signature data returned by gateway instead of computing the b… [#107](https://github.com/newt-foundation/newton-sdk/pull/107) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.11 (Thu Feb 05 2026)

#### 🐛 Bug Fix

- update the typing of evaluate intent direct to be more correct [#106](https://github.com/newt-foundation/newton-sdk/pull/106) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.10 (Thu Feb 05 2026)

#### 🐛 Bug Fix

- return task, taskResponse and blsSignature for evaluateIntentDirect [#102](https://github.com/newt-foundation/newton-sdk/pull/102) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.9 (Thu Feb 05 2026)

#### 🐛 Bug Fix

- add simulate policy functionality [#105](https://github.com/newt-foundation/newton-sdk/pull/105) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.8 (Wed Feb 04 2026)

#### 🐛 Bug Fix

- update sepolia task manager address [#104](https://github.com/newt-foundation/newton-sdk/pull/104) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.7 (Wed Feb 04 2026)

#### 🐛 Bug Fix

- update abis [#103](https://github.com/newt-foundation/newton-sdk/pull/103) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.6 (Thu Jan 29 2026)

#### 🐛 Bug Fix

- Resolve task evals optimistcally [#101](https://github.com/newt-foundation/newton-sdk/pull/101) ([@Dizigen](https://github.com/Dizigen))

#### ⚠️ Pushed to `main`

- popup request implementation ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.5 (Tue Jan 20 2026)

#### 🐛 Bug Fix

- clean up intent request params [#99](https://github.com/newt-foundation/newton-sdk/pull/99) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.4 (Tue Jan 20 2026)

#### 🐛 Bug Fix

- add direct broadcast flag [#98](https://github.com/newt-foundation/newton-sdk/pull/98) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.3 (Fri Jan 16 2026)

#### 🐛 Bug Fix

- add base sepolia support [#97](https://github.com/newt-foundation/newton-sdk/pull/97) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.2 (Thu Jan 15 2026)

#### 🐛 Bug Fix

- update use gateway for task creation [#91](https://github.com/newt-foundation/newton-sdk/pull/91) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.1 (Wed Jan 14 2026)

#### 🐛 Bug Fix

- bump task manager and attestation validator addresses [#96](https://github.com/newt-foundation/newton-sdk/pull/96) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.3.0 (Mon Jan 05 2026)

#### 🚀 Enhancement

- feat: deleted deepsource config and implemented gitleaks [#95](https://github.com/newt-foundation/newton-sdk/pull/95) ([@noahyoshida](https://github.com/noahyoshida))

#### Authors: 1

- [@noahyoshida](https://github.com/noahyoshida)

---

# v0.2.11 (Fri Dec 26 2025)

#### 🐛 Bug Fix

- update task manager address [#94](https://github.com/newt-foundation/newton-sdk/pull/94) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.10 (Wed Dec 03 2025)

#### 🐛 Bug Fix

- update sepolia CAs [#90](https://github.com/newt-foundation/newton-sdk/pull/90) ([@mikeysight](https://github.com/mikeysight))

#### Authors: 1

- Michael Finn ([@mikeysight](https://github.com/mikeysight))

---

# v0.2.9 (Tue Dec 02 2025)

#### 🐛 Bug Fix

- update newton abis [#89](https://github.com/newt-foundation/newton-sdk/pull/89) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.8 (Mon Dec 01 2025)

#### 🐛 Bug Fix

- minor: Intent Signature [#88](https://github.com/newt-foundation/newton-sdk/pull/88) ([@albertnbrown](https://github.com/albertnbrown) [@Dizigen](https://github.com/Dizigen))

#### Authors: 2

- Albert Brown ([@albertnbrown](https://github.com/albertnbrown))
- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.7 (Fri Nov 07 2025)

#### 🐛 Bug Fix

- fix: update WaitForTaskIdResult [#85](https://github.com/newt-foundation/newton-sdk/pull/85) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.6 (Fri Oct 31 2025)

#### 🐛 Bug Fix

- fix: update sepolia task manager and validator addresses [#84](https://github.com/newt-foundation/newton-sdk/pull/84) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.5 (Wed Oct 22 2025)

#### 🐛 Bug Fix

- fix: implement sdk overrides for testing [#82](https://github.com/newt-foundation/newton-sdk/pull/82) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.4 (Tue Oct 21 2025)

#### 🐛 Bug Fix

- fix: update to latest attestation validator and task manager addresses [#81](https://github.com/newt-foundation/newton-sdk/pull/81) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.3 (Thu Oct 16 2025)

#### 🐛 Bug Fix

- fix: update policy methods [#78](https://github.com/newt-foundation/newton-sdk/pull/78) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.2 (Wed Oct 15 2025)

#### 🐛 Bug Fix

- fix: add attestation validator addresses and abis [#77](https://github.com/newt-foundation/newton-sdk/pull/77) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.2.1 (Thu Oct 02 2025)

#### 🐛 Bug Fix

- fix: test version bump [#74](https://github.com/newt-foundation/newton-sdk/pull/74) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.1.0 (Thu Oct 02 2025)

#### 🐛 Bug Fix

- fix: test ci release [#73](https://github.com/newt-foundation/newton-sdk/pull/73) ([@Dizigen](https://github.com/Dizigen))
- fix: test patch ci [#72](https://github.com/newt-foundation/newton-sdk/pull/72) ([@Dizigen](https://github.com/Dizigen))
- fix: undo ci changes ([@Dizigen](https://github.com/Dizigen))
- fix: skip prepare repo step [#71](https://github.com/newt-foundation/newton-sdk/pull/71) ([@Dizigen](https://github.com/Dizigen))
- fix: fetch tags deeply [#70](https://github.com/newt-foundation/newton-sdk/pull/70) ([@Dizigen](https://github.com/Dizigen))
- fix: update readme [#69](https://github.com/newt-foundation/newton-sdk/pull/69) ([@Dizigen](https://github.com/Dizigen))
- fix: clean up change log [#68](https://github.com/newt-foundation/newton-sdk/pull/68) ([@Dizigen](https://github.com/Dizigen))
- fix: update submit eval request function param typings [#67](https://github.com/newt-foundation/newton-sdk/pull/67) ([@Dizigen](https://github.com/Dizigen))
- fix: reset npm version ([@Dizigen](https://github.com/Dizigen))
- fix: refactor spec to mirror onchain interface changes [#66](https://github.com/newt-foundation/newton-sdk/pull/66) ([@khaledmagic](https://github.com/khaledmagic))

#### ⚠️ Pushed to `main`

- 0.1.1 ([@Dizigen](https://github.com/Dizigen))
- release 0.0.11 ([@Dizigen](https://github.com/Dizigen))

#### Authors: 2

- David He ([@Dizigen](https://github.com/Dizigen))
- Khaled Magic ([@khaledmagic](https://github.com/khaledmagic))

---

# v0.0.9 (Wed Oct 01 2025)

#### 🐛 Bug Fix

- fix: add wasm args request argument to submit eval request [#65](https://github.com/newt-foundation/newton-sdk/pull/65) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.0.8 (Tue Sep 30 2025)

#### 🐛 Bug Fix

- fix: mark the npm repo public [#64](https://github.com/newt-foundation/newton-sdk/pull/64) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.0.7 (Tue Sep 30 2025)

#### 🐛 Bug Fix

- fix: update to latest addresses for prover task manager [#62](https://github.com/newt-foundation/newton-sdk/pull/62) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.0.6 (Mon Sep 29 2025)

#### 🐛 Bug Fix

- fix: update mainnet prover task manager address [#61](https://github.com/newt-foundation/newton-sdk/pull/61) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.0.5 (Mon Sep 29 2025)

#### 🐛 Bug Fix

- fix: update prover avs sepolia url [#60](https://github.com/newt-foundation/newton-sdk/pull/60) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.0.4 (Fri Sep 26 2025)

#### 🐛 Bug Fix

- fix: setup policy config encoding [#59](https://github.com/newt-foundation/newton-sdk/pull/59) ([@khaledmagic](https://github.com/khaledmagic))

#### Authors: 1

- Khaled Magic ([@khaledmagic](https://github.com/khaledmagic))

---

# v0.0.3 (Fri Sep 26 2025)

#### 🐛 Bug Fix

- fix: update getTaskStatus in accordance with updated abi specs [#58](https://github.com/newt-foundation/newton-sdk/pull/58) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.0.2 (Thu Sep 25 2025)

#### 🐛 Bug Fix

- fix: update readme [#55](https://github.com/newt-foundation/newton-sdk/pull/55) ([@Dizigen](https://github.com/Dizigen))

#### Authors: 1

- David He ([@Dizigen](https://github.com/Dizigen))

---

# v0.0.1 (Thu Sep 25 2025)

#### 🐛 Bug Fix

- fix: set workflow to main and change license [#54](https://github.com/newt-foundation/newton-sdk/pull/54) ([@khaledmagic](https://github.com/khaledmagic))
- fix: update newton prover task manager addresses [#53](https://github.com/newt-foundation/newton-sdk/pull/53) ([@Dizigen](https://github.com/Dizigen))
- initial commit ([@khaledmagic](https://github.com/khaledmagic))

#### Authors: 2

- David He ([@Dizigen](https://github.com/Dizigen))
- Khaled Magic ([@khaledmagic](https://github.com/khaledmagic))
