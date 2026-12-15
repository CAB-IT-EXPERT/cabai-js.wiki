# 📚 Download and update CAB AI

| What you want | Choose this file |
| --- | --- |
| A reproducible version | [Latest release](https://github.com/CAB-IT-EXPERT/cabai-js/releases/latest) → Assets → Source code (zip) |
| The current development snapshot | [Main branch ZIP](https://github.com/CAB-IT-EXPERT/cabai-js/archive/refs/heads/main.zip) |
| Only the server client | [Node.js file](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/cab-ai-client.cjs) |
| An installation for your website | The exact snippet generated for the assistant in Studio |
| An overview of changes | [Release notes](https://github.com/CAB-IT-EXPERT/cabai-js/blob/main/CHANGELOG.md) |

## What is inside a version?

The archive includes the standalone Node.js client, a snapshot of the browser loader, two SDK maps, documentation, demos and test files. The hosted widget downloads its runtime from CAB AI. Saving an older archive does not freeze the live widget or restore old account permissions.

## Upgrade without losing your settings

1. Record your current version and keep a copy of the working server client. Identify the features you actually use.
2. Download the chosen release into a new directory. Check its release notes and compare method signatures with your integration.
3. From that directory verify the files, run the tests and open the demo.

~~~sh
node verify.cjs
npm test
npm start
~~~

4. Test the replacement client in staging. Reuse your server’s configuration through the environment. Check a read-only request first. Compare the product price or calendar time with the underlying system.
5. Keep existing visitor settings and identifiers. Check the current Studio snippet before editing any loader attributes.
6. Confirm one permitted action, one refusal and a retry. Deploy your integration only after those checks pass. Keep the prior file for rollback.

`verify.cjs` compares the four packaged integration files against `SHA256SUMS`. This detects a mismatched copy. Download the archive from the CAB IT Expert organization and review the release tag as well.

## Follow new versions

On GitHub, choose **Watch → Custom → Releases** for this repository if you want release notifications. When reporting an issue, include the version, environment, minimal steps and expected result. Replace data with invented examples.

[SDK map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [Troubleshooting](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Troubleshooting)
