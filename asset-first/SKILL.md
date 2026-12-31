---
name: asset-first
description: Search the web for suitable free, reusable assets before creating project assets from scratch. Use verified assets directly and record their provenance in licensi.md. Applies across asset types, including 3D models, textures, icons, illustrations, fonts, and other media.
---

# Asset First

When a project needs an asset, look for a free, ready-to-use version before making one from scratch. Follow project constraints and explicit user instructions about original assets, sources, and internet access.

## Find and use assets

For large projects, map the main asset categories from the brief before searching. For example, a playable fantasy map might need terrain, vegetation, buildings, ruins, and props. Search for suitable free assets or packs in every main category before creating anything from scratch. A pack can cover several categories. After the search, create only the assets still missing.

1. Use the project context to identify the asset's purpose, style, format, and important import constraints. Search for assets that meet those needs. If the project needs several similar assets, look for a consistent pack.
2. Open the official asset or release page. Verify that the download is free, that the license covers the selected files, and that its terms allow the intended use, including modification, distribution, or commercial use where relevant. Prefer licenses with simple terms. When the usage context is unclear, favor assets that permit commercial use, modification, and the distribution the project needs.
3. Verify the license for the asset itself. A free-download label, the hosting domain, or a repository's code license alone cannot establish the asset's terms. On GitHub, check which folders or files the license covers and look for separate licenses included in the asset pack. If you cannot verify the license or its scope, move to another candidate.
4. If the asset fits, download it from the official source, place it where it belongs in the project, and use the project's normal import workflow. Keep required license and notice files and place attribution where the license requires it. Verify the import if the project can run. If searching, converting, or editing starts taking more effort than creating the asset, make the remaining assets yourself.

## Record provenance in licensi.md

- Create or update `licensi.md` in the project root every time you use this skill, even if the task uses no external assets. Preserve existing entries that still apply. Avoid duplicate entries when reusing an asset.
- Record every external asset downloaded for the project or included in the deliverable. Include the asset name, local path or where it is used, the pack title and creator when available, the source page URL, the license name, and a link to the license evidence. For repository releases, link to the matching version, tag, or commit when available. Record required attribution text, the notice location, and modifications when the license requires it.
- Group assets from one pack in a single entry when they share the same source, creator, license, and obligations. Include the file count and list of covered files, or link to a local inventory that maps every file. For 100 assets from several GitHub repositories, use entries for each repository or pack and license. Keep links to the specific source pages. List exceptions such as separately licensed third-party textures or fonts in their own entries.
- Record the assets you actually download or include. If this run adds no external assets, note that briefly and preserve previous entries.
- Before finishing, check that the log covers the external files added to the project and any assets embedded in the result. Include the location of `licensi.md` in the handoff.
