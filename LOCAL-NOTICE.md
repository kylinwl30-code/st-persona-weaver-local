# Local craft edition 3.5.0

3.5.0: stability fixes on local c1142c0; see README.md. Original README preserved in README-upstream.md.

3.4.9: four optional schema modules (intimacy, adult-only content, physiology, equipment); saved per mode and target. Unticking removes untouched blank modules only and preserves edited content and generated profiles.

3.4.8: independent mode now offers an opt-in preset switch, default off and saved separately per mode. Other automatic references remain blocked.

Upstream: https://github.com/sssilvia27/st-persona-weaver
Pinned commit: b9117b3b5605ba18eb0953407060b4983a755e15
Upstream version: 3.4.6
Upstream manifest author: Yellows & AI

This local edition was prepared for the user's private use. It is not an official upstream release and does not modify the upstream repository. The original README, author attribution, and bundled styles/diff library are retained. Upstream README declares the MIT license; this snapshot did not contain a standalone LICENSE file. No additional upstream copyright details are asserted here.

Changes: independent/world reference modes; separate templates, prompt rules and local editing state; explicit world entry selection; persona causality and knowledge-boundary rules; preserved legacy storage; local version display and upstream update notice disabled.

No runtime dependencies added. persona-craft.mjs must be installed alongside index.js. Existing helper/API integrations remain as upstream; live host compatibility is pending. Use only one copy of this extension.
