# AI vs. Post-Quantum Cryptography: Navigating Automated Vulnerability Discovery

## Index & Key Takeaways

### 01. [AI-Driven Attacks on Post-Quantum Cryptography](#ai-driven-attacks-on-post-quantum-cryptography)

* Unreleased Claude models discovered attack methods targeting ML-KEM and ML-DSA standards.

* While current operations require galactic scale, experts anticipate rapid improvements in attack efficiency.

* OpenAI restricted the use of its models on math problems capable of breaking encryption.

### 02. [Regulating AI Development Speeds and Safety](#regulating-ai-development-speeds-and-safety)

* Anthropic delayed its model pre-training and shifted technical staff to alignment and security.

* Proposals include mandatory 60 to 90 day waiting periods before using smart models to build subsequent iterations.

* Sam Altman and other leaders emphasize keeping superintelligence limits relative to humans to maintain control.

Recent developments reveal that unreleased AI models can discover sophisticated attack methods against foundational post-quantum cryptography standards. As AI pushes the boundaries of cybersecurity, industry leaders are grappling with the urgent need to slow down development and implement rigorous safety safeguards.

## AI-Driven Attacks on Post-Quantum Cryptography

A significant intersection between advanced machine learning and core cybersecurity has emerged with the discovery of novel cryptographic attacks by artificial intelligence. An unreleased Claude model developed by Anthropic discovered a new attack method targeting the mathematical foundations of ML-KEM and ML-DSA post-quantum cryptography standards. The attack was detailed in four papers featuring full proofs checked by Lean and found by these unreleased Claude models.

This follows a previous instance back in July when Claude found an attack on Hawk, a quantum-safe signature built on lattices, causing Hawk's designers to pull it out of the NIST competition. Lattice-based cryptography standards need to hold up for decades against potential "harvest now, decrypt later" threats by spy agencies recording encrypted traffic today. Structured lattices feature repeating grid patterns that make keys small and fast, but this repeating pattern is precisely what the new attack targets.

At present, the newly discovered attack method requires galactic-scale operations and does not threaten real-world key sizes currently in use. The attack currently only outperforms previous methods at key sizes far larger than practical applications. However, experts note that breakthroughs can rapidly escalate potential risks, and they expect the attack methodology to improve over time. Some experts are uncomfortable with locks whose safety depends on attacks having giant overhead, as astronomical constants can be improved.

The practical implications of these discoveries have prompted immediate reactions within the tech industry. OpenAI's chief research officer, Mark Chen, directed researchers to stop using OpenAI models on math and algorithm problems that could break encryption. Meanwhile, organizations have already begun deploying practical risk mitigation strategies; Chrome and Cloudflare use hybrids, locking things with two different kinds of math at once so one crack is not enough.

## Regulating AI Development Speeds and Safety

The realization that frontier models can uncover fundamental security vulnerabilities has accelerated debates over how to govern AI development. Industry leaders such as Dario Amodei and Sam Altman have proposed waiting periods and restrictions on AI development speed to ensure human control and safety. The argument centers on the premise that AI needs to be slowed down or restricted because it is finding real security holes, and threat actors are using AI-enabled tools to find and use weaknesses more quickly.

To mitigate these emerging risks, concrete operational shifts are already underway at leading labs. Anthropic delayed the pre-training of its next model by at least six weeks and shifted over one hundred technical staff from training to alignment and security. A core part of these industry discussions involves implementing a mandatory waiting period before allowing a frontier model to be used to build subsequent models, ensuring safety and human control.

The intersection of artificial intelligence and digital security also manifests in unexpected ways, illustrating the broader accessibility of these tools. For instance, Charles Hoskinson posted a cryptographic hash representing the title of a secret Anthropic paper. Developer Michael Dabono successfully cracked it using Google's Gemini and Anthropic's Claude Fable to generate potential titles and match them against the hash, illustrating how AI tools were used to successfully reverse-engineer and leak the title of Anthropic's unreleased research paper from a digital fingerprint.

Ultimately, voluntary or regulatory waiting periods between frontier model generations are emerging as a critical discussion point for maintaining alignment. As AI models continue to demonstrate the capability to probe foundational mathematical structures, the race to establish effective governance and development limits remains a central challenge for the technology sector.

The discovery of encryption vulnerabilities by AI models marks a significant turning point for both cybersecurity and artificial intelligence governance. Balancing the rapid advancement of frontier models with stringent safety regulations will be crucial to securing digital infrastructure against future threats.