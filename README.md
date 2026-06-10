# User DB

A high-density, lightning-fast PowerShell one-liner administrative utility engineered to crawl an entire Active Directory Forest and instantly resolve a targeted account's core attributes alongside complex Microsoft Exchange Mailbox infrastructure mapping properties.

## Features
* **Cross-Forest Infrastructure Swapping:** Iterates dynamically across all domain roots discovered within the live organizational enterprise matrix layout configuration (`Get-ADForest`).
* **Low-Level Exchange Workspace Mapping:** Parses raw, heavy schema parameters natively to isolate explicit mail environments, extracting extensionless home data clusters (`homeMDB`) and parent target routers (`msExchHomeServerName`) via string-tokenizing arrays.
* **Hybrid Identity Property Resolution:** Automatically reads and compiles specialized enterprise identification profiles by appending sequential localized tracking properties (`extensionAttribute15` and `extensionAttribute14`) together into a unified Employee ID parameter string.
* **Structural Serialization Matrix:** Packs compiled pipeline entries securely into custom standalone .NET runtime object shapes (`[PSCustomObject]`), presenting localized, cleanly formatted tables complete with dynamic sorting features.
* **Error Silencing Optimization:** Implements inline structural scoping catches (`Catch{$nul}`) to effortlessly step past domain path restriction barriers or object retrieval collisions without crashing active command lines.

## Prerequisites
* **Windows OS** with PowerShell 5.1+
* **RSAT Active Directory Tools** installed (`ActiveDirectory` module).
* Elevated domain read rights sufficient to query account object structures across distinct Active Directory forests.

## Usage
1. Open a standard or elevated PowerShell terminal console window and execute the script.
2. Supply your target administrative identifier target account string when prompted by the interactive console host interface layer.
3. The query tool will scan your entire forest schema structure, decode hidden directory objects, map mailbox databases, and return a clean, structured table listing the resolved infrastructure dependencies instantly in your console window.
