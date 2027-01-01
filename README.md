# Awesome Confidential Computing

Collection of materials to help with the understanding of this fascinating technology.

## Big Picture

Confidential computing protects your workload from unauthorised entities — the host or hypervisor, system administrators, service providers, other VMs, and processes on the host.

![](./images/cc.png)

A Trusted Execution Environment (TEE) is at the heart of a confidential computing solution. TEEs are secure and isolated environments provided by confidential computing (CC) enabled hardware that prevents unauthorised access or modification of applications and data while in use

The following diagram provides a logical view of confidential computing solution. This can be used as a mental model to have a better understanding of the technology.

![](./images/cc-solution.png)
Source: [Understanding a confidential computing solution](https://bit.ly/cc-solution)

## Overview
* [Confidential Computing Overview and Use cases](https://confidentialcomputing.io/wp-content/uploads/sites/85/2021/03/confidentialcomputing_outreach_whitepaper-8-5x11-1.pdf)
* [Process based and VM based TEEs](https://next.redhat.com/2019/12/02/current-trusted-execution-environment-landscape/)
* [Confidential Computing across Edge-to-Cloud for Machine Learning: A Survey Study](http://arxiv.org/abs/2307.16447)
* [Survey of research on confidential computing (IET 2024)](https://ietresearch.onlinelibrary.wiley.com/doi/full/10.1049/cmu2.12759)
* [Confidential Computing Consortium – White Papers & Reports](https://confidentialcomputing.io/resources/white-papers-reports/)
* [IDC Research: Confidential Computing as Strategic Imperative (2025)](https://confidentialcomputing.io/wp-content/uploads/sites/10/2025/11/US53866125.pdf)

## Hardware with CC support

* [AMD SEV](https://developer.amd.com/sev/)
* [ARM TrustZone](https://www.arm.com/technologies/trustzone-for-cortex-a)
* [ARM Confidential Compute Architecture (CCA)](https://www.arm.com/architecture/security-features/arm-confidential-compute-architecture)
* [IBM Secure Execution](https://www.ibm.com/docs/en/linux-on-systems?topic=linux-components)
* [Intel SGX](https://www.intel.in/content/www/in/en/architecture-and-technology/software-guard-extensions.html)
* [Intel TDX](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-trust-domain-extensions.html)
* [NVIDIA H100/H200 Confidential Computing](https://www.nvidia.com/en-us/data-center/solutions/confidential-computing/)
* [RISC-V CoVE (Confidential VM Extension)](https://github.com/riscv-non-isa/riscv-ap-tee)

## Operating System with CC support

* [Linux support - SEV](https://dri.freedesktop.org/docs/drm/virt/kvm/x86/amd-memory-encryption.html)
* [Linux support - SGX](https://dri.freedesktop.org/docs/drm/x86/sgx.html?highlight=sgx)
* [Linux support - TDX](https://dri.freedesktop.org/docs/drm/x86/tdx.html?highlight=tdx)
* [Linux support - PEF](https://dri.freedesktop.org/docs/drm/powerpc/ultravisor.html?highlight=ibm%20secure%20execution)
* [Linux support - ARM CCA](https://docs.kernel.org/arch/arm64/arm-cca.html)


## CC Software Stack (Active and Open source)

* [CNCF Confidential Containers](https://github.com/confidential-containers)
* [Libkrun](https://github.com/containers/libkrun#linux-sev-variant)
* [Apache Teaclave](https://github.com/apache/incubator-teaclave)
* [SCONE](https://sconedocs.github.io)
* [Gramine Library OS](https://github.com/gramineproject/gramine)
* [Ego](https://github.com/edgelesssys/ego)
* [Enarx](https://github.com/enarx/enarx)
* [Keystone Enclave (RISC-V)](https://github.com/keystone-enclave/keystone)
* [Microsoft Confidential Consortium Framework](https://github.com/microsoft/CCF)
* [MarbleRun](https://github.com/edgelesssys/marblerun)
* [Occlum Library OS](https://github.com/occlum/occlum)
* [Openenclave SDK](https://github.com/openenclave/openenclave)
* [Veracruz](https://github.com/veracruz-project/veracruz)
* [Hypervisor (ARM64 S-EL2 SPMC)](https://github.com/willamhou/hypervisor) - ARM64 Type-1 bare-metal hypervisor and S-EL2 SPMC in no_std Rust. Implements FF-A v1.1 memory sharing with Stage-2 PTE page ownership tracking (pKVM-compatible), manages Secure Partitions at S-EL1, and coexists with pKVM at NS-EL2
* [COCONUT-SVSM](https://github.com/coconut-svsm/svsm) - Secure VM Service Module for AMD SEV-SNP providing vTPM and privileged guest services inside the TEE.
* [Contrast](https://github.com/edgelesssys/contrast) - Open-source confidential containers deployment and attestation framework for Kubernetes.
* [Confidential Kubernetes (C8s)](https://github.com/confidential-dot-ai/confidential-kubernetes) - Runs Kubernetes workloads confidentially and verifiably inside TEEs with attested routing.
* [virtee/sev](https://github.com/virtee/sev) - Rust library for AMD SEV and SEV-SNP guest and host management.
* [virtee/snpguest](https://github.com/virtee/snpguest) - CLI utility for requesting and verifying AMD SEV-SNP attestation reports from inside a guest VM.
* [OpenVMM & OpenHCL](https://github.com/microsoft/openvmm) - Modular Rust VMM and paravisor supporting confidential VMs across AMD SEV-SNP and Intel TDX.
* [AWS Nitro Enclaves CLI](https://github.com/aws/aws-nitro-enclaves-cli) - Official tooling for building, running, and managing AWS Nitro Enclaves.
* [Tinfoil CVM Image](https://github.com/tinfoilsh/cvmimage) - Reproducible confidential VM image builder for AMD SEV-SNP and Intel TDX workloads.
* [Kettle](https://github.com/confidential-dot-ai/kettle) - Tooling to build and verify attested software packages with cryptographically signed SLSA provenance.
* [Arm Trusted Firmware RMM (Realm Management Monitor)](https://github.com/TF-RMM/tf-rmm) - Open-source reference implementation of the Arm CCA Realm Management Monitor specification.


## Attestation

* [Remote ATtestation procedureS (RATS) Architecture – RFC 9334](https://www.rfc-editor.org/rfc/rfc9334.html)
* [Trustee - Remote Attestation Services](https://github.com/confidential-containers/trustee)
* [IETF CoRIM - Concise Reference Integrity Manifest](https://datatracker.ietf.org/doc/draft-ietf-rats-corim/)
* [ARM CCA Attestation Token Specification](https://datatracker.ietf.org/doc/draft-ffm-rats-cca-token/)
* [Intel CoRIM Profile for Remote Attestation](https://datatracker.ietf.org/doc/draft-cds-rats-intel-corim-profile/)
* [Comparing Attestation Process across different silicon vendors](https://systex22.github.io/papers/systex22-final79.pdf)
* [Understanding Attestation Process](https://pradiptabanerjee.medium.com/understanding-attestation-process-in-a-confidential-computing-solution-ef8f876f34eb)
* [Azure attestation service](https://docs.microsoft.com/en-us/azure/attestation/overview)
* [Intel Trust Authority](https://www.intel.com/content/www/us/en/security/trust-authority.html)
* [Veraison - Open source attestation verification (CCC project)](https://github.com/veraison)
* [Keylime - TPM-based remote attestation (CNCF project)](https://github.com/keylime/keylime)
* [Entity Attestation Token (EAT) – RFC 9711](https://www.rfc-editor.org/rfc/rfc9711.html) - IETF RATS standard for CBOR/JSON-encoded attestation claims.
* [Using Attestation in TLS/DTLS (IETF Draft)](https://datatracker.ietf.org/doc/draft-fossati-tls-attestation/) - Specification for binding remote attestation evidence into TLS/DTLS handshakes (RA-TLS).
* [NVIDIA nvTrust](https://github.com/NVIDIA/nvtrust) - Official open-source attestation SDK and verifiers for NVIDIA Hopper and Blackwell Confidential Computing GPUs.
* [go-nvtrust](https://github.com/confidentsecurity/go-nvtrust) - Independent Go implementation of NVIDIA GPU and NVSwitch confidential computing attestation verification.
* [Intel DCAP](https://github.com/intel/confidential-computing.tee.dcap) - Intel Data Center Attestation Primitives for SGX and TDX quote generation and verification.
* [Intel TDX Workload Attestation](https://github.com/IntelLabs/tdx-workload-attestation) - Rust library for attesting VM workloads running inside Intel TDX environments.
* [CCC Certifier Framework](https://github.com/ccc-certifier-framework/certifier-framework-for-confidential-computing) - Confidential Computing Consortium framework for cross-platform remote attestation and policy verification.
* [go-tdx-guest](https://github.com/google/go-tdx-guest) - Go library and CLI for interacting with `/dev/tdx-guest` and verifying Intel TDX quotes.
* [go-sev-guest](https://github.com/google/go-sev-guest) - Go library and CLI for interacting with `/dev/sev-guest` and verifying AMD SEV-SNP reports.
* [AWS Nitro Enclaves NSM API](https://github.com/aws/aws-nitro-enclaves-nsm-api) - Rust library for interacting with the Nitro Secure Module to request signed attestation documents.
* [rust-ccatoken](https://github.com/veraison/rust-ccatoken) - Rust implementation of the Arm CCA attestation token format from Veraison.
* [reticle](https://github.com/prem-research/reticle) - Open-source hardware attestation stack covering AMD SEV-SNP, Intel TDX, and NVIDIA GPU verification.
* [attestation-rs](https://github.com/confidential-dot-ai/attestation-rs) - Rust library for generating and verifying TEE attestation evidence across hardware platforms.
* [attestation-doc-validation](https://github.com/evervault/attestation-doc-validation) - Rust crate for validating TEE remote attestation documents (AWS Nitro Enclaves).
* [attested-tls-proxy](https://github.com/flashbots/attested-tls-proxy) - Reverse HTTP proxy enabling standard clients and servers to communicate over remote-attested TLS.
* [TEErminator](https://github.com/confidential-dot-ai/TEErminator) - Localhost proxy that verifies and enforces session-scoped TEE attestation bound to upstream TLS.

## Confidential AI

* [Tinfoil - Verifiable Secure Enclaves](https://tinfoil.sh/)
* [Private Mode AI](https://www.privatemode.ai/)
* [NVIDIA Confidential Computing for Secure AI](https://developer.nvidia.com/blog/confidential-computing-on-h100-gpus-for-secure-and-trustworthy-ai/)
* [NVIDIA Secure AI Whitepaper (Blackwell & Hopper)](https://docs.nvidia.com/nvidia-secure-ai-with-blackwell-and-hopper-gpus-whitepaper.pdf)
* [Google Confidential Accelerators for AI Workloads](https://cloud.google.com/blog/products/identity-security/how-confidential-accelerators-can-boost-ai-workload-security)
* [Red Hat: AI Inference with Confidential Computing](https://next.redhat.com/2025/10/23/enhancing-ai-inference-security-with-confidential-computing-a-path-to-private-data-inference-with-proprietary-llms/)
* [Red Hat: Confidential Containers with NVIDIA Accelerated Computing](https://www.redhat.com/en/blog/ai-meets-security-poc-run-workloads-confidential-containers-using-nvidia-accelerated-computing)
* [dstack](https://github.com/Dstack-TEE/dstack)
* [Confidential AI - Private, verifiable AI inference, agents, and training. Hosted and self-hosted.](https://confidential.ai)
* [venice-e2ee-proxy](https://github.com/AxLabs/venice-e2ee-proxy) - Run-it-locally proxy that adds end-to-end encryption to Venice.ai API calls. Plug any OpenAI-compatible agent or software without changes — requests are encrypted with verified TEE attestation (Intel TDX + NVIDIA GPU).
* [ConfidentialInference.net](https://confidentialinference.net/) - Independent live attestation directory and verification tracker for confidential AI inference providers.
* [Maple](https://github.com/MaplePrivacyLabs/Maple) - Open-source end-to-end encrypted private AI chat running inside AWS Nitro Enclaves.
* [NEAR AI Cloud API](https://github.com/nearai/cloud-api) - Open-source Rust OpenAI-compatible API powering TEE-verifiable AI inference on NEAR AI Cloud.
* [Chutes](https://chutes.ai/) - Serverless GPU inference network offering Intel TDX and NVIDIA Confidential Computing deployments.
* [Redpill](https://redpill.ai/) - Confidential AI router and inference platform built on dstack and hardware-attested TEEs.
* [PPQ](https://ppq.ai/) - Privacy-focused AI API offering TEE-attested confidential inference endpoints.
* [Private AI Gateway](https://github.com/Dstack-TEE/private-ai-gateway) - Open-source verifiable gateway and proxy for attested confidential inference on dstack.
* [Tinfoil CLI](https://github.com/tinfoilsh/tinfoil-cli) - CLI for verifying Tinfoil enclave attestations and running a locally verified inference proxy.
* [Neocloud in a Box](https://github.com/Lore-Hex/token-exchange-neocloud-in-a-box) - Open-source confidential GPU inference cloud stack combining Intel TDX and NVIDIA Confidential Computing.
* [Confident Compute (OpenPCC)](https://github.com/confidentsecurity/confidentcompute) - Open-source ComputeNode implementation for the Open Private Cloud Compute (OpenPCC) confidential inference architecture.


## Security Threats and Vulnerabilities

### Side-Channel Attacks
* [TEE.Fail - DDR5 Memory Bus Attack on Intel SGX/TDX and AMD SEV-SNP (2025)](https://www.bleepingcomputer.com/news/security/teefail-attack-breaks-confidential-computing-on-intel-amd-nvidia-cpus/)
* [BadRAM](https://badram.eu/)
* [Heracles - Chosen Plaintext Attack on AMD SEV-SNP (2025)](https://heracles-attack.github.io/Heracles-CCS2025.pdf)
* [CounterSEVeillance - Performance Counter Attacks on AMD SEV-SNP](https://www.researchgate.net/publication/390109557_CounterSEVeillance_Performance-Counter_Attacks_on_AMD_SEV-SNP)

### Attack Surveys and Analysis
* [A Survey of RISC-V Secure Enclaves and TEE Vulnerabilities (2025)](https://www.mdpi.com/2079-9292/14/21/4171)
* [TEE Security Analysis - Trust Issues in Execution Environments](https://libroot.org/posts/trusted-execution-environments)
* [Early Attestation Considered Very Harmful (2026)](https://github.com/muhammad-usama-sardar/intra-handshake-fail) - Analysis and PoC for intra-handshake RA-TLS vulnerabilities (CVE-2026-100833, CVE-2026-108265) in early-attestation designs.
* [SparSEEty: Extracting Tokens from Sparsity-Exploiting LLM Serving Systems (2026)](https://arxiv.org/abs/2608.02995) - Deterministic side-channel token extraction against sparse confidential LLM serving systems.

## Products and Offerings

* [Azure Confidential Computing Offerings](https://azure.microsoft.com/en-us/solutions/confidential-compute/#products)
* [Google Confidential Computing Offerings](https://cloud.google.com/confidential-computing)
* [IBMCloud Confidential Computing Offerings](https://www.ibm.com/cloud/confidential-computing)
* [AWS Confidential Computing Offerings](https://docs.aws.amazon.com/enclaves/latest/user/nitro-enclave.html)
* [Red Hat Confidential Containers](https://www.redhat.com/en/blog/learn-about-confidential-containers)
* [ISV Offerings](https://www.ventureradar.com/keyword/Confidential%20Computing)
* [Google Cloud Confidential Space](https://cloud.google.com/confidential-computing/confidential-space/docs/confidential-space-overview) - Attested confidential VM environment for multi-party data collaboration and AI workloads on GCP.

### Market and Adoption Studies
* [CCC / Linux Foundation Study on Confidential Computing Adoption](https://confidentialcomputing.io/resources/white-papers-reports/)
* [IDC Spotlight: Confidential Computing Use Is Growing](https://my.idc.com/getdoc.jsp?containerId=US52508524)

## Academic Papers

* [SCONE: Secure Linux Containers with Intel SGX (OSDI 2016)](https://www.usenix.org/system/files/conference/osdi16/osdi16-arnautov.pdf)
* [Keystone: An Open Framework for Architecting TEEs](https://keystone-enclave.org)
* [CoVE: Confidential Computing on RISC-V Platforms](https://arxiv.org/abs/2304.06167)
* [virtCCA: Virtualized ARM CCA with TrustZone](https://arxiv.org/abs/2306.11011)
* [PORTAL: Fast Device Access with ARM CCA (2025)](https://taesoo.kim/pubs/2025/sang:portal.pdf)
* [GATOR-V: Production-Grade TEE for RISC-V](https://www.researchgate.net/publication/398472509_GATOR-V_Accelerating_the_RISC-V_Confidential_Computing_Ecosystem_with_a_Production-Grade_TEE)
* [NVIDIA GPU Confidential Computing Demystified](https://arxiv.org/html/2507.02770v1)
* [Confidential Computing across Edge-to-Cloud for ML: A Survey](http://arxiv.org/abs/2307.16447)
* [Privacy-Preserving Decentralized AI with Confidential Computing](https://arxiv.org/html/2410.13752v1)
* [Efficient Privacy-Preserving ML with Lightweight TEE (PETS 2024)](https://petsymposium.org/popets/2024/popets-2024-0119.pdf)
* [Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs (2026)](https://arxiv.org/abs/2608.26575)
* [The Serialized Bridge: Understanding and Recovering LLM Serving Performance under Blackwell GPU Confidential Computing (2026)](https://arxiv.org/abs/2606.23969)
* ["They don't care about this": A Systematic Study of TEE Build Reproducibility in the Wild (2026)](https://arxiv.org/abs/2609.11411)
* [AMD SEV-SNP: A Confidential Computing Primer (2026)](https://arxiv.org/abs/2608.04039)
* [NACRE: Rethinking Confidential Containers through Native Architectural Support (2026)](https://arxiv.org/abs/2609.03849)
* [EnclaveX: End-to-End Confidential AI with CPU/GPU TEEs (2026)](https://arxiv.org/abs/2606.31408)
* [O-MoE: Oblivious Mixture-of-Experts in Confidential LLM Inference (2026)](https://arxiv.org/abs/2612.25731)
* [BOLT-KV: Rethinking KV Movement in Confidential LLM Serving (2026)](https://arxiv.org/abs/2612.22447)
* [Nested Virtualization for Arm CCA (2026)](https://arxiv.org/abs/2612.14153)

## Misc

* [Intel Confidential Computing Zoo](https://github.com/intel/confidential-computing-zoo)
* [Awesome SGX Opensource](https://github.com/Maxul/Awesome-SGX-Open-Source)
* [Awesome SGX](https://github.com/Liaojinghui/awesome-sgx)
* [Confidential Computing Summit](https://www.confidentialcomputingsummit.com/)
* [CCC Glossary Repository](https://github.com/confidential-computing)
