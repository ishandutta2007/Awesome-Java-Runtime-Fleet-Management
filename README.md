![Awesome Java Runtime & Fleet Management](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ☕ Awesome-Java-Runtime-Fleet-Management

## 🚀 Top Java Runtime & Fleet Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on JVM Fleet Inventory, JDK Version & Patch Governance, JFR Profiling, Dependency Vulnerability Scanning & Automated Java Upgrades*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Java Runtime & Fleet Management**. These systems discover, inventory, monitor, secure, and upgrade Java Virtual Machine (JVM) workloads across cloud VMs, Kubernetes pods, and bare-metal servers—tracking JDK distributions (OpenJDK, Temurin, Corretto, Zulu, GraalVM), Java Flight Recorder (JFR) telemetry, Log4j/CVE dependency risks, memory/GC health, and automated Java version migrations.



**Examples** include Oracle Java Management Service (JMS), Azul Intelligence Cloud, New Relic, Datadog, Dynatrace, AppDynamics, Contrast Security, Snyk, SonarQube, and JFrog Xray (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for JVM telemetry and JFR fleet observability (Cryostat, JDK Mission Control, OpenTelemetry Java Instrumentation, Pyroscope, Jolokia), automated Java refactoring and JDK upgrades (OpenRewrite), JVM vulnerability/SBOM scanners (OWASP Dependency-Check, Trivy, Grype, Syft), and open JDK distributions/managers (Eclipse Temurin, SDKMAN!, BellSoft Liberica) — ideal for Java platform engineers, SREs, AppSec teams, and enterprise architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)

## 📊 Sector Overview & Market Dynamics

The global Java Runtime, APM, and Application Security (AppSec) fleet management sector is estimated at **$15B–$25B+ annually** (spanning enterprise observability, JVM telemetry, and software supply-chain security), driven by cloud-native Kubernetes adoption, strict CVE/Log4j compliance, and multi-JDK migration demands. The market is **moderately fragmented**: hyperscale observability leaders (Datadog, Dynatrace, Cisco AppDynamics, New Relic) capture broad enterprise telemetry budgets, while specialized runtime/security vendors (Azul, Snyk, SonarSource, JFrog, Contrast Security) and rich open-source tooling (OpenTelemetry, Trivy, Arthas, async-profiler) command strong, defensible niches rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Java Management Service (JMS)](https://oracle.com)** | OCI-native fleet management service discovering Java runtimes across cloud and on-premises hosts, tracking patch compliance, analyzing JFR recordings, and identifying migration readiness. | $0 for JMS service; underlying OCI storage/logging billed at standard OCI rates | Always Free OCI tier (includes JMS core features + limited OCI storage/monitoring) | ~$57B+ annual revenue (Oracle) |
| **[Cisco AppDynamics](https://appdynamics.com)** | Enterprise application performance management platform delivering bytecode-level JVM diagnostics, memory leak detection, and business transaction tracing. | $6/month per CPU core (Infrastructure Monitoring, billed annually); $33/month per CPU core (Premium) | 14-day guided free trial (no permanent free tier) | $63.33B annual revenue (Cisco FY2026) |
| **[Datadog (JVM Runtime Metrics & Continuous Profiler)](https://datadoghq.com)** | Cloud observability and security suite tracking JVM fleet health, continuous CPU/allocation profiling, Log4j/dependency vulnerabilities, and service dependencies. | $31/host/month (APM, billed annually) | 14-day full-platform free trial (permanent free tier covers up to 5 hosts for Infrastructure only, no APM) | $4.52B TTM revenue (~$72B market cap) |
| **[Dynatrace](https://dynatrace.com)** | AI-powered enterprise observability platform automatically discovering all running JVM processes, JDK versions, garbage collection bottlenecks, and runtime security flaws. | ~$7–$29/host/month (Infrastructure); ~$58/month for 8 GiB host (Full-Stack at $0.01/GiB-hour) | 15-day free trial (no permanent free tier) | $2.18B TTM revenue (~$14B market cap) |
| **[New Relic (Java APM & Fleet Monitoring)](https://newrelic.com)** | Full-stack observability platform offering deep JVM metrics (heap, GC pauses, thread pools), JDK version inventory, distributed tracing, and vulnerability management. | $0.40/GB data ingest + $10/month first full-platform user ($99/month additional users) | 100 GB/month free data ingest + 1 full-platform user forever | ~$960M annual revenue ($6.5B acquisition valuation) |
| **[JFrog Xray](https://jfrog.com)** | Universal software composition analysis (SCA) and artifact security scanner inspecting Maven repositories, JAR/WAR dependencies, and container layers for vulnerabilities and license risks. | $50–$150/month (Pro, 25 GB base); ~$950/month (Enterprise X with Xray, 125 GB base) | 14-day full-platform free trial + $0/month sandbox Free tier with strict storage/transfer limits | ~$642M TTM revenue (~$14.5B market cap) |
| **[Snyk](https://snyk.io)** | Developer security platform scanning Maven/Gradle dependencies, JAR archives, and Java container base images for CVEs with automated pull-request remediation. | $25/contributing developer/month (Team, 5-dev minimum) | Free forever: max 5 projects; 100 Snyk Code, 200 Open Source, 300 IaC, 100 Container tests/month | ~$300M+ ARR ($7.4B–$8.5B valuation) |
| **[SonarQube (SonarCloud / Enterprise)](https://sonarsource.com)** | Continuous code quality and static application security testing (SAST) platform enforcing Java clean-code rules, bug detection, and security hotspots across repositories. | ~$34/month (SonarQube Cloud Team, up to 100K private LOC) | Free forever: up to 50,000 private LOC & 5 users (unlimited for public OSI repos) | ~$190M+ ARR ($4.7B valuation) |
| **[Azul Intelligence Cloud](https://azul.com)** | Cloud-native JVM intelligence platform providing fleet-wide Java inventory, production code-level vulnerability detection (eliminating false-positive CVEs), and dead-code identification. | Custom vCore capacity-based annual contract (volume & startup discounts available) | PoC / evaluation license via sales (no self-serve free tier; Zulu OpenJDK builds are free) | ~$100M+ est. annual revenue (private) |
| **[Contrast Security](https://contrastsecurity.com)** | Interactive Application Security Testing (IAST) and Runtime Application Self-Protection (RASP) platform instrumenting the JVM to detect and block vulnerabilities in real time. | ~$750/month (Pro, billed annually at ~$9,000/year for up to 8 apps / 50 services) | Free forever: up to 2 applications (12 services), 14-day rolling attack history, 1 user | ~$80M–$95M est. ARR ($1B valuation) |



## 🛠️ Open-Source GitHub Projects

- **[Trivy (`aquasecurity/trivy`)](https://github.com/aquasecurity/trivy)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Apache-2.0 comprehensive security scanner detecting vulnerabilities in Java JAR/POM/Gradle lockfiles, OS packages, and container images across CI/CD and Kubernetes clusters.

- **[Arthas (`alibaba/arthas`)](https://github.com/alibaba/arthas)** [![GitHub Repo stars](https://img.shields.io/github/stars/alibaba/arthas?style=social&color=white)](https://github.com/alibaba/arthas/stargazers)  
  Apache-2.0 online Java diagnostic tool allowing engineers to inspect live classes, trace slow methods, and monitor threads in production without restarting the JVM.

- **[Oracle GraalVM Community Edition (`oracle/graal`)](https://github.com/oracle/graal)** [![GitHub Repo stars](https://img.shields.io/github/stars/oracle/graal?style=social&color=white)](https://github.com/oracle/graal/stargazers)  
  High-performance JIT compilation and ahead-of-time Native Image compilation reducing container memory footprint and startup latency.

- **[Grype (`anchore/grype`)](https://github.com/anchore/grype)** [![GitHub Repo stars](https://img.shields.io/github/stars/anchore/grype?style=social&color=white)](https://github.com/anchore/grype/stargazers)  
  Apache-2.0 vulnerability scanner for container images and filesystems, matching Java archives and SBOMs against known CVE feeds.

- **[Grafana Pyroscope (`grafana/pyroscope`)](https://github.com/grafana/pyroscope)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers)  
  AGPL-3.0 continuous profiling platform with a low-overhead Java/async-profiler agent tracking CPU, wall-clock, and memory allocation flamegraphs across production JVM clusters.

- **[SonarQube Community Edition (`SonarSource/sonarqube`)](https://github.com/SonarSource/sonarqube)** [![GitHub Repo stars](https://img.shields.io/github/stars/SonarSource/sonarqube?style=social&color=white)](https://github.com/SonarSource/sonarqube/stargazers)  
  LGPL-3.0 self-hosted static analysis server inspecting Java codebases for bugs, code smells, cognitive complexity, and security vulnerabilities.

- **[Syft (`anchore/syft`)](https://github.com/anchore/syft)** [![GitHub Repo stars](https://img.shields.io/github/stars/anchore/syft?style=social&color=white)](https://github.com/anchore/syft/stargazers)  
  Apache-2.0 CLI tool and library for generating accurate CycloneDX/SPDX Software Bills of Materials (SBOMs) from Java archives and container images.

- **[async-profiler (`async-profiler/async-profiler`)](https://github.com/async-profiler/async-profiler)** [![GitHub Repo stars](https://img.shields.io/github/stars/async-profiler/async-profiler?style=social&color=white)](https://github.com/async-profiler/async-profiler/stargazers)  
  Apache-2.0 low-overhead sampling CPU and heap allocation profiler for HotSpot JVM avoiding the Safepoint bias problem and exporting JFR and interactive flamegraphs.

- **[ByteBuddy (`raphw/byte-buddy`)](https://github.com/raphw/byte-buddy)** [![GitHub Repo stars](https://img.shields.io/github/stars/raphw/byte-buddy?style=social&color=white)](https://github.com/raphw/byte-buddy/stargazers)  
  Apache-2.0 runtime Java bytecode generation and instrumentation library powering modern APM agents and mocking frameworks.

- **[SDKMAN! (`sdkman/sdkman-cli`)](https://github.com/sdkman/sdkman-cli)** [![GitHub Repo stars](https://img.shields.io/github/stars/sdkman/sdkman-cli?style=social&color=white)](https://github.com/sdkman/sdkman-cli/stargazers)  
  Apache-2.0 command-line version manager simplifying installation and switching across OpenJDK distributions (Temurin, Corretto, Zulu, GraalVM, Liberica) and Maven/Gradle builds.

- **[jenv (`jenv/jenv`)](https://github.com/jenv/jenv)** [![GitHub Repo stars](https://img.shields.io/github/stars/jenv/jenv?style=social&color=white)](https://github.com/jenv/jenv/stargazers)  
  MIT-licensed command-line utility managing per-project and global `JAVA_HOME` environments across multiple installed JDK versions.

- **[Micrometer (`micrometer-metrics/micrometer`)](https://github.com/micrometer-metrics/micrometer)** [![GitHub Repo stars](https://img.shields.io/github/stars/micrometer-metrics/micrometer?style=social&color=white)](https://github.com/micrometer-metrics/micrometer/stargazers)  
  Apache-2.0 vendor-neutral application metrics facade for JVM applications, providing dimensional metrics for Prometheus, Datadog, New Relic, and more.

- **[OWASP Dependency-Track (`DependencyTrack/dependency-track`)](https://github.com/DependencyTrack/dependency-track)** [![GitHub Repo stars](https://img.shields.io/github/stars/DependencyTrack/dependency-track?style=social&color=white)](https://github.com/DependencyTrack/dependency-track/stargazers)  
  Apache-2.0 intelligent Component Analysis platform ingesting CycloneDX/SPDX SBOMs across an entire Java fleet to continuously monitor dependency vulnerabilities and policy violations.

- **[GCViewer (`chewiebug/GCViewer`)](https://github.com/chewiebug/GCViewer)** [![GitHub Repo stars](https://img.shields.io/github/stars/chewiebug/GCViewer?style=social&color=white)](https://github.com/chewiebug/GCViewer/stargazers)  
  LGPL-2.1 tool for visualizing JVM garbage collection logs (G1GC, ZGC, Shenandoah, Parallel) to tune pause times and throughput.

- **[OpenRewrite (`openrewrite/rewrite`)](https://github.com/openrewrite/rewrite)** [![GitHub Repo stars](https://img.shields.io/github/stars/openrewrite/rewrite?style=social&color=white)](https://github.com/openrewrite/rewrite/stargazers)  
  Apache-2.0 automated code refactoring ecosystem enabling large-scale, deterministic Java fleet migrations (e.g., Java 8/11 to Java 21/25, Spring Boot upgrades, and security patches).

- **[SpotBugs (`spotbugs/spotbugs`)](https://github.com/spotbugs/spotbugs)** [![GitHub Repo stars](https://img.shields.io/github/stars/spotbugs/spotbugs?style=social&color=white)](https://github.com/spotbugs/spotbugs/stargazers)  
  LGPL-2.1 static bytecode analyzer (successor to FindBugs) identifying over 400 bug patterns, concurrency issues, and security flaws in compiled Java classes.

- **[Prometheus JMX Exporter (`prometheus/jmx_exporter`)](https://github.com/prometheus/jmx_exporter)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/jmx_exporter?style=social&color=white)](https://github.com/prometheus/jmx_exporter/stargazers)  
  Apache-2.0 collector exposing JVM MBeans, garbage collection, thread counts, and memory pools as Prometheus metrics for fleet-wide Grafana dashboards.

- **[OpenTelemetry Java Instrumentation (`open-telemetry/opentelemetry-java-instrumentation`)](https://github.com/open-telemetry/opentelemetry-java-instrumentation)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-java-instrumentation?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-java-instrumentation/stargazers)  
  Apache-2.0 zero-code `-javaagent` automatically capturing distributed traces, JVM runtime metrics (GC, memory pools, classes, threads), and library spans across Java fleets.

- **[Eclipse Temurin (`adoptium/temurin-build`)](https://github.com/adoptium/temurin-build)** [![GitHub Repo stars](https://img.shields.io/github/stars/adoptium/temurin-build?style=social&color=white)](https://github.com/adoptium/temurin-build/stargazers)  
  GPL-2.0+CE open-source, TCK-certified, enterprise-ready OpenJDK binaries maintained by the Eclipse Adoptium Working Group for standardized fleet deployments.

- **[JDK Mission Control (`openjdk/jmc`)](https://github.com/openjdk/jmc)** [![GitHub Repo stars](https://img.shields.io/github/stars/openjdk/jmc?style=social&color=white)](https://github.com/openjdk/jmc/stargazers)  
  UPL-1.0 official OpenJDK profiling, diagnostics, and management suite analyzing JFR recordings, thread contention, memory allocations, and JVM flags with ultra-low overhead.

- **[Jolokia (`jolokia/jolokia`)](https://github.com/jolokia/jolokia)** [![GitHub Repo stars](https://img.shields.io/github/stars/jolokia/jolokia?style=social&color=white)](https://github.com/jolokia/jolokia/stargazers)  
  Apache-2.0 JMX-HTTP/JSON bridge providing an alternative to JSR-160 connectors so fleet monitoring agents can query JVM MBeans cleanly over REST.

- **[Eclipse MAT - Memory Analyzer (`eclipse-mat/mat`)](https://github.com/eclipse-mat/mat)** [![GitHub Repo stars](https://img.shields.io/github/stars/eclipse-mat/mat?style=social&color=white)](https://github.com/eclipse-mat/mat/stargazers)  
  EPL-2.0 analyzer for inspecting massive JVM `.hprof` heap dumps, finding memory leaks, and calculating retained object sizes.

- **[Cryostat (`cryostatio/cryostat`)](https://github.com/cryostatio/cryostat)** [![GitHub Repo stars](https://img.shields.io/github/stars/cryostatio/cryostat?style=social&color=white)](https://github.com/cryostatio/cryostat/stargazers)  
  UPL-1.0 cloud-native JDK Flight Recorder (JFR) management platform by Red Hat discovering containerized JVMs on Kubernetes/OpenShift, automating JFR profiling, and analyzing heap dumps across fleets.

- **[OWASP Dependency-Check (`jeremylong/DependencyCheck`)](https://github.com/jeremylong/DependencyCheck)** [![GitHub Repo stars](https://img.shields.io/github/stars/jeremylong/DependencyCheck?style=social&color=white)](https://github.com/jeremylong/DependencyCheck/stargazers)  
  Apache-2.0 Software Composition Analysis (SCA) utility scanning Java Maven, Gradle, and shaded JAR/WAR artifacts against the NVD CVE database.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Java-Runtime-Fleet-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Java-Runtime-Fleet-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Java Runtime & Fleet Management**! If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite Java runtime or fleet management tools
- 📢 **Sharing** it with your team and the Java community

If you'd like to support my open-source work further, you can [buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007).

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Java-Runtime-Fleet-Management&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Java-Runtime-Fleet-Management_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Java-Runtime-Fleet-Management_growth.svg">
  </picture>
</a>
