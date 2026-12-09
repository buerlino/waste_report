# Renewcell report – pending points

## Open points (4 Dec 2026)

Review of the whole report against the sources. Each point is also a `% NOTE` comment in `main.tex` just above the paragraph, and an orange box in `main_changes.pdf`. Nothing in your sections has been changed. The report is at the 15-page limit, so cutting is better than adding.

### Norman
- [ ] **Evaluation intro (6):** the shredding is called the bottleneck without a time frame. With the Q3 data (5.2, 6.1), that was only true in the first half of 2023. Add "in the first half of 2023"?
- [ ] **Overall performance (6.1), first paragraph:** reads as if the low output caused the bankruptcy, while the new text and Canopy say demand, timing and financing did. Soften?
- [ ] **Problems with the industry (6.3):** "cheap labour countries inject massive amounts of new material" isn't in Canopy (Canopy blames cheap wood pulp and missing subsidies). Check Duhoux or reword.
- [ ] **Step 6:** "This is an example of circular economy at scale" conflicts with 6.2 (<1% of EU waste). Delete?
- [ ] **Step 1:** "The sources do not state the cause of the fire": the Q3 report says it started in a shredding unit and a filter unit in the shredding area. Cite `renewcell2023q3` there; it supports the dust assumption.
- [ ] **Step 3:** per the patent, pH 1.5–5 for ozone and the <66 wt.% dewatering are "one embodiment", not "preferably" / not tied to the alkaline step.
- [ ] **Key takeaways:** the patent doesn't say ionic liquids are more expensive or that alkaline/bleach is the lowest-cost option. Another source or softer wording.
- [ ] **Conclusion:** "They are continuing to rework how the world treats textile waste…" and "They are pioneers and must be recognised as such" have no source and sound promotional. Cut? The press release says "16 brands", not "16 fashion brands".
- [ ] **Production (5.2), Evaluation intro (6), 6.1 (added 9 Dec):** "only 74% delivered" reads as if a quarter of the pulp was lost. Deliveries lag behind production: over Q1–Q3 2023, 83% was delivered (Table 7). Drop "only" and leave the delivery ratio out of the argument in 6 and 6.1?

### Arjun
- [ ] **Tables 2 and 3:** no source. Add `huygens2023` to the captions?
- [ ] **Chapter 3:** never mentions Renewcell or the ≥95% cotton requirement. One linking sentence would help.
- [ ] **Chapter 3, readability:** several sentences are very abstract, e.g. "Table 4 distinguishes waste-management obligations from broader product-policy objectives" and "Regulatory compliance and technically appropriate recycling systems must therefore develop together". Say more concretely what each table or rule means for textile recycling?
- [ ] **Table 1, Collection row (added 9 Dec):** 4.4 of 16 kg/person is about 27% collected (2020), but the same cell says "just under 15%" (2022). Both are EEA figures: the 4.4 kg includes textiles from businesses, the 15% is the capture rate for household textile waste. Keep only the 15% (85% ended up in mixed household waste, `eea2025circularity`)?
- [ ] **Presentation, slide 3 (added 9 Dec):** "Chemical – Ortviken: dissolves cellulose". Ortviken turns the cotton into dissolving pulp; the fibre producer dissolves it later (JRC). Suggest "turns cellulose into dissolving pulp for new fibre of virgin quality".

---

## Done (1 Dec 2026)

Edit only `main.tex` (the Word file is outdated). Compile with `tectonic main.tex`.
Claims that still need a source are marked `\needsource` in `main.tex` (red **[source?]** in the PDF).

**To add a source:** add the reference to `references.bib` if it's missing, replace `\needsource` with `\parencite{key}`, compile to check.

## Yannik
- [x] **RQ2 (4.1):** it asks how fibre blends and elastane limited the plant, but the report never shows this for Ortviken (≥95% cotton only). Reword it to the shredding dust and feedstock purity requirement, or add a short analysis.
- [x] **System Boundary (4.2):** ">90% pure cellulose" for the pulp needs a source.
- [x] **Figure 3:** (no change needed: the figure already matches) the loop labels (Mechanical/Chemical/Finishing) should match the text: shredding (Loop 1), bleaching (Loop 2), drying (Loop 3).

## Arjun
- [x] **Table 1 (3.1):** the Quantity and Collection rows have no citation. They're probably from the EEA briefings (`eea2024management`, `eea2025circularity`). Check them and cite.
- [x] **Tables 2 and 4 (merged into Table 4) + Figure 2:** they partly overlap (reuse, mechanical and chemical recycling). Decide whether to merge them or keep both.

## Norman
- [x] **Evaluation (6):** "meets virgin dissolving-pulp specs" needs a source.
- [x] **Step 2:** the sentence on covalently bound reactive dyes needs a source.
- [x] **Problems with the industry (6.2):** "any company … will fail" needs a source or softer wording.
- [x] **Problems with the industry (6.2):** the elastane sentence needs a source.
- [x] **Step 6 "Selling":** this is outside the system boundary, which excludes pulp trading. Drop it, or mark it as outside the boundary.

## After everyone is done
- [x] Merge the changes into one `main.tex`.
- [x] Final grammar check (mistakes only, no style changes).
