# Third-party notices

DexenChat ships compiled third-party components. Their licenses continue to
apply. This file lists the direct dependencies and their license families;
each package carries its full license text in its own distribution and
repository.

## JavaScript / TypeScript

| Package | License |
| --- | --- |
| react, react-dom | MIT |
| zustand | MIT |
| idb | ISC |
| clsx | MIT |
| lucide-react | ISC |
| react-markdown | MIT |
| remark-gfm | MIT |
| @anthropic-ai/sdk | MIT |
| openai | Apache-2.0 |
| @tauri-apps/api, @tauri-apps/plugin-opener | MIT or Apache-2.0 |

Build-time packages (Vite, TypeScript, Tailwind CSS, oxlint, Playwright) are
not shipped in the app bundle; their licenses still apply to their source.

## Rust

| Crate | License |
| --- | --- |
| tauri | MIT or Apache-2.0 |
| tauri-plugin-log | MIT or Apache-2.0 |
| tauri-plugin-opener | MIT or Apache-2.0 |
| keyring | MIT or Apache-2.0 |
| serde, serde_json | MIT or Apache-2.0 |
| log | MIT or Apache-2.0 |

Transitive dependencies are covered by the licenses declared in `Cargo.lock`.
