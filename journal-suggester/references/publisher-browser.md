# Publisher browser mode

Run this mode when the user requests results from the journal matching forms. Use the providers' visible browser interfaces and public pages. Make no direct calls to provider or library APIs, including undocumented endpoints. Skip the Crossref helper in this mode.

## Get consent and use the forms

1. Before typing, pasting, or otherwise transmitting manuscript text, ask in one prompt for permission to share the exact abstract with Elsevier, Wiley, and Springer Nature. Mention the title as part of the Wiley input. Prior authorization counts when it covers the current abstract and the named providers for this run, unless the user specifically requests a separate confirmation. Limit sharing to the providers the user authorizes. Opening the public form and checking public agreement terms can proceed while consent is pending.
2. Paste the abstract as supplied, joining accidental line wraps if needed. Use a supplied manuscript title for Wiley. If the title is missing, propose a descriptive working title when asking for consent, or use one if the user has already authorized this workflow without requiring their actual title. Disclose the working title in the result. If a form cannot accept the full abstract, ask before shortening it or switching to keywords.
3. Submit through the visible matching controls. Verify that the results correspond to the requested input. Keep the provider's default relevance order and capture the first five journals, or all if fewer appear. If an institution lookup changes the displayed order, retain the original ranks and use the new display as funding evidence. Capture journal title, journal page, any visible rank or match score, and listed OA APC with currency when shown. Some providers put the abstract in the result URL. Cite the clean form or journal link and omit result URLs containing manuscript text.

| Provider | Form | Input and coverage checks |
| --- | --- | --- |
| Elsevier | [JournalFinder](https://journalfinder.elsevier.com/) | Choose abstract matching. After capturing the results, select Northwestern University in Evanston, United States in the institution checker when available. |
| Wiley | [Journal Finder abstract match](https://www.wiley.com/en-us/journal-finder/abstract) | Enter title and abstract. Preserve the distinction between hybrid and fully OA on the result cards. |
| Springer Nature | [Journal and funding finder](https://link.springer.com/journals) | Enter the abstract. Verify that the funding institution is Northwestern University and record any funding badges or title-specific eligibility pages. |

Use the remaining forms if one is blocked. Report the concrete blocker, such as an access error or sign-in requirement. If browser controls are unavailable or a form cannot be completed, ask for copied or exported results. Identify imported results as such. Leave missing positions empty and preserve any verified results from the other forms.

## Verify Northwestern APC coverage

Use the [Northwestern APC workflow](apc-agreements.md#northwestern-university-libraries). Check the [library finder](https://www.library.northwestern.edu/resources/journals-with-apc-agreements/) using journal identifiers, preferably eISSN. Resolve punctuation or title variants by checking eISSN before treating an exact-title miss as a negative result. Use Northwestern's agreement guide and publisher pages to verify the campus, article type, publishing model, operative date, applicable charges, and remaining eligibility conditions. Use Evanston for the coverage scenario unless the user specifies another campus. State when campus or affiliation is assumed.

Publisher badges show possible funding under a listed agreement. Check the agreement window separately before estimating payable APC. If a badge shows full funding and Northwestern lists an earlier expiry than the expected acceptance date, show both and mark later coverage unverified. Check submission-date cutoffs when they apply, especially for fully OA titles. If the institution checker fails or no title match is found after verification, report the gap rather than assigning a waiver. Give the no-coverage APC where shown and distinguish it from any publisher-confirmed subscription route.

## Return the results

Present three lists in provider order with the ranks visible. Give the quoted APC before any waiver and the Northwestern coverage status for each journal. Report the coverage window, estimated payable APC where supported, and any approval or timing conditions. Link to the form and supporting agreement sources and include the check date. If a title appears in multiple lists, check its coverage once and retain it in each relevant list. Report publisher scores in their original units where shown. If a separate recommendation was requested, use the journal fit workflow after reporting the publisher results.

## Optional delegation

When the user requests multi-agent work and subagents are available, the lead owns consent and all publisher form submissions. Delegate deduplicated APC lookups to one reviewer using only journal titles, eISSNs, clean public links, and any necessary eligibility facts such as campus or article type. Use a fresh context without inherited conversation history to keep manuscript text and result URLs out of the handoff. If a fresh context is unavailable, the lead handles the lookup. The reviewer uses the same browser and public-page constraints and returns funding evidence and unresolved conditions. The lead resolves discrepancies and presents the original provider ranks. For independent scope review of a separate shortlist, follow [independent-review.md](independent-review.md).
