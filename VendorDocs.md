# x86

## Intel

All documentation regarding in-core performance monitoring and uncore performance monitoring for desktop/laptop class chips can be found in [Intel® 64 and IA-32 Architectures Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)


| Family | Family (hex) | Model | Model (hex) | Variant (hex) | Docs |
|--------|-------|---------|------|---------|------|
| `P6_FAMILY` | 0x06 | `NEHALEM_EX`| 0x2E | * | https://cdrdv2-public.intel.com/684418/323535-intel-xeon-processor-7500-series-uncore.pdf |
| `P6_FAMILY` | 0x06 | `SANDYBRIDGE_EP`| 0x2D | * | https://www.intel.com/content/dam/www/public/us/en/documents/performance-briefs/xeon-e7-family-uncore-performance-programming-guide.pdf |
| `P6_FAMILY` | 0x06 | `IVYBRIDGE_EP`| 0x3E | * | https://www.intel.de/content/www/de/de/content-details/671290/intel-xeon-processor-e5-2600-v2-product-family-uncore-performance-monitoring-reference-manual.html |
| `P6_FAMILY` | 0x06 | `SKYLAKEX`| 0x55 | * | https://www.intel.de/content/www/de/de/content-details/671389/intel-xeon-processor-scalable-memory-family-uncore-performance-monitoring-reference-manual.html |
| `P6_FAMILY` | 0x06 | `ICELAKEX1`| 0x6A | * | https://www.intel.com/content/www/us/en/content-details/639778/3rd-gen-intel-xeon-processor-scalable-family-codename-ice-lake-uncore-performance-monitoring-reference-manual.html |
| `P6_FAMILY` | 0x06 | `ICELAKEX2`| 0x6C | * | https://www.intel.com/content/www/us/en/content-details/639778/3rd-gen-intel-xeon-processor-scalable-family-codename-ice-lake-uncore-performance-monitoring-reference-manual.html |
| `P6_FAMILY` | 0x06 | `SAPPHIRERAPIDS`| 0x8F | * | https://www.intel.com/content/www/us/en/content-details/639667/4th-gen-intel-xeon-scalable-processor-xcc-codename-sapphire-rapids-uncore-performance-monitoring-guide.html |
| `P6_FAMILY` | 0x06 | `EMERALDRAPIDS`| 0xCF | * | https://www.intel.com/content/www/us/en/content-details/639667/4th-gen-intel-xeon-scalable-processor-xcc-codename-sapphire-rapids-uncore-performance-monitoring-guide.html |




## AMD

| Family | Family (hex) | Model | Model (hex) | Variant (hex) | Docs |
|--------|-------|---------|------|---------|------|
| `ZEN_FAMILY` | 0x17 | `ZEN_RYZEN` | 0x01 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/54945_3_03_ppr_ZP_B2_pub.zip |
| `ZEN_FAMILY` | 0x17 | `ZENPLUS_RYZEN` | 0x08 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/54945_3_03_ppr_ZP_B2_pub.zip |
| `ZEN_FAMILY` | 0x17 | `ZENPLUS_RYZEN2` | 0x18 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/55570-B1-PUB.zip |
| `ZEN_FAMILY` | 0x17 | `ZEN2_RYZEN` | 0x31 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/57243-A0-PUB.zip |
| `ZEN_FAMILY` | 0x17 | `ZEN2_RYZEN2` | 0x71 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/56176_ppr_Family_17h_Model_71h_B0_pub_Rev_3_06.zip |
| `ZEN_FAMILY` | 0x17 | `ZEN2_RYZEN3` | 0x60 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/56176_ppr_Family_17h_Model_71h_B0_pub_Rev_3_06.zip |
| `ZEN3_FAMILY` | 0x19 | `ZEN3_RYZEN` | 0x01| * | https://www.amd.com/content/dam/amd/en/documents/epyc-technical-docs/programmer-references/55898_B1_pub_0_50.zip |
| `ZEN3_FAMILY` | 0x19 | `ZEN3_RYZEN2` | 0x21| * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/56214-B0-PUB.zip |
| `ZEN3_FAMILY` | 0x19 | `ZEN3_RYZEN3` | 0x50| * |  |
| `ZEN3_FAMILY` | 0x19 | `ZEN3_EPYC_TRENTO` | 0x30| * |  |
| `ZEN3_FAMILY` | 0x19 | `ZEN4_RYZEN` | 0x61 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/56713-B1_3_05.zip |
| `ZEN3_FAMILY` | 0x19 | `ZEN4_RYZEN_PRO` | 0x08 | * |  |
| `ZEN3_FAMILY` | 0x19 | `ZEN4_RYZEN2` | 0x74 | * |  |
| `ZEN3_FAMILY` | 0x19 | `ZEN4_RYZEN3` | 0x75 | * |  |
| `ZEN3_FAMILY` | 0x19 | `ZEN4_EPYC` | 0x11 | * | https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/programmer-references/55901_B1_pub_053.zip , https://www.amd.com/content/dam/amd/en/documents/epyc-technical-docs/programmer-references/55901.zip |
| `ZEN3_FAMILY` | 0x19 | `ZEN4_EPYC_BERGAMO` | 0xA0 | * |  |
| `ZEN5_FAMILY` | 0x1A | `ZEN5_EPYC` | 0x02 | * | https://www.amd.com/content/dam/amd/en/documents/epyc-technical-docs/programmer-references/57238.zip , https://www.amd.com/content/dam/amd/en/documents/epyc-technical-docs/programmer-references/58550-0.01.pdf |
| `ZEN5_FAMILY` | 0x1A | `ZEN5C_EPYC` | 0x11 | * |  |
| `ZEN5_FAMILY` | 0x1A | Zen6 | 0x50-0x57| * | https://docs.amd.com/v/u/en-US/69163-VenicePMC-pub |