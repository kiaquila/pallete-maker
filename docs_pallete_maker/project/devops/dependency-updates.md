# Dependency Update Ledger

This ledger records reviewed dependency updates that change the repository
toolchain or CI runtime without changing the product contract. Each entry is
validated by the repository's required checks before merge.

| PR  | Dependency            | Update            | Scope                              |
| --- | --------------------- | ----------------- | ---------------------------------- |
| #26 | Prettier              | 3.8.1 → 3.9.6     | Development formatting tool        |
| #27 | Claude Code Action    | 1.0.99 → 1.0.185  | Inactive Claude workflow runtime   |
| #27 | OSV Scanner Action    | 2.3.5 → 2.3.8     | Dependency vulnerability scan      |
| #28 | html-validate         | 10.11.3 → 11.6.0  | HTML validation; Node ≥22.22/24.8  |
| #29 | actions/checkout      | v4/v6 → 7.0.1     | GitHub Actions repository checkout |
| #30 | pnpm/action-setup     | 4.3.0 → 6.0.10    | GitHub Actions pnpm setup          |
| #31 | actions/github-script | 8.0.0 → 9.0.0     | GitHub Actions API scripting       |
| #32 | Tailwind CSS + CLI    | 3.4.19 → 4.3.3    | CSS compiler and generated styles  |
| #33 | actions/setup-node    | 4.4.0 → 7.0.0     | GitHub Actions Node.js setup       |
| #34 | html-validate         | 11.6.0 → 11.6.2   | Development HTML validation tool   |
| #35 | Claude Code Action    | 1.0.185 → 1.0.194 | Inactive Claude workflow runtime   |
| #35 | OSV Scanner Action    | 2.3.8 → 2.5.1     | Dependency vulnerability scan      |
| #36 | Claude Code Action    | 1.0.194 → 1.0.211 | Inactive Claude workflow runtime   |
| #37 | html-validate         | 11.6.2 → 11.11.0  | Development HTML validation tool   |
| #38 | pnpm/action-setup     | 6.0.10 → 6.1.0    | GitHub Actions pnpm setup          |
| #38 | Claude Code Action    | 1.0.211 → 1.0.217 | Inactive Claude workflow runtime   |
| #39 | html-validate         | 11.11.0 → 11.14.0 | Development HTML validation tool   |
| #40 | Claude Code Action    | 1.0.217 → 1.0.224 | Inactive Claude workflow runtime   |
| #40 | OSV Scanner Action    | 2.5.1 → 2.6.0     | Dependency vulnerability scan      |
| #41 | html-validate         | 11.14.0 → 11.15.0 | Development HTML validation tool   |
| #42 | Claude Code Action    | 1.0.224 → 1.0.231 | Inactive Claude workflow runtime   |
| #43 | html-validate         | 11.15.0 → 11.16.0 | Development HTML validation tool   |
| #44 | html-validate         | 11.16.0 → 11.16.1 | HTML validation and 70-test CI     |
| #44 | Prettier              | 3.9.6 → 3.9.9     | Formatting checks across repo      |
| #44 | @parcel/watcher       | 2.5.1 → 2.6.0     | Remove vulnerable braces chain     |
| #44 | source-map-js         | 1.2.1 → 1.2.2     | Remediate GHSA-68fv-2mgg-jv7q      |
| #45 | Claude Code Action    | 1.0.231 → 1.0.236 | Inactive Claude workflow runtime   |
| #46 | Claude Code Action    | 1.0.236 → 1.0.242 | Inactive Claude workflow runtime   |
| #47 | html-validate         | 11.16.1 → 11.16.2 | Development HTML validation tool   |
| #50 | actions/setup-node    | 7.0.0 → 7.1.0     | GitHub Actions Node.js setup       |
| #50 | Claude Code Action    | 1.0.242 → 1.0.248 | Inactive Claude workflow runtime   |
| #50 | OSV Scanner Action    | 2.6.0 → 2.7.0     | Dependency vulnerability scan      |
| #51 | Prettier              | 3.9.9 → 3.9.10    | Formatting checks across repo      |
| #56 | Claude Code Action    | 1.0.248 → 1.0.254 | Inactive Claude workflow runtime   |
| #57 | html-validate         | 11.16.2 → 11.16.4 | Development HTML validation tool   |
| #59 | Claude Code Action    | 1.0.254 → 1.0.263 | Inactive Claude workflow runtime   |
| #60 | html-validate         | 11.16.4 → 11.17.0 | Development HTML validation tool   |
| #61 | Claude Code Action    | 1.0.263 → 1.0.266 | Inactive Claude workflow runtime   |
| #62 | html-validate         | 11.17.0 → 11.18.0 | Development HTML validation tool   |
| #65 | Tailwind CSS + CLI    | 4.3.3 → 4.3.5     | CSS compiler and generated styles  |
| #65 | html-validate         | 11.18.0 → 11.21.0 | Development HTML validation tool   |
| #67 | html-validate         | 11.21.0 → 11.21.1 | Development HTML validation tool   |
| #67 | Prettier              | 3.9.10 → 3.10.1   | Formatting checks across repo      |
| #68 | Claude Code Action    | 1.0.276 → 1.0.286 | Inactive Claude workflow runtime   |
| #69 | Claude Code Action    | 1.0.286 → 1.0.290 | Inactive Claude workflow runtime   |
| #70 | html-validate         | 11.21.1 → 11.24.0 | Development HTML validation tool   |
| #71 | actions/setup-node    | 7.1.0 → 7.2.0     | GitHub Actions Node.js setup       |
| #71 | Claude Code Action    | 1.0.290 → 1.0.296 | Inactive Claude workflow runtime   |
| #72 | html-validate         | 11.24.0 → 11.27.0 | Development HTML validation tool   |
| #72 | Prettier              | 3.10.1 → 3.10.2   | Formatting checks across repo      |
| #73 | Claude Code Action    | 1.0.296 → 1.0.298 | Inactive Claude workflow runtime   |
| #74 | html-validate         | 11.27.0 → 11.29.0 | Development HTML validation tool   |
| #74 | Prettier              | 3.10.2 → 3.10.3   | Formatting checks across repo      |
| #75 | OSV Scanner Action    | 2.7.1 → 2.8.0     | Dependency vulnerability scan      |
| #76 | html-validate         | 11.29.0 → 11.30.0 | Development HTML validation tool   |
