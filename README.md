# Constantin Shoot Vayevoda

**Telecommunications and Biomedical Engineering Graduate**

[View or download my one-page CV (PDF)](Constantin_Shoot_Vayevoda_CV.pdf)

Hands-on experience in embedded firmware, electronics integration, wireless communications and Linux-based IoT systems. Double bachelor's graduate of Universitat Rovira i Virgili (URV), Spain; COITT registered member no. 19680 and AEGITT member. Based in Catalonia, Spain, and open to relocation.

## Selected engineering projects

### Project OMEGA - Secure Distributed IoT Sensing Fleet

**Final Degree Project II, 2026 - 100% (Honours)**

ESP32-S3 noise-monitoring units, Raspberry Pi air-quality units and a Linux server, with mutual certificate-based DTLS 1.3, device revocation, autonomous recovery, telemetry and dashboard-based fleet management. Prepared, assembled and adapted 44 sensing units for field trials.

[Explore Project OMEGA: code, documentation and experimental evidence](https://github.com/pozdezh/Project_OMEGA_Ph2)

### Project DELTA - Contextual Sensing: Air Quality and Noise

**Final Degree Project I, 2025 - 100%**

Modular air-quality and noise sensing kits using ESP32 RTOS/ESP-IDF firmware and Raspberry Pi software, with acoustic signal processing and statistical correlation analysis.

[Explore Project DELTA: sensing platform and research](https://github.com/pozdezh/Project_DELTA_Ph1)

Co-author of [Self-Organising and Autonomous IoT-based Monitoring Units for Smart Environments (Springer)](https://doi.org/10.1007/978-3-032-17174-0_7).

## Recommendations

- **Prof. David Girbau Sala**, full professor and telecommunications / double-degree coordinator, Universitat Rovira i Virgili: [read the recommendation (PDF)](recommendations/David_Girbau_Recommendation_public.pdf).
- **Dr. Antoni Martínez Ballesté**, associate professor and supervisor of both final-degree projects, Universitat Rovira i Virgili: [read the recommendation (PDF)](recommendations/Antoni_Martinez_Balleste_Recommendation_public.pdf).

These are public copies with national identifiers and digital-signature certificate data removed. They do not carry verifiable digital signatures; the original signed letters are available on request.

## Contact

- [LinkedIn](https://www.linkedin.com/in/constantin-shoot/)
- [shoot.constantin@gmail.com](mailto:shoot.constantin@gmail.com)
- [CV repository and LaTeX source](https://github.com/pozdezh/cv)

## Updating the CV

The editable source is [source/main.tex](source/main.tex). From the repository root, build with a LaTeX installation containing `latexmk` and `pdflatex`:

```text
cd source
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build main.tex
```

Check that `source/build/main.pdf` is one page, review its layout and links, then replace the repository-root `Constantin_Shoot_Vayevoda_CV.pdf` with that file. Keep the published filename unchanged so existing links continue to work.

The current PDF is also available directly at [pozdezh.github.io/cv/Constantin_Shoot_Vayevoda_CV.pdf](https://pozdezh.github.io/cv/Constantin_Shoot_Vayevoda_CV.pdf).
