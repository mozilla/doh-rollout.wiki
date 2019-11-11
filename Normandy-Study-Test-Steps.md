The following steps allow users to test simulating the [Normandy Study](https://firefox-source-docs.mozilla.org/browser/urlbar/experiments.html?highlight=normandyaddonstudy#browser-normandyaddonstudy) mechanism. 

_Note - Use [Version 1.1.0rc1](https://github.com/mozilla/doh-rollout/releases/tag/1.1.0rc1) or higher of the add-on for this!_

## Step 1: Create three profiles.

- disabled
- enabled
- unknown branch

Each have the following prefs set/created:

* `xpinstall.signatures.required ` : true
* `devtools.chrome.enabled` : true
* `extensions.legacy.enabled` : true
* `xpinstall.signatures.dev-root` : true _(ONLY REQUIRED FOR DEV-ONLY SIGNED XPI'S)_

## Run the following commands in the browser console:

1. Add `AddonStudies` module:

		const { AddonStudies } = ChromeUtils.import("resource://normandy/lib/AddonStudies.jsm",);

1. Add study.

**NOTE** – The `branch` string needs to change between each profile:

- enabled: "doh-rollout-heuristics"
  - _This enables the study._
  - Expected: Add-on runs/doorhanger is shown
- disabled: "doh-rollout-disabled"
  - _This disables the study._
  - Expected: Add-on does not run. No telemetry.
- unknown: "foo"
  - _This simulates an issue where the branch is incorrectly set within Normandy_
  -  Expected: Add-on does not run. Console error should be thrown.

## Snippet:

Enabled:

	  await AddonStudies.add({
	    recipeId: 99,
	    slug: "test",
	    userFacingName: "Test",
	    userFacingDescription: "Description",
	    branch: "doh-rollout-heuristics",
	    active: true,
	    addonId: "doh-rollout@mozilla.org",
	    addonUrl:
	      "https://example.com/doh-rollout@mozilla.org-signed.xpi",
	    addonVersion: "1.1.0rc1",
	    extensionApiId: 1,
	    extensionHash: "badhash",
	    hashAlgorithm: "sha256",
	    studyStartDate: new Date(),
	    studyEndDate: null
	  });

Disabled:

	  await AddonStudies.add({
	    recipeId: 99,
	    slug: "test",
	    userFacingName: "Test",
	    userFacingDescription: "Description",
	    branch: "doh-rollout-disabled",
	    active: true,
	    addonId: "doh-rollout@mozilla.org",
	    addonUrl:
	      "https://example.com/doh-rollout@mozilla.org-signed.xpi",
	    addonVersion: "1.1.0rc1",
	    extensionApiId: 1,
	    extensionHash: "badhash",
	    hashAlgorithm: "sha256",
	    studyStartDate: new Date(),
	    studyEndDate: null
	  });

Unknown Branch:

	  await AddonStudies.add({
	    recipeId: 99,
	    slug: "test",
	    userFacingName: "Test",
	    userFacingDescription: "Description",
	    branch: "foo",
	    active: true,
	    addonId: "doh-rollout@mozilla.org",
	    addonUrl:
	      "https://example.com/doh-rollout@mozilla.org-signed.xpi",
	    addonVersion: "1.1.0rc1",
	    extensionApiId: 1,
	    extensionHash: "badhash",
	    hashAlgorithm: "sha256",
	    studyStartDate: new Date(),
	    studyEndDate: null
	  });

