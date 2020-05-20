# DISCLAIMER
The extension is delivered as-is and the extension is published under GNU LGPL v3 open source license.

# 1. Description

The Extension should be used in the following situations: 
- when it is necessary to extend the structural quality analisys, in order to check the compliance of more CWE and OMG rules, which are not included in standard assessment model.
- when it is necessary to check the compliance to US FDA regulation (https://www.fda.gov/RegulatoryInformation/Guidances/default.htm). This is especially needed for embedded software for medical devices.

The Extension is a Universal Analyzer, and it is intended to extend the technology coverage of CAST AIP for the following technology:
- C/C++
- .NET C#

The Extension adds extra quality rules, Technical Criteria and Business Criteria.

## 1.1 Version

The table below indicates the current version of the Extension and history of versions.

- Version: 1.0.5
- Date: 6/5/2020
- Key Notes: Quality model modified (weights, critical violations, descriptions)
## 1.2 Use Cases

The Extension is covering the following use cases:

Extension of quality rules
- Technology: C/C++ and C#
- Quality: 22 new CWE/OMG compliant quality rules, 2 TC and 1 BC
# 2. Compatibility

## 2.1 CAST AIP Compatibility

The following table gives the list of CAST AIP configurations where the Extension has been implemented:

- CAST AIP Release: 8.1.0
- Has previously worked: 8.0.1
- In Version of Extension: 1.0.0
- SDK API 1.5.11
## 2.2 Other Technology Compatibility

The Extension has been implemented in the following context:

Only CSS2 database.
## 2.3 Recent Implementation

Extension is currently used for quality check and FDA compliance check over embedded software and instrumentation interface software for electromedical devices.

# 3. Prerequisites & Installation

## 3.1 Prerequisites

The following table gives the complete list of technical prerequisites to be met before installing the Extension:

- CAST 8.1.0 or above
- CSS2 Database

## 3.2 Installation Instructions

Extension can be downloaded from CAST Extend as extension package, and installed using ServerManager.
Nevertheless, the whole package folder can be manually copied into ProgramData\CAST\CAST\Extensions, if package downloader cannot be executed.

# 4. How to Use

## 4.1 Features and Environment

The extension introduces new indicators that can be used to check FDA regulatory compliance, or simply extend the coverage of Security CWE/OMG rules (https://cwe.mitre.org).

## 4.2 Analysis Strategy

The extension act as at application level, so it is executed at the end of the analysis process.

## 4.3 Extension of Technology Coverage, with UA/U

No extra artifacts are generated in KB. The extension attach new properties to C/C++ and C# artifact, which are used to compute the new metrics.

## 4.4 Documentation History

The historical documentation of the Extension is placed in the technical package under location: 

(extension folder)\doc


# 5. What Results Can be Expected

## 5.1 Outputs

Extension produces more violations, related to the new implemented CWE rules. Futhermore, it implements two more technical criteria:
- Secure Coding - CWE FDA Rules (ID 2004010): this encompasses all CWE/OMG rules which are useful for checking FDA compliance. Weight have been defined using the MITRE CWE Top 25 list as reference (http://cwe.mitre.org/top25); rules out of the rank have been weighted with 1.
- Secure Coding - Standard CWE Compliance (ID 2004020): this includes all rules in standard AIP 8.1.0 Assessment Model that directly match some CWE, and that are useful for FDA compliance. Weight have been defined using the MITRE CWE Top 25 list as reference, as above. Rules out of the rank have been weighted with 1.

The two TC have been grouped into one new Business Criteria:
- CWE FDA Readiness (ID 2004100)

All these KPIs are available to be displayed on AAD. JSON code to add tiles (for BC and the two TC, both snapshot value and evolution tiles) are available in the following files (located in AAD folder of extension):
 - app_toadd.json : to add "CWE Overview" and "CWE Evolution" sections in app.json
 - cmp_toadd.json : to add "CWE Overview" and "CWE Evolution" sections in cmp.json
 - app-navigation.json : modified to display "CWE FDA Readiness" in navigation list.

## 5.2 Objects

No extra objects are generated.

## 5.3 Links

No extra links are generated.

## 5.4 Quality Rules

The following rules have been implemented through new Python parsers (included in TC 2004010):

- CWE-120 (C/C++) "ASCCSM-CWE-120: Buffer Copy without Checking Size of Input" (ID: 2002001)
- CWE-122 (C/C++) "Weakness Variant Heap-based Buffer Overflow - (122) " (ID: 2002002)
- CWE-252 (C/C++) "ASCCSM-CWE-252-resource: Unchecked Return Parameter Value of named Callable and Method Control Element with Read, Write, and Manage Access to Platform Resource" (ID: 2002004)
- CWE-362 (C/C++) "Weakness Class Concurrent Execution using Shared Resource with Improper Synchronization ('Race Condition') - (362) " (ID: 2002005)
- CWE-401 (C/C++) "Weakness Base Improper Release of Memory Before Removing Last Reference ('Memory Leak') - (401) " (ID: 2002006)
- CWE-481 (C/C++) "Weakness Variant Assigning instead of Comparing - (481) " (ID: 2002011)
- CWE-482 (C/C++) "Weakness Variant Comparing instead of Assigning - (482) " (ID: 2002012)
- CWE-483 (C/C++) "Weakness Variant Incorrect Block Delimitation - (483) " (ID: 2002013)
- CWE-685 (C/C++) "Weakness Variant Function Call With Incorrect Number of Arguments - (685) " (ID: 2002016)
- CWE-783 (C/C++) "Weakness Variant Operator Precedence Logic Error - (783) " (ID: 2002019)
- CWE-910 (C/C++) "Weakness Base Use of Expired File Descriptor - (910) " (ID: 2002020)
- OMG-MNT-3 (C/C++) "ASCCMM-MNT-3: Storable and Member Data Element Initialization with Hard-Coded Literals" (ID: 2002021)
- OMG-RLB-9 (C/C++) "ASCCRM-RLB-9: Float Type Storable and Member Data Element Comparison with Equality Operator" (ID: 2002022)
- OMG-RLB-12 (C/C++) "ASCCRM-RLB-12: Singleton Class Instance Creation without Proper Lock Element Management" (ID: 2002023)
- OMG-RLB-18 (C/C++) "ASCCRM-RLB-18: Storable and Member Data Element Initialization with Hard-Coded Network Resource Configuration Data" (ID: 2002024)
- CWE-120 (C#) "ASCCSM-CWE-120: Buffer Copy without Checking Size of Input" (ID: 2003001)
- CWE-252 (C#) "ASCCSM-CWE-252-resource: Unchecked Return Parameter Value of named Callable and Method Control Element with Read, Write, and Manage Access to Platform Resource" (ID: 2003004)
- CWE-481 (C#) "Weakness Variant Assigning instead of Comparing - (481) " (ID: 2003011)
- CWE-483 (C#) "Weakness Variant Incorrect Block Delimitation - (483) " (ID: 2003013)
- OMG-MNT-3 (C#) "ASCCMM-MNT-3: Storable and Member Data Element Initialization with Hard-Coded Literals" (ID: 2003021)
- OMG-RLB-9 (C#) "ASCCRM-RLB-9: Float Type Storable and Member Data Element Comparison with Equality Operator" (ID: 2003022)
- OMG-RLB-12 (C#) "ASCCRM-RLB-12: Singleton Class Instance Creation without Proper Lock Element Management" (ID: 2003023)
- OMG-RLB-18 (C#) "ASCCRM-RLB-18: Storable and Member Data Element Initialization with Hard-Coded Network Resource Configuration Data" (ID: 2003024)

The following CWE rules have been implementing through a combination of one or more existing quality rules (included in TC 2004010):

- CWE-135 "Weakness Base Incorrect Calculation of Multi-Byte String Length - (135) " (Covered by rule 1072)
- CWE-415 "Weakness Variant Double Free - (415) " (Covered by rule 1072)
- CWE-457 "Weakness Variant Use of Uninitialized Variable - (457) " (Covered by rule 7998)
- CWE-478 "Weakness Variant Missing Default Case in Switch Statement - (478) " (Covered by rule 8028)
- CWE-484 "Weakness Base Omitted Break Statement in Switch - (484) " (Covered by rule 8062)
- CWE-562 "Weakness Base Return of Stack Variable Address - (562) " (Covered by rule 8052)
- CWE-762 "Weakness Variant Mismatched Memory Management Routines - (762) " (Covered by rule 8048, 1072)

The following quality rules of standard AIP 8.1.0 assessment model clearly cover CWE rules (included in TC 2004020):

- CWE-79 "Avoid cross-site scripting DOM vulnerabilities ( CWE-79 )"
- CWE-73 "Avoid file path manipulation vulnerabilities ( CWE-73 )"
- CWE-90 "Avoid LDAP injection vulnerabilities ( CWE-90 )"
- CWE-117 "Avoid Log forging vulnerabilities ( CWE-117 )"
- CWE-78 "Avoid OS command injection vulnerabilities ( CWE-78 )"
- CWE-89 "Avoid SQL injection vulnerabilities ( CWE-89 )"
- CWE-134 "Avoid uncontrolled format string (CWE-134)"
- CWE-91 "Avoid XPath injection vulnerabilities ( CWE-91 )"

# 6. Known Limitations

## 6.1 Limitations

Some CWE have been implemented making assumptions, or limiting their scope to most common patterns (which have been taken from official CWE examples). 
For instance CWE-252 ("Unchecked Return Parameter Value of named Callable and Method Control Element with Read, Write, and Manage Access to Platform Resource"), which drives to verify each return value of methods before proceeding, has been implemented simply finding all function calls which are not assigned to vars: in all these cases, it is more likely to have a violation of the rule.

Some other CWEs are far more semanthic to be implemented through a general algorithm, CWE-766 for instance, so they have been excluded from the extension.

### 6.1.1 Integration with AIP Console

Onboarding apps neither using UA nor UI profiles is not supported. The reason is identical: the common mechanism of all our analyzers including UA/UI based relies on Analysis Units (AU). As of now AIP Console doesn't allow the creation of such AUs manually. It relies exclusively on Discoverers that create the AU automatically. Discoverers for UA/UI don't exist yet.

## 6.2 Possible Evolution

- Limited functionalities for CWE-766 (set of critical variables defined in a table)

# 7. Components Present in the Package

For extension installation, metamodel, quality model exporting:
(extension folder)\installscripts\common\ADG\ADG_ConfigData_ALL.xml
(extension folder)\installscripts\common\ADG\CUST_METRIC_TREE_CWEFDA.pck
(extension folder)\installscripts\common\DIAG\DIAG_CWE4FDA.pck
(extension folder)\installscripts\common\assessment_model_tables.xml
(extension folder)\installscripts\common\CentralModel.xml
(extension folder)\installscripts\common\ExportModel_ALL.bat
(extension folder)\installscripts\common\RenameScope.ps1
(extension folder)\installscripts\CastStorageService\DIAG\DiagInstallerCWE4FDA.SQL
(extension folder)\configuration\Languages\CWEforFDA\CWEforFDA_CustomMetrics_MetaModel.xml

SDK extensions:
(extension folder)\application_1_4_8\application_1_4_8.py
(extension folder)\cast_upgrade_1_5_11.py
(extension folder)\lib_cast_upgrade_1_5_11.zip

Extension Python components
(extension folder)\application_extension.py   Main class
(extension folder)\local_library.py           Utilities
(extension folder)\scan_MGE.py                CWE parsers, group 1
(extension folder)\scan_PMB.py                CWE parsers, group 2
(extension folder)\scan_SCS.py                CWE parsers, group 3

For AAD customization:
(extension folder)\app_toadd.json
(extension folder)\cmp_toadd.json
(extension folder)\app-navigation.json

Number of files present in the technical package: 26

Development language and technology used to build the Field Extension: PostgreSQL SQL and Python.
SDK API: 1.5.11

# 8. Version of Documentation Used

Version 2.1 of "Extension - Template description page" is used for this document.
