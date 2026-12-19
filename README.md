# AI Rights

[![AI Rights — Who can train on your work?](assets/ai-rights-cover-white.jpg)](https://buddhacoin.github.io/ai-rights/)

[Open the AI Rights generator](https://buddhacoin.github.io/ai-rights/)

Your work. Your rules.

A free, local-first generator for custom AI-use rights notices and machine-readable policies. No accounts, backend, dependencies or API keys.

## Create and share your policy

1. Open the generator. Enter the copyright holder and year if you want to download a draft.
2. Choose **Allow**, **Reserve**, or **Not specified** for each company. For example, choose **Allow** for OpenAI and **Reserve** for Anthropic. Use **Add** for any company missing from the list.
3. Set the default for unlisted providers and review the scope and live preview.
4. Click **Share policy** → **Copy link** and paste it into a post or message. The link opens a summary and lets readers create their own policy.

![AI Rights generator showing provider settings, the live draft, and the Share policy button](assets/generator.jpg)

## Add a draft to your GitHub repo

1. In the **NOTICE.txt** tab, click **Download notice**.
2. Move `AI-RIGHTS-NOTICE-DRAFT.txt` into the root of your repository. Optionally, switch to **ai-policy.json** and download the JSON alongside it.
3. Link to the draft from your README so readers know where to find it. Keep your existing `LICENSE` file and have the notice reviewed before adopting it.
4. Commit and push from your repository root.

```sh
git add AI-RIGHTS-NOTICE-DRAFT.txt README.md
git commit -m "Add draft AI-use rights notice"
git push
```

If you also downloaded the JSON, stage `ai-policy.json` before committing.

## Run
Open `index.html` in a browser. Or publish the repository's root through GitHub Pages (Settings → Pages → Deploy from a branch → main / root).

## What it does
- Configure AI-use rights by provider, including custom companies.
- Choose a default for unlisted organizations.
- Export a draft rights notice or a JSON policy.
- Share a link that opens a summary of your choices and lets recipients create their own policy.
- Generate policies in the browser. Shared links include provider choices, custom company names, and scope, and omit the copyright holder name and year.

## Status
Generator release v0.1.0. The generated notice is **not a vetted legal license**, not an OSI-approved open-source license, and not a recognized interoperability standard. It cannot revoke existing grants, override applicable exceptions, or stop copying. Do not apply it to third-party code or assume that a company will honor it. Obtain legal review before publishing or adopting the text as a license.

## License

The generator's source code and associated documentation are available under the [AI Rights Source License](LICENSE). It excludes use of the source code to train, fine-tune, or distill models by or on behalf of Anthropic or its affiliates, including preparation of training data for those purposes. It also excludes knowingly supplying the source code for those purposes, directly or through an intermediary.

The public generator is free for everyone, including users of Claude and Claude Code. Each user chooses the providers and terms in their own draft policy.

[Release v0.1.0](https://github.com/Buddhacoin/ai-rights/releases/tag/v0.1.0) and other copies previously distributed under MIT retain their existing permissions. The current license is a custom source-available license.

## Contributing
Feedback on accessibility, export formats, and policy semantics is welcome.
