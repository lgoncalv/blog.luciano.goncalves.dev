---
title: "Replacing HTTPS Certificates and Private Keys"
publishedOn: 2026-12-04
description: "Google's Chrome certificate warning and a joint industry statement on the transition to post-quantum cryptography."
---

This week has been heavy on AI (in)security announcements.

If you are using Let's Encrypt to generate certificates for all your brand-new AI-generated websites, APIs, etc., ask your agents to check your certificate chains and server keys against [Google's latest Chrome announcement](https://blog.google/security/keeping-https-connections-safe-in-chrome/). Chrome plans to stop trusting certificates that chain to a CA using an ECDSA P-256 key on March 15, 2027, and Google also recommends moving server keys away from P-256.

For my websites, the Let's Encrypt CA chains were already using P-384, but the server keys were using P-256. I replaced the certificates and server keys with P-384 and configured Certbot to keep requesting P-384 keys on renewal. Your agents can help you check your setup and make the changes you need, too.

[A joint statement on post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) from Anthropic, Google, OpenAI and other companies urges organizations to accelerate their transition to post-quantum algorithms.
