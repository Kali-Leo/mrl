# Model Reciprocity License (`MRL-1.0.0`)

<img align="right" src="./.github/assets/mrl-logo.png" width="88" height="88" alt="MRL logo">

[![License: MRL-1.0.0](https://img.shields.io/badge/License-MRL--1.0.0-blue.svg)](./LICENSE)

**MRL combines MIT-style permissions for software with a reciprocity requirement for AI models.**

We want developers to be free to train models on the code and documentation of free software projects. We want the people who use those models to be free to run, study, modify, and share them.

[Read the license](./LICENSE) · [Release notes](https://github.com/Kali-Leo/mrl/releases/tag/v1.0.0) · [Join the discussion](https://github.com/Kali-Leo/mrl/discussions/1)

## The Ideas Behind MRL

*Software can become a model. The freedoms that come with it should carry over.*

### 1. The Problem We See

The free software movement has given countless people the freedom to study, use, modify, and share software. The knowledge they have built up and shared over the years has helped make modern AI possible.

An imbalance is emerging. Free software communities share their code, knowledge, and experience. Model developers can draw on those contributions to train models, then use closed models, restricted interfaces, and terms of service to limit how the public can use that knowledge.

The freedoms contributors give others can become a means of restricting the contributors' own freedom.

We want to change that.

### 2. We Support AI Development

We welcome anyone who wants to use free software to advance AI, from individual developers to research groups and businesses.

We support commercial use, technical innovation, competition, and independent research. Everyone should be free to train and improve models and to charge for services built on them.

We want AI development to carry on the tradition of free software so that everyone can benefit from the capabilities it creates.

### 3. We Want Freedom to Endure as Technology Changes

Source code can be compiled into machine code. A local program can become a network service. A model can learn from a software project's code and documentation.

Whatever form the technology takes, users should retain their freedoms. For a model trained on free software, that means users should be able to do all of the following.

- **Obtain and run** the model.
- **Study** it and understand how it works.
- **Modify, improve, and continue training** it.
- **Share** the model and their improvements.
- **Build any lawful application**, including competing products.
- **Use the model independently** without needing ongoing permission from the original provider.

### 4. We Respect Private Use

Everyone should be free to conduct research, experiment, and use models privately.

Individuals should be able to learn and explore without having to publish their work. Organizations should have the same freedom to keep their internal research private.

**Reciprocity begins when you make a model available to others.** The people who receive or use it should enjoy the same freedoms you do.

### 5. We Respect Independent Creation

Sharing knowledge should encourage further discovery. People should be free to learn from existing ideas, algorithms, and techniques, and to create new work independently. Those who do so should be able to decide how others may use and share their work.

We want to protect the freedoms that come with free software while respecting the independence of unrelated works and technologies.

### 6. We Stand for Equal Treatment and Technological Neutrality

The same principles should apply to everyone. Individual developers, universities, nonprofits, startups, and large technology companies should enjoy the same freedoms and meet the same obligations.

We want to protect those freedoms without singling out any company, country, industry, or technology for exclusion. These principles should still apply as technology changes and long after today's companies are gone.

### 7. We Care About Freedom in Practice

A promise of freedom means little if users can access a model only through one platform, need the provider's continuing permission, or cannot study and modify what they receive.

What matters is what users can actually do. Can they choose a different provider, leave a platform, modify and share the model, and continue developing it on their own?

### 8. We Believe Reciprocity Encourages Innovation

Free software grows in value as people share what they learn. Each generation of developers builds on the work of those who came before and gives the next generation the same opportunity.

We want that tradition to continue in AI. When shared knowledge flows only into closed systems, the wider community loses the opportunity to build on it. Reciprocity gives individuals, researchers, communities, and businesses a chance to shape the next generation of technology together.

## Design and Future Work

### 1. Design Influences

MRL draws on established free software licenses and recent proposals for AI licensing.

- **[MIT](https://opensource.org/license/mit)** — Broad permission to use, modify, commercialize, and redistribute software with few conditions.
- **[GPL](https://opensource.org/license/gpl-3.0)** — Copyleft and the principle that downstream users should face no additional restrictions on their freedoms.
- **[AGPL](https://opensource.org/license/agpl-3.0)** — Extending reciprocity to people who use modified software over a network.
- **[MPL](https://www.mozilla.org/en-US/MPL/2.0/)** — Protecting the original work while allowing authors to choose licenses for independent works.
- **[MITNC](https://github.com/the-shop/mitnc)** — Attention to AI training, indirect use, intermediate transformations, and attempts to circumvent license terms.
- **[CCAI](https://arxiv.org/abs/2507.12713)** — The Contextual Copyleft AI proposal explores how copyleft can extend from training material to the resulting models.

We also studied [Debian's reasons](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=915537) for excluding software under the Server Side Public License (SSPL) from its `main` archive. We want to avoid extending reciprocity obligations to independent software and other unrelated works.

### 2. Design Principles

MRL combines ideas from permissive and reciprocal licenses. These principles guide how we balance freedoms and obligations in different settings.

- Preserve MIT-style freedoms for ordinary software use wherever possible.
- Allow people to train AI models on free software.
- Apply the same rules regardless of who the user is, where they are based, or how they do business.
- Respect private use, internal research, and independent creation.
- Tie reciprocity to making a covered model available to others.
- Make sure downstream users can exercise their freedoms in practice.
- Prevent technical transformations or organizational arrangements from being used to evade existing obligations.
- Keep unrelated, independent work outside the scope of reciprocity.
- Respect the rights users already have under applicable law.

We aim to protect these freedoms while keeping the license easy for developers to understand and follow.

### 3. Compatibility with Free Software Standards

Meeting the [Debian Free Software Guidelines (DFSG)](https://www.debian.org/social_contract#guidelines) has been a goal from the start. We hope that software released under MRL will one day be eligible for inclusion in Debian's `main` archive.

Debian's discussions of the GPL, AGPL, and SSPL have shaped the questions we ask about MRL.

- Do the reciprocity requirements materially restrict anyone's freedom to use the software?
- Do the terms discriminate against any person, group, or field of endeavor?
- Do they protect private use and independent research?
- Can authors choose their own licenses for independent works?
- Are the obligations clear, reasonable, and practical to fulfill?

We also hope to earn recognition from the Open Source Initiative (OSI) and the Free Software Foundation (FSF).

These are long-term goals. **MRL has not received formal recognition from Debian, the OSI, or the FSF.**

### 4. Future Work

We want the community to shape MRL over time. We see six priorities for future work.

- **Legal review** — Invite intellectual property lawyers to review how the license applies and how it can be enforced across jurisdictions.
- **Free software standards** — Seek feedback and criticism from the free software community as we work toward meeting the DFSG, the [Open Source Definition (OSD)](https://opensource.org/osd), and the Free Software Definition.
- **Technical developments** — Follow advances in training methods, model architectures, and distribution so the license remains relevant as technology evolves.
- **License compatibility** — Study how MRL interacts with the MIT, BSD, Apache, GPL, and AGPL licenses.
- **Standards and tooling** — Work on license identifiers, machine-readable notices, compliance tools, translations, and support on development platforms.
- **Community governance** — Establish an open process for discussion, revision, and versioning. We welcome contributions from developers, researchers, legal experts, and users.

## License

This repository itself is licensed under [`MRL-1.0.0`](./LICENSE).
