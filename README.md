# Awesome-Java-Runtime-Fleet-Management

# Awesome-Java-Runtime-Fleet-Management

# Top Java Runtime & Fleet Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on JVM Fleet Inventory, JDK Version & Patch Governance, JFR Profiling, Dependency Vulnerability Scanning & Automated Java Upgrades*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Java Runtime & Fleet Management**. These systems discover, inventory, monitor, secure, and upgrade Java Virtual Machine (JVM) workloads across cloud VMs, Kubernetes pods, and bare-metal servers—tracking JDK distributions (OpenJDK, Temurin, Corretto, Zulu, GraalVM), Java Flight Recorder (JFR) telemetry, Log4j/CVE dependency risks, memory/GC health, and automated Java version migrations.

**Examples** include Oracle Java Management Service (JMS), Azul Intelligence Cloud, New Relic, Datadog, Dynatrace, AppDynamics, Contrast Security, Snyk, SonarQube, and JFrog Xray (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for JVM telemetry and JFR fleet observability (Cryostat, JDK Mission Control, OpenTelemetry Java Instrumentation, Pyroscope, Jolokia), automated Java refactoring and JDK upgrades (OpenRewrite), JVM vulnerability/SBOM scanners (OWASP Dependency-Check, Trivy, Grype, Syft), and open JDK distributions/managers (Eclipse Temurin, SDKMAN!, BellSoft Liberica) — ideal for Java platform engineers, SREs, AppSec teams, and enterprise architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Java Management Service (JMS)](https://oracle.com)**  
  OCI-native fleet management service discovering Java runtimes across cloud and on-premises hosts, tracking patch compliance, analyzing JFR recordings, and identifying migration readiness.

- **[Azul Intelligence Cloud](https://azul.com)**  
  Cloud-native JVM intelligence platform providing fleet-wide Java inventory, production code-level vulnerability detection (eliminating false-positive CVEs), and dead-code identification.

- **[New Relic (Java APM & Fleet Monitoring)](https://newrelic.com)**  
  Full-stack observability platform offering deep JVM metrics (heap, GC pauses, thread pools), JDK version inventory, distributed tracing, and vulnerability management.

- **[Datadog (JVM Runtime Metrics & Continuous Profiler)](https://datadoghq.com)**  
  Cloud observability and security suite tracking JVM fleet health, continuous CPU/allocation profiling, Log4j/dependency vulnerabilities, and service dependencies.

- **[Dynatrace](https://dynatrace.com)**  
  AI-powered enterprise observability platform automatically discovering all running JVM processes, JDK versions, garbage collection bottlenecks, and runtime security flaws.

- **[Cisco AppDynamics](https://appdynamics.com)**  
  Enterprise application performance management platform delivering bytecode-level JVM diagnostics, memory leak detection, and business transaction tracing.

- **[Contrast Security](https://contrastsecurity.com)**  
  Interactive Application Security Testing (IAST) and Runtime Application Self-Protection (RASP) platform instrumenting the JVM to detect and block vulnerabilities in real time.

- **[Snyk](https://snyk.io)**  
  Developer security platform scanning Maven/Gradle dependencies, JAR archives, and Java container base images for CVEs with automated pull-request remediation.

- **[SonarQube (SonarCloud / Enterprise)](https://sonarsource.com)**  
  Continuous code quality and static application security testing (SAST) platform enforcing Java clean-code rules, bug detection, and security hotspots across repositories.

- **[JFrog Xray](https://jfrog.com)**  
  Universal software composition analysis (SCA) and artifact security scanner inspecting Maven repositories, JAR/WAR dependencies, and container layers for vulnerabilities and license risks.

## Open-Source GitHub Projects

- **[Cryostat (`cryostatio/cryostat`)](https://github.com)**  
  UPL-1.0 cloud-native JDK Flight Recorder (JFR) management platform by Red Hat discovering containerized JVMs on Kubernetes/OpenShift, automating JFR profiling, and analyzing heap dumps across fleets.

- **[JDK Mission Control (`openjdk/jmc`)](https://github.com)**  
  UPL-1.0 official OpenJDK profiling, diagnostics, and management suite analyzing JFR recordings, thread contention, memory allocations, and JVM flags with ultra-low overhead.

- **[OpenRewrite (`openrewrite/rewrite`)](https://github.com)**  
  Apache-2.0 automated code refactoring ecosystem enabling large-scale, deterministic Java fleet migrations (e.g., Java 8/11 to Java 21/25, Spring Boot upgrades, and security patches).

- **[OpenTelemetry Java Instrumentation (`open-telemetry/opentelemetry-java-instrumentation`)](https://github.com)**  
  Apache-2.0 zero-code `-javaagent` automatically capturing distributed traces, JVM runtime metrics (GC, memory pools, classes, threads), and library spans across Java fleets.

- **[Grafana Pyroscope (`grafana/pyroscope`)](https://github.com)**  
  AGPL-3.0 continuous profiling platform with a low-overhead Java/async-profiler agent tracking CPU, wall-clock, and memory allocation flamegraphs across production JVM clusters.

- **[async-profiler (`async-profiler/async-profiler`)](https://github.com)**  
  Apache-2.0 low-overhead sampling CPU and heap allocation profiler for HotSpot JVM avoiding the Safepoint bias problem and exporting JFR and interactive flamegraphs.

- **[OWASP Dependency-Check (`jeremylong/DependencyCheck`)](https://github.com)**  
  Apache-2.0 Software Composition Analysis (SCA) utility scanning Java Maven, Gradle, and shaded JAR/WAR artifacts against the NVD CVE database.

- **[OWASP Dependency-Track (`DependencyTrack/dependency-track`)](https://github.com)**  
  Apache-2.0 intelligent Component Analysis platform ingesting CycloneDX/SPDX SBOMs across an entire Java fleet to continuously monitor dependency vulnerabilities and policy violations.

- **[Trivy (`aquasecurity/trivy`)](https://github.com)**  
  Apache-2.0 comprehensive security scanner detecting vulnerabilities in Java JAR/POM/Gradle lockfiles, OS packages, and container images across CI/CD and Kubernetes clusters.

- **[Syft & Grype (`anchore/syft` & `anchore/grype`)](https://github.com)**  
  Apache-2.0 CLI tools generating accurate CycloneDX/SPDX SBOMs for Java archives/containers (`Syft`) and matching them against known CVE feeds (`Grype`).

- **[Eclipse Temurin (`adoptium/temurin-build`)](https://github.com)**  
  GPL-2.0+CE open-source, TCK-certified, enterprise-ready OpenJDK binaries maintained by the Eclipse Adoptium Working Group for standardized fleet deployments.

- **[Jolokia (`jolokia/jolokia`)](https://github.com)**  
  Apache-2.0 JMX-HTTP/JSON bridge providing an alternative to JSR-160 connectors so fleet monitoring agents can query JVM MBeans cleanly over REST.

- **[Prometheus JMX Exporter (`prometheus/jmx_exporter`)](https://github.com)**  
  Apache-2.0 collector exposing JVM MBeans, garbage collection, thread counts, and memory pools as Prometheus metrics for fleet-wide Grafana dashboards.

- **[SDKMAN! (`sdkman/sdkman-cli`)](https://github.com)**  
  Apache-2.0 command-line version manager simplifying installation and switching across OpenJDK distributions (Temurin, Corretto, Zulu, GraalVM, Liberica) and Maven/Gradle builds.

- **[jenv (`jenv/jenv`)](https://github.com)**  
  MIT-licensed command-line utility managing per-project and global `JAVA_HOME` environments across multiple installed JDK versions.

- **[SonarQube Community Edition (`SonarSource/sonarqube`)](https://github.com)**  
  LGPL-3.0 self-hosted static analysis server inspecting Java codebases for bugs, code smells, cognitive complexity, and security vulnerabilities.

- **[SpotBugs (`spotbugs/spotbugs`)](https://github.com)**  
  LGPL-2.1 static bytecode analyzer (successor to FindBugs) identifying over 400 bug patterns, concurrency issues, and security flaws in compiled Java classes.

### Additional Strong Open-Source Options

- **[Eclipse MAT - Memory Analyzer (`eclipse-mat/mat`)](https://github.com)** for inspecting massive JVM `.hprof` heap dumps, finding memory leaks, and calculating retained object sizes.
- **[GCViewer (`chewiebug/GCViewer`)](https://github.com)** for visualizing JVM garbage collection logs (G1GC, ZGC, Shenandoah, Parallel) to tune pause times and throughput.
- **[Arthas (`alibaba/arthas`)](https://github.com)** for an Apache-2.0 online Java diagnostic tool allowing engineers to inspect live classes, trace slow methods, and monitor threads in production without restarting the JVM.
- **[ByteBuddy (`raphw/byte-buddy`)](https://github.com)** for runtime Java bytecode generation and instrumentation powering modern APM agents and mocking frameworks.
- **[Oracle GraalVM Community Edition (`oracle/graal`)](https://github.com)** for high-performance JIT compilation and ahead-of-time Native Image compilation reducing container memory footprint and startup latency.
