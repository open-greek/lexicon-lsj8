# Liddell and Scott, A Greek-English Lexicon, 8th edition (1901 printing)

> **Uncorrected OCR.** The entries are text read by machine from scans of
> the printed book. The headwords have been checked and many of them
> corrected, and many words inside the entries too, but most of the text
> has not been proofread. Check anything that matters against the page
> image, which `pages.json` links for every page and column.

Henry George Liddell and Robert Scott, *A Greek-English Lexicon*, eighth
edition, revised throughout (Oxford: Clarendon Press, 1897), in the
printing of 1901: the lexicon, pages 1 to 1774, and the Addenda, pages
1774 to 1776, as structured data. Every entry is a JSON object with its
text, its sense labels, its cross-references and the page, column and line
where it is printed. This is release `lsj8-2026-12-14`, with 99,844
entries: 99,552 from the lexicon and 292
from the Addenda.

Not included: the preface, the list of authors and abbreviations and the
other front matter.

## The printed book and the scans

The text is read from the University of Toronto copy of the 1901 printing,
digitized by the Internet Archive as
[`greekenglishlex00lidduoft`](https://archive.org/details/greekenglishlex00lidduoft)
(300 ppi). Other copies supply the pages it lacks or cannot give:

- ten pages (549, 563, 569, 651, 690, 747, 854, 855, 1627 and 1683) come
  from an undated American Book Company issue printed from the same setting
  of type, in the Internet Archive's lending library
  ([`greekenglishlexi0000henr`](https://archive.org/details/greekenglishlexi0000henr)).
  It has no public image, so those pages link to the Toronto leaf of the
  same page where the Toronto copy has one;
- pages 1383-1384 and 1775-1776 come from two University of Illinois copies
  of the 1901 printing, digitized by Google and kept by HathiTrust
  (`uiug.30112002427166` and `uiug.30112004106255`). HathiTrust shows them
  in full in the United States only, so they are linked, not embedded;
- pages 854-855 have no public image: the Toronto copy lacks them, and the
  Illinois copy that has them is linked instead, for readers in the United
  States;
- the Toronto leaf of page 1770 cuts off the left edge of column a, which
  is read from the American Book Company issue.

`pages.json` gives, for every page and column, the scan and leaf, a link to
the leaf in the provider's viewer, a link to the image where it is public,
whether the image is public, United States only or restricted, and the
credit line to show with it. The Toronto leaves are checked against the
item's own leaf list and page labels (in `scans/`, as the Internet Archive
serves them).

## How the text was made

1. Each column of each page was read line by line by a vision-language
   model. The lines keep their place: every entry records the page, column
   and lines it was read from.
2. The lines were split into entries. In the print an entry's first line is
   set in and its other lines are flush, so the indent of each line was
   measured on the scan, and an entry starts at a line set in that begins
   with a headword. Where a line could not be measured, the text and the
   alphabetical order decide. Where the scans show the split wrong (an
   entry run on inside the one before, or a quotation read as an entry of
   its own), a record of the corrections sets or removes the start at
   that line, and an entry id that goes is kept in `aliases.json`. Running
   heads, page numbers, the printer's signatures and the letter headings
   are left out.
3. The headwords were checked: one accent on a word of two or more
   syllables, a breathing on the first vowel and none inside the word,
   Greek letters only, alphabetical order, and agreement with the same
   entry in the ninth edition (LSJ9, in the Perseus Digital Library's
   encoding). A headword that failed was read again, from both the Toronto
   copy and the American Book Company issue. Where the readings agree, the
   headword was corrected; where they agree on the letters only, the
   breathing, accent and long and short marks were taken from LSJ9. A few
   corrections fix whole lines: a faint column on page 562, the cut-off
   column on page 1770 and a running head read inside a column on page
   1422. Then the headwords that the corpus's lemmas reach most often were
   read again on the scans of both copies, and corrected where they differ
   from the print, and after them the flagged headwords that serve the most
   words of the corpus and every headword with Latin or Cyrillic letters.
   No headword or key has a Latin or Cyrillic letter or a middle dot now:
   the build stops on one. Words inside the entries, and more headwords,
   were corrected where the OCR differs from the word LSJ9 prints at the
   same place and the scans of both copies, read again, give LSJ9's form,
   and where two readings of the scans agree on a form. The latest
   records are of these kinds:
   - **Blind readings** (the summary says "read on the scans"). Each
     place was read at least twice on the scans of both 1901 copies (of
     one, where the other's crop could not be used), by Claude Opus 5.5
     (Anthropic) and OpenAI's Codex (gpt-6.2-astra), one of each at most
     places. Codex, which passed a test on places settled earlier, may
     make both readings of a place. A reader saw the image of the printed
     line and the OCR's text of the words around the place, without the
     word itself, and was not given the OCR's form, LSJ9's form or another
     reading. The exception is 17 records: one of the readings that
     settled each was made together with the reading of another place of
     the same printed line, whose words around showed this place's OCR
     form, and each of the 17 gives a form other than the one shown.
     Where the first two readings did not settle a place, it was
     read a third time on more magnified crops, and again where needed. A
     form is settled where two sure readings give it and no more than one
     reading gives another form or is not sure. These readings made
     51,488 records. The places read are those where the OCR differs from
     another machine reading of the scans of either copy, or from the word
     LSJ9 prints at the same place, among them places that earlier
     readings left unsettled. 29,033 of the 51,488 records are at places
     where LSJ9's word differs from the OCR's. Where LSJ9 found a place,
     its agreement with a record is not an independent check of it.
   - **A rule for figures and letters that look alike** (the summary says
     "set by the citation"). In the 1901 type the old-style figure 1 is a
     short I, and I, l and 1 look alike, so the sort alone does not tell
     them apart. The rule reads the citation around the sort instead: a
     book, line or page number after an author's abbreviation, a
     sub-sense after a Roman numeral, the l of Il. and of l. c. It made
     5,966 records. At 5,962 of their places two earlier blind readings
     of the scans had already given the rule's form; the change was held
     until then only because a reading cannot be trusted to tell these
     sorts apart. At the other 4, the latest readings give it. Before it
     was used, it was tested on a random sample of 300 of its places, each
     read blind on the scans with the whole citation in view: 298 were
     settled, all to the rule's form. Later records set the Roman I back
     at 53 of its places (below).
   - **A magnified re-reading** (the summary says "read again on the
     scans") of the records of these readings, by Claude Opus 5.5 on
     crops more magnified than the first readings', twice at different
     magnifications and a third time where those two did not both confirm
     the record, with Codex where a record would be withdrawn. A record
     stands where both readings confirm it, or two of three. Otherwise a
     new record withdraws it, which restores the text before it, where
     the readings give that earlier form; or takes out a breve that a
     record had put on a first vowel with a breathing and an accent (ἄγω,
     not ᾰ̓́γω), since a reader can take the joined breathing-and-accent
     sort for a breve; or gives the form the readings give. Where the
     readings dispute a record and its form can stand at its place, the
     record is kept, or its withdrawal taken back, and the place was held
     for another reading (below).
   - **A check of the records that change letters**, on the text alone, by
     reviewers (AI models) working apart: can the print have the record's
     form at its place? Where it cannot, 9 records set the form named by
     every reviewer who judged the record's form impossible, where a blind
     reading gives that form, and 16 restore the earlier letters, where
     they can stand. 18 more, found apart from that check, write a
     numeral's sign once where records had written it twice (σʹ'), and
     3 more an elision mark or an apostrophe ('’γχῇς).
   - **A second reading of the held places** (the summary says "read again
     on the scans" or "read on the scans"). The places held after these
     steps were read again blind, on both copies (on one alone at 15
     places, which have no crop of the other), once the box around the word
     had been checked by eye on each copy and set again where it was wrong.
     Before these readings, the two models were tested on 200 places of
     known breathing: Codex read every breathing right, and Claude Opus 5.5
     read a few rough breathings as smooth, never the reverse. Each place
     was read twice by Codex and once by Claude Opus 5.5, and the places
     those readings did not settle were read a third time by Codex. A form
     is settled where at least two sure Codex readings give it, no Codex
     reading gives another, and the other model's reading has no rough
     breathing where they read a smooth one. Where the settled form differs
     from the text, two reviewers (AI models) judged on the text alone
     whether the print can have it, and a record sets it where both find it
     possible and its marks pass the checks. Of the 614 places held, 567
     waited on the readings (the others are figures that the rule set,
     which the text decides: below). Of these, 460 are now settled as the
     text has them and 8 are set by records (`σύγκρῐτος`, 1450-a-79, gets
     its accent); at 17 the readings give a form that both reviewers
     judged impossible there (below), and 82 were held for the comparison
     reading (below). The same readings read 8 places that other checks
     had questioned: they set 4 words (`αἵνειν` for `αἴνειν`, 974-b-51),
     confirm 2 and leave 2 held. Of those 2, one has since been set by a
     record, by editorial decision (`ἵκτιδες`, 701-a-9), and `ἵξον`
     (701-a-46) is still held (below). They also take out a comma that
     the print does not have.
   - **Sense numbers in cross-references** (the summary says "Sense
     number of a cross-reference"). In some cross-references the rule set
     the figure 1 where LSJ prints a sense division's Roman I, as in
     "v. λέγω B. 1. 1" for "B. I. 1" (36-a-53). Since a reading cannot
     tell these sorts apart, two reviewers working apart judged on the
     text 486 places where the rule set a figure shortly after a word of
     reference (v., cf., infr.), or after a section letter or a Greek
     word, or where other reviews had found one. 46 records set the Roman
     I where both judged it a sense division, or, at 1386-b-19, the column
     of an inscription, and one more sets both figures of "ὑποκορίζομαι
     I. 1" (1659-a-75). 439 stand as numbers: 436 where both judged so,
     2 of the 3 where the two differed or one gave no judgement, which
     more reviewers then judged numbers, and the third, `ἐπιτηδές 1. 3`
     (48-a-56), where two of its four reviewers were not sure, by
     editorial decision (below): the lexicon cites Buttmann's Lexilogus,
     the work cited there, by Arabic sections.
   - **The headword abbreviation ν.** (the summary says "Headword
     abbreviation misread by the OCR as the Latin v."). In an entry whose
     headword begins with ν, LSJ abbreviates the headword as ν., which
     looks like the Latin v. of a reference (v. νεανίας). Two reviewers
     working apart judged on the text each of the 137 places where v.
     comes before a Greek word in such an entry. 66 records set ν. where
     both judged it the headword (ν. θεός, a sylvan god, under νᾰπαῖος),
     and the other 71, which both judged references, stand.
   - **Misprints and broken type.** At 17 of the places read again, the
     readings give a form that both reviewers judged no word can have
     there. At one, `ὑψίθεν` for `ὑψόθεν` (442-b-68), every sure reading
     gives it, and two records give the word as printed and then correct
     the evident misprint: the second has `error_in` `print`, with the
     printed form as `print_reading`, and its summary says "Evident
     misprint of the print, corrected". At two the text was wrong as
     well, and records set the word that the line's sense or the cited
     verse requires (`πότμῳ`, 592-b-34; `ἦ`, Il. 1. 528, at 726-a-5). At
     the other 14 the text keeps the right word, and what the print has
     is left open, because other readings, earlier ones or the other
     model's, give the right form or another.
   - **A comparison reading of the places still held** (`c145807` to
     `c145811`; the summary says "read on the scans"). The 82 places of the
     567 that the second reading held were taken up again. At 72, where
     the question is a choice of one letter or mark, the word was read
     blind beside labelled reference words of certain identity cut from
     both copies, where enough could be found (at all but 4 of them), in
     two passes, one by Claude Opus 5.5 and one by Codex, with places of
     known reading of each kind of question (a letter, a breathing, another
     mark) among them to test each pass; the other 10 were read as whole
     words by the two models. A form is settled where both passes are sure
     of it, both have passed the test for its kind, and a further blind
     reading by an AI model upholds it; a form other than the text's is
     then set where two reviewers (AI models) find it possible there. Of
     the 82, 19 are now settled as the text has them, one is set by a
     record (`10/3` for `10/8`, 1241-b-61), 3 more were then settled as
     the text has them by editorial decision, and 59 were held. At those
     3 the question is a breathing on υ or ρ, which the test did not
     cover, and both passes were sure of the text's smooth breathing:
     `ὔσδος` (1027-a-54, 1646-b-4) is an Aeolic form, which has no rough
     breathing, and the entry of `Ρ̓άριον` (1357-a-58) says that its
     breathing is smooth. Of the 59, the holds of 34 have since ended at
     the text's form and 7 have been set by records, by editorial
     decision (below), and 18 are still held. The same step took up 11
     words, at 10 places, where an earlier check of the scans had seen
     print unlike the text: 4 records set the word the readings give
     (`ὅρμος` for `ὄρμος`, 580-b-16; `μούνῳ` for `μούναρ`, 637-b-75),
     and 7 words, at 6 places, were left as the text has them, 3 of them,
     at 2 places, not read, for want of references. Of these 7, 4 have
     since been set by records, one of them not read (`ὃς`, 649-b-60),
     and one settled as the text has it, by editorial decision (below);
     the other 2 not read, both at 518-b-55, are still left as the text
     has them.
   - **More places questioned by earlier checks** (`c145812` to `c145818`;
     the summary says "read on the scans", although no rule for the
     readings settled them). The two models then read blind, as whole
     words, 8 words prepared as reference words whose print the check of
     their boxes had seen unlike the text, the two figures of
     `11/8 = 3 2/8` (1241-b-59) and the first word of `ὕ ὖ`
     (1593-b-17). The models' tests had not measured these questions, so
     the readings settle none of them. 7 records set 7 of the 11 by
     editorial decision, not by a rule for the readings, on the readings
     together with a ground that does not rest on them: the acute before
     an enclitic (`ἄν`, 727-a-60 and 1456-a-49; `ὅν`, 1097-a-75), the
     grave of the passage quoted (`ὃς`, 1098-a-64), the short α of
     `ἀποσχημᾰτίζω` (201-a-59), and the arithmetic of the example,
     `11/3 = 3 2/3` (1241-b-59, where the records follow the Toronto copy;
     whether the American Book Company issue prints 8 there is left
     open). The other 4 were left as the text has them; 3 of these have
     since been set by records (below), and the first word of `ὕ ὖ` is
     still left as the text has it.
   - **Set by editorial decision** (`c145819` to `c145845`). For each
     place still held after these steps, each place questioned earlier
     that the two steps above left as the text has it, and the 12
     figures below, an AI model then made a recommendation under
     criteria written before any place was considered, and three
     further reviews by the same model, each made apart from the
     others, checked it: one on the Greek and the lexicon, one on the
     readings, and one on the criteria. No scan was read for this. Like
     the 7 records before them, these 27 were set by editorial
     decision, not by a rule for the readings: 22 follow the
     recommendation, and the other 5 (the 4 words where the text's form
     cannot stand and the headword `ἱμᾰτῐδάριον`, below) were set where
     it was to keep the place open. Each but one rests on a ground that
     does not rest on the readings (Greek orthography, the passage
     cited, the lexicon's own usage, or the sense of the line, as at
     `Πῑσα` and `ἵκτιδες`, and at the 12 figures, where it alone
     decides, since no reading can tell I from 1), together with the
     readings where there are any. The headword `ἱμᾰτῐδάριον` rests on
     the print alone: both readings are sure of the breve, and the check
     of its box saw it too, but nothing outside them fixes the quantity,
     and what bears on it, as the lexicon's `[-ῑδιον, Ar. ll. c.]` for
     `ἱμᾰτίδιον` (702-b-38), favours ῑ. The summaries of the others name
     the ground (such as "set by the cited verse", "set by the cited
     passage", "set by the headword", "set by the lexicon's usage", "set
     by the line's sense" or, for a figure, "Column number of an
     inscription" or "Sense number of a cross-reference"), that of
     `ἱμᾰτῐδάριον` says "corrected to the print", and none says "read on
     the scans". They set:
     - 4 words at held places where a sure reading of the comparison
       reading gives the form, none gives the text's, and the ground
       excludes the text's (`ΐδος`, 221-b-20; `Πῑσα`, 1216-a-76; `μεσόω`,
       943-b-4; `ᾱῐδας`, 21-a-53), although other sure readings give
       another form at each of them: at 2 those of the second reading or
       the comparison reading (`ᾱΐδας` at 21-a-53, `μεσίω` at 943-b-4),
       and at all 4 earlier ones, of the blind readings or the magnified
       re-reading (as `ἴδος` at 221-b-20 and `Πίσα` at 1216-a-76);
     - 4 words at held places where the text's form cannot stand, set
       although the readings split on what the print has (`ἐπανορθόω`,
       134-b-90; `ἵκτιδες`, 701-a-9; `ὀκλαδόν`, 1038-a-82; `φορβειάν`,
       1187-a-49): at each, a sure reading of the second reading gives
       the form and other sure readings another, and no sure reading of
       the comparison reading gives it (701-a-9 was not read in it); if
       the print differs there, the text corrects a misprint;
     - 6 at places questioned earlier: `ὤν` before a comma (726-a-62),
       `πόδ'` (487-b-87, Ar. Eccl. 346), `Ὄλβ.` without the quotation mark
       the OCR read from the capital's marks (1352-a-61), `ἲς` (1099-a-22,
       Il. 15. 383) and `ψελλιζομένῃ` (1753-a-83, Arist. Metaph. 1. 10, 2),
       each on a sure reading (at `ἲς` another sure reading gives `ἶς`,
       which the headword `ἴς [ῑ]` excludes, and at `ψελλιζομένῃ` an
       earlier one gives the text's `ψελλιζομένη`, which the passage
       quoted excludes), and the headword `ἱμᾰτῐδάριον` (702-b-36), whose
       ῐ now follows the print where an earlier record had taken ῑ from
       LSJ9;
     - the stop after `ἀκρ` at 54-b-31, which the other 44 of the 45
       `ἀκρ` standing alone in the text have;
     - 12 figures 1 that are I by the sense, since no reading can tell
       them apart: the column of two inscriptions (`C. I. 5594. I. 38`,
       `5640. I. 35`), which the lexicon cites by Roman columns, at 10
       places, 4 of them set by the rule above, and `παρασκευάζω B. I. 2`
       (1141-b-69, 1143-b-30).

     The same decision ended the hold of 35 places at the text's form, on
     a ground that admits it, where no sure reading of the comparison
     reading gives another form or those that do disagree and the ground
     excludes theirs, among them 48-a-56 (above), and settled one more
     questioned place as the text has it (`ὁμολογούντως`, 1051-b-11).
     The comparison reading could not read 3 of the 35 for want of
     references (520-a-17, 551-b-25, 1396-a-55), and no reading can tell
     the 1 at 48-a-56 from I, so at these 4 the ground decided without a
     comparison reading (at 520-a-17 and 1396-a-55 sure readings of the
     second reading give the text's form). At most of the 35, sure
     readings of the second reading give another form; at `ζῴδιον`
     (551-b-25) three of them give `ζᾴδιον`, so the print may differ
     there, and if it does, the text corrects a misprint. At 34 of the 35
     none of the 27 records changes the text; at 54-b-31 the word `ἀκρ`
     stands, and the record above adds the stop after it.
   - **Set by editorial decision again** (`c145846` to `c145896`). The
     places questioned since, by the checks of these records and in the
     recommendations above, with those still left as the text has them
     (above), and four kinds of fault sought over the whole text (the
     column of an inscription printed 1 where the lexicon cites that
     inscription by Roman columns, an accent the language excludes at
     its place, a sequence of letters no Greek word has or a breathing
     on a vowel that cannot take one, and a straight quotation mark
     before a capital) were then taken up in the same way, under
     criteria written before any was considered, except that for each
     of the last three kinds the three reviews checked its rule, the
     doubtful candidates and a sample of 40 of the records it proposed,
     not each recommendation. The criteria add one rule:
     where the language excludes the text's form, exactly one form fits
     the place, and no reading gives the text's form as sure, that form
     is set by editorial decision. No scan was read for this. All 51
     records follow the recommendation, and each rests on a ground that
     does not rest on the readings, together with the readings where
     there are any. They set:
     - 27 words whose form in the text the language excludes, in 28
       records (`ἀνίσχον`, divided over the line end at 551-b-24, takes
       two), by the cited verse or passage, the headword, the lexicon's
       own usage or the place of the accent: `ὄφρα` or `ὄφρ'` for the
       OCR's `ὅφρα` or `ὅφρ'` at 15 places, `ὤν` for `ὢν` before a stop
       at 4, `ἰὸς` for `ἴς` (1138-b-58, Il. 15. 464) and `ὃς` (649-b-60,
       above) among them. Their summaries name the ground ("set by the
       cited verse", "set by the cited passage", "set by the headword",
       "set by its accent"); if the print has the text's form at any of
       them, the text corrects a misprint there, and no print reading is
       recorded;
     - 18 sorts that print I, l and 1 alike, by the sense: the column of
       an inscription that the lexicon cites elsewhere by Roman columns,
       at 16 places (`C. I. 2448. I. 24`, 117-a-21; `II` for `11` at
       1153-a-80; at 684-a-75, a column of `C. I. 160`, the same citation
       names the next column, II), where at 2 the figure 1 had been set
       by the rule above; `cf. παρασκευή I. 3` (1141-a-93); and
       `C. I. 5640 I, l. 37` (1391-b-69), where the second sort is l, for
       line, since a column given twice makes no sense;
     - 5 misprints, where two readings of the scans agree, sure, on the
       printed form and no reading gives another: `μέγαλα` for `μεγάλα`
       (22-a-79, 284-b-14, 375-a-9), `μιν` for `νιν` in the verse quoted
       (Pind. P. 4. 233, 508-a-48) and `Od. 30. 301` for `Od. 20. 301`
       (1132-a-55). The text already had the printed form, so each is
       one record, with `error_in` `print` and the printed form as
       `print_reading`, and its summary says "Evident misprint of the
       print, corrected".

     The other places questioned, and the other places of the first
     kind, stay as the text has them: some are closed at its form, and
     the others wait for a reading, a further editorial decision or a
     source that decides them (3 of them have since been set: below).
     The rule for each of the other three kinds failed in a check of a
     sample, so the rule of none of them set a place, and their places
     were left as the text has them too, but for 5 accent places that
     were also among the places questioned and are set above (`ὤν` at 4
     places and `ἀνορθοῦσθαι` for `ἄνρθοῦσθαι` at 134-b-93), until
     narrower rules for the same kinds were checked (below). None of the
     19 places held (Known problems) ends.
   - **Set by editorial decision on narrower rules** (`c145897` to
     `c146110`). An AI model then split each of those three kinds into
     narrow rules, 28 in all, each written before the text was swept for
     it, and swept the text; two amendments to the rules of one kind,
     made after a first pass, only narrowed them. Three further reviews
     by the same model, each made apart from the others, checked each of
     the 25 rules that found places: one on the Greek and the lexicon,
     one on the files and the text, and one on the criteria, each over
     all the records the rule proposed, or 100 of them where it proposed
     more. A rule passed only where at least two of the three found it
     sound and none found a failure of any kind in the records of its
     sample, their evidence included. 10 passed at first, and 4 more,
     whose checks had found faults in the evidence their records give,
     not in the changes, passed when the evidence was corrected and
     checked again. By editorial decision, 214 records set all the
     places of 13 of these rules, under the rule above; for each of the
     13, all three reviews found it sound. No scan was read for this.
     They set:
     - 171 stray quotation marks, deleted: 168 before a capital that has
       its own breathing, a word or abbreviation the lexicon prints
       elsewhere without the mark (`"Ἕκτωρ` for `Ἕκτωρ`, 4-b-83), and 3
       joined to what stands before them, a word, an abbreviation or the
       omission mark (`φρένας" Ἕκτορι`, 323-a-88);
     - 15 quotation marks that the OCR read for the marks of the capital
       after them, replaced by those marks: the breathing and accent of
       a bare capital at 10 places (`"Εκτορος` for `Ἕκτορος`, 215-a-23),
       the accent of a capital that has its breathing at 3 (`"Ἑλληνα`
       for `Ἕλληνα`, 456-b-53), and, with Latin letters for Greek,
       `"Hpas` for `Ἥρας` at 2;
     - 7 quotation marks that took the word space, replaced by a space
       (`Diphil."Ἄγν.` for `Diphil. Ἄγν.`, 967-b-80, and `.."Ἕκτορα` for
       `.. Ἕκτορα`, 401-a-56);
     - 21 accents and breathings that the language excludes at their
       places: 15 circumflexes that the accent law excludes (`πλῶω` for
       `πλώω`, 1230-b-37; `ζῶει` for `ζώει` at 2 places; `δεῖελίη` for
       `δειελίη`, 328-b-12, with two accents; at 2, the ω becomes ο too,
       as the headword of the verb in -όω has it: `ἄρῶω` for `ἀρόω`,
       300-b-88, and `κορυφῶω` for `κορυφόω`, 834-b-80), 2 graves before
       a stop or a comma (`νεαρὸς.` for `νεαρός.`, 999-a-48), 3
       breathings on a genitive ending printed apart, which does not
       start a word (`ἦρος` for `ῆρος`, 743-b-16), and a breathing on
       the second vowel of a word that has a diaeresis there
       (`ἐὐσσελμος` for `ἐΰσσελμος`, 1380-b-78).

     Of the other 15 rules, 11 failed their checks and 3 found no place,
     and they set nothing; their places, and the other places of the
     three kinds, stay as the text has them. The fifteenth passed but
     was not set then: a grave on a preposition before an unaccented
     indefinite (`πρὸς τι` for `πρός τι`), at 1,428 places, might be the
     1901 print's own convention, so it waited for a reading of the
     print at a sample of those places, which showed the acute (below).
     None of the 19 places held (Known problems) ends.
   - **Set by editorial decision on two more kinds** (`c146111` to
     `c146422`). Two more kinds of fault were then sought over the whole
     text in the same way: the form of sigma (σ at the end of a word, ς
     inside one), and a straight mark or a spacing breathing before a
     capital that lacks its own breathing, which the OCR read from the
     capital's breathing. The 11 rules of the three kinds above that had
     failed were written again from what their failures showed. An AI
     model wrote narrow rules for these, 29 in all, and swept the text;
     17 were written before the text was swept for them, and the other
     12, written after the results they answer, all failed or found no
     place. One more, written before the sweep, was stopped by a first
     check of its places and replaced by a narrower one, one of the 12.
     Three further reviews by the same model, each made apart from the
     others, checked each of the 25 rules that found places, as above,
     each over all the records the rule proposed, or 100 of them where
     it proposed more, and checked 8 single places that earlier checks
     had questioned. 4 rules passed, and for each, all three reviews
     found it sound. The evidence of the records of 3 of them was then
     made again by one procedure for each kind, to name every reading,
     among them some that a review had found left out, and checked again
     each time by three further reviews, which found no failure in these
     records; that of the fourth, 10 abbreviations, was made again after
     the decision, to list every form of their letters. The other 21
     failed and 4 found no place; they set nothing, and their places,
     and the other places of the two kinds, stay as the text has them
     (about half of the spacing breathings before a capital, and most σ
     at the end of a word before a comma, a closing bracket or a
     semicolon). By editorial decision, 312 records set all the places
     of the 4 rules and 3 of the single places, under the rule above. No
     scan was read for this. They set:
     - 278 marks before a capital, taken onto the capital as its
       breathing: 267 spacing smooth breathings before a bare capital
       (`᾿Ακαδημείας` for `Ἀκαδημείας`, 13-b-50), 256 of them before Α,
       10 in abbreviations (`῾Ραπ.` for `Ῥαπ.`, 168-b-60; `'Αττ.` for
       `Ἀττ.`, 246-b-2, with a straight mark), and `'Εκάτη` for `Ἑκάτη`
       (334-b-21), by the headword;
     - 33 sigmas: 31 σ at the end of a word before a comma, a closing
       bracket or a semicolon, set to ς (`κάχρυσ` for `κάχρυς`,
       575-b-55, and at 4 more places), `βαρβάροισ θ’` for
       `βαρβάροις θ’` (1227-a-47), in a verse the lexicon quotes with ς
       at 965-b-69, and ς inside a word set to σ (`ἐκδίδοςθαι` for
       `ἐκδίδοσθαι`, 432-a-12);
     - `μέγαρα` for `μεγάλα` (405-a-86, Hdt. 5. 124), set by editorial
       decision, as 4 words were above, although the readings split on
       what the print has: all five, sure, give λ, three `μέγαλα` and
       two `μεγάλα`, and `μέγαλα` is no form of μέγας. The rule above
       reaches `μέγαρα`, a Greek word that the construction and the
       passage cited exclude there, only by extension, as reviews found;
       if the print has `μέγαλα`, the text corrects a misprint there.

     Of the other 5 single places, 4 stay as the text has them, and one
     is no error. None of the 19 places held (Known problems) ends.
   - **Set by editorial decision after a reading of the print**
     (`c146423` to `c147853`). The rule held above, a grave on a
     preposition before an unaccented indefinite, was then put to the
     print. Under a rule posted before any reading, 40 of its places
     were read blind on both copies, with only the word visible, in two
     passes, one by each of the two models, with places of known accent
     among them to test each pass: 10 with the grave (before an
     article), 10 with the acute (before a comma or a stop) and 4 where
     an earlier record had set the acute over the OCR's grave. Each pass
     read every one of these with its accent, all sure, and both read
     the acute at all 40 places, all sure, and the grave at none. By
     editorial decision, 1,428 records set all the places of the rule,
     under the rule of the criteria above, each giving the preposition
     its acute before the enclitic (`πρὸς τι` for `πρός τι`, 2-b-6):
     πρός at 774 places, περί at 439, ἐπί at 68, ὑπό at 52, παρά at 34,
     ἀπό at 31, ὑπέρ at 17, μετά at 11 and ἀντί at 2. With no grave
     among the 40, the share of the places printed with the grave is
     under about 8.3% (about 119 places; a one-sided 95% bound that
     holds however the graves fall among the prepositions, above the
     7.2% a simple random sample of 40 would give, since the sample took
     more of the seven small prepositions than their share of the
     class), if the places dropped from the sample, where the box
     around the word failed its checks or could not be placed (24 of the
     64 places tried, among them 15 of the 26 of περί), were dropped
     without regard to the accent; where the print has the grave, the
     text corrects a misprint there.

     Of the places above that waited for a reading, 14 (11 of the places
     questioned and 3 of the first kind) were also read blind under a
     rule posted before the readings, in passes of their own by the two
     models, in the same configurations as above, on both copies where
     both have the line (one of them on one copy only, since its box on
     the other was not confirmed). One is set by a record on the
     readings, where both passes are sure of the same form on both
     copies, a further blind reading upholds it, two reviewers (AI
     models) find it possible and the text's form impossible, and the
     language excludes the text's form, although the tests had not
     measured such a question: `ἁδῆω` for `ᾰῐδεω` (21-a-54), whose
     summary says "read on the scans". Two more were set by editorial
     decision, on readings that the rule allowed only to report: `ῥχος`
     for `ῠχος` (380-b-61), the genitive ending of `διῶρυξ`, which both
     passes read, sure, on the only copy that has the line, where the
     language excludes the text's form; and `Pind. P. O. 13. 123` for
     `Pind. O. 13. 123` (1109-a-23), an evident misprint, since the
     lexicon cites the passage as `Pind. O. 13. 123` at 484-a-74; both
     passes read `P. O.`, sure, on both copies. The text already had the
     printed form there, so it is one record, with `error_in` `print`
     and the printed form as `print_reading`, and its summary says
     "Evident misprint of the print, corrected". The other 11 stay as
     the text has them. None of the 19 places held (Known problems)
     ends.

   There are 147,853 corrections, all in `corrections.json`, `corrections-2.json` and `corrections-3.json`.
   Each one that changes an entry's text or references is marked at that place in the entry, with the reading before it and the reason. The 23 that change no entry's text (23 entry starts set or removed: c16833-c16843, c17547-c17552, c18442-c18443, c20253-c20254, c87681, c87686) have no mark.
4. Each entry of the lexicon is matched to its entry in the Perseus
   encoding of LSJ9 where one can be found in the same alphabetical place
   (85,482 entries), and has its id as `source.perseus_id`,
   so that the two editions can be compared entry by entry.

The OCR text is not otherwise changed: many words inside the entries
keep the OCR's misreadings. Lines are joined, words
hyphenated at a line end are joined, and the sense labels (`A.`, `II.`,
`3.`, `b.`) are found in the text and nested, but citations of authors
are not yet parsed or linked.

Like the OCR, most of the readings of the scans that the corrections rest
on were made by AI models that read images (vision-language models).

## Quality

The text of every entry is OCR. `quality` says how far the headword was
checked:

- `ocr-headword-checked` (97,554 entries):
  the headword and the start of the entry pass the checks above;
- `ocr` (2,290 entries): something makes the entry
  doubtful, and `source.review` says what:
  - `headword` (18): the headword has two accents,
    a breathing inside the word, or no breathing on its first vowel or
    on a first rho. Most of these are printed so: an accent thrown back
    by an enclitic (`οἶκόνδε`), the coronis of a crasis (`καλοκἀγαθία`)
    or a breathing after the hyphen of a compound (`θεο-ὕφαντος`). 14 of
    them have a correction record on the headword;
  - `no-accent` (122): a word of two or more
    syllables without an accent;
  - `lsj9-key` (1,733): its headword is not the
    headword of its LSJ9 entry. Mostly a breathing, accent or another mark
    differs; a few heads have other letters, such as `Φόρκυν`, which LSJ9
    enters as `Φόρκυς`, and `πρόδος`, the OCR's head for `πρόοδος`. Many of
    these are misread, but some words are printed otherwise in the two
    editions;
  - `out-of-order` (460): the start breaks the
    alphabetical order, mostly because its headword is misread;
  - `indent` (35): a start at a line the scan shows
    flush.

The checks catch misread headwords; they do not prove a headword right.
Blind samples of the corrected headwords were checked on the scans. Of 178
headwords settled with LSJ9, none had a wrong letter or breathing, and
about one in ten differs from the print, nearly always in a long or short
mark (most often a short mark LSJ9 adds that the 1901 print leaves out).
Of 145 headwords settled when the headwords that failed the checks were
read a second time, 136 match the print exactly, and none has a wrong
letter, breathing or accent.

## Known problems

- Most of the text of the entries is uncorrected OCR: letters, accents and
  breathings are misread, and an OCR slip can hide a sense label or add one
  (`I. IO` for `l. 10`). A few lines still have letters of other scripts
  (Arabic, Hebrew) where the OCR misread Greek.
- The `no-accent` and `lsj9-key` entries have not all been read on the
  scans.
- 19 places are held, where the readings of the scans, with what the
  language, the passage cited and the lexicon's own usage show, do not
  settle what the print has. At 10 the sure readings differ: some give
  the text's form, which those grounds require, and some a form they
  exclude, so whether the print has a misprint there is open (among them
  `μεγάλα`, 178-a-90, `κόπρῳ`, 760-a-32, and `ὄφρα`, 1548-b-60). At 3
  those grounds exclude the text's form (`ἵξον`, 701-a-46; `κλαύσᾰρα`,
  811-a-62; `φῷδων`, 1703-b-59), but the readings do not settle the
  other form, or its marks do not pass the checks (above). At the other
  6 nothing outside the readings fixes the form, as with the breathing
  of `ὖ` (1593-a-68, 1593-b-17). At 17 of the 19 the text has a form
  that a record put in place of the OCR's; at the other 2 it has the
  OCR's form. The dataset does not list them.
- Some sense numbers in cross-references (`v. ἔχω A. 1. 6`, 873-b-73)
  still have the figure 1 for a Roman I. In some citations of
  inscriptions the figure 1 may stand for a Roman column I where the
  text does not decide it, as in those of `C. I. 160`, whose columns the
  lexicon cites both ways (`160. 1. 81`, 571-a-62; elsewhere
  `160 II. 80` and `160. col. 2. 73`).
- A headword settled with LSJ9, and the two pointer words LSJ9 decides,
  follow LSJ9 where the 1901 print differs from it, mostly in long and
  short marks, except where a later record follows the print, as at
  `ἱμᾰτῐδάριον` (702-b-36, above). The magnified re-reading disputed 21
  headwords to which records had given LSJ9's form; the records stayed,
  under the rule that LSJ9 decides a headword the readings disagree on.
  The second reading of the held places gives that form at 18 of them,
  among them `ἄ-λειπτος` (58-a-89), `ἁδροσύνη` (24-a-29), `βαΐα`
  (271-b-78) and `ἷμα` (702-a-54). The comparison reading gives it at
  `ὔσδος` (1646-b-4), whose hold was then ended by editorial decision
  (above). The other 2 still keep LSJ9's form: at `ἕλκᾰνον` (455-a-29) and
  `ἐντᾰράσσω` (486-b-1) the readings give a form no word has. The
  summaries of all 21 say "read on the scans".
- Where the indent of a line could not be measured (about one line in
  twenty), or was measured wrong, an entry can start in the wrong place or
  a derivative can be run into the entry before it.
- 84 cross-references do not find their entry,
  among them a few amendments in the Addenda whose headword is read
  differently.
- Citations are not parsed: `citations` is empty in every entry.

Please report a misreading as an issue on this repository, with the
entry's id. Corrections are made as new records, after the last one.

## Files

The format is open-greek-lexica 0.3.0, described in
[`format.md`](format.md), with JSON Schemas in `schema/`.

| file | content |
|---|---|
| `manifest.json` | title, edition, licence, attribution, the pinned sources, the scans, counts, and every file with its size and SHA-256 |
| `entries/0001.jsonl` to `entries/0200.jsonl` | the entries in printed order, one JSON object per line, 500 per file |
| `keys.json` | lookup key -> entry ids, for headword search |
| `pages.json` | one row per printed page and column: scan, leaf, links, access, credit and the entries on it |
| `corrections.json`, `corrections-2.json` and `corrections-3.json` | every correction, in the order applied, with its inverse (in 3 files of at most 40 MiB, since GitHub warns about a file over 50 MiB: `corrections.json` holds the first records and names the other parts under `parts`, in order) |
| `aliases.json` | retired entry ids -> the ids that replace them |
| `scans/` | the Toronto copy's leaf list and page labels, as the Internet Archive serves them |
| `vectors/` | test vectors for the lookup key, the letters-only fold, the Latin transliteration and the corpus reader's words |

An entry's id is `lsj8-1901:<page>-<col>-<line>`, the place of its first
line: the printed page, the column (`a` left, `b` right) and the line in
that column (`lsj8-1901:2-a-3` for ἄβα). These ids are permanent. An id
that has to go, when entries are split or merged, is kept in
`aliases.json` with the ids that replace it.

`source.lines` gives each entry's lines: page, column and line numbers,
the scan and leaf they were read from and the strip of the leaf the OCR
read. The OCR's base text and its strip images are not published; the
manifest identifies the base text by its SHA-256.

The corrections keep, for each record, the reading before and after, a
one-line reason, the page, column, line and offset it changes, the scan
and leaf where it can be seen, and the inverse change. The working
evidence behind each record (the individual readings compared) is not part
of this repository.

## How to cite

Cite the release you used, by its tag:

> Henry George Liddell and Robert Scott, A Greek-English Lexicon, 8th
> edition (1901 printing), Open Greek OCR edition, release `lsj8-2026-12-14`
> (2026-12-14), https://github.com/open-greek/lexicon-lsj8.

`CITATION.cff` has the same in machine-readable form. Cite an entry by its
id and the release.

## Licence and attribution

The 1901 printing is in the public domain. The OCR text, its corrections
and the entry structure are released under CC BY-SA 4.0: see `LICENSE`.
Credit them as follows:

> Henry George Liddell and Robert Scott, A Greek-English Lexicon, eighth edition (Oxford: Clarendon Press, 1897; printing of 1901). OCR from the University of Toronto copy (Internet Archive), with pages from an undated American Book Company issue and the University of Illinois copies of the 1901 printing (HathiTrust), by the Open Greek project, CC BY-SA 4.0. Some headword breathings, accents, breves, macrons and letters, and the corrected form of some words in the entries, are taken from Henry George Liddell, Robert Scott, Henry Stuart Jones and Roderick McKenzie, A Greek-English Lexicon, ninth edition (Oxford: Clarendon Press, 1940), as encoded by the Perseus Digital Library, Tufts University (http://www.perseus.tufts.edu/; https://github.com/PerseusDL/lexica), CC BY-SA 4.0.

Some corrected headwords take their breathing, accent, long and short
marks, and a few their letters, from Henry George Liddell, Robert Scott,
Henry Stuart Jones and Roderick McKenzie, *A Greek-English Lexicon*, ninth
edition (Oxford: Clarendon Press, 1940), as encoded by the Perseus Digital
Library, Gregory Crane, Editor-in-Chief, Tufts University
(http://www.perseus.tufts.edu/), prepared under the supervision of Lisa
Cerrato and David Smith with funding from the National Endowment for the
Humanities: the files `grc.lsj.perseus-eng1.xml` to
`grc.lsj.perseus-eng27.xml` in `CTS_XML_TEI/perseus/pdllex/grc/lsj/` of
https://github.com/PerseusDL/lexica at commit `b1f73c08`,
released under CC BY-SA 4.0. Some corrected words, inside the entries
and in the headwords, take the form that LSJ9 prints at the same place:
the OCR differs from LSJ9 there, and a reading of the 1901 scans gives
LSJ9's form (the summary of each such record says "set from LSJ9"). A
few words that the readings of the scans do not settle, most of them
headwords and two in pointers to other entries, take LSJ9's form (the
summary says "LSJ9 decides"), and 2 headwords that later readings do
not settle keep a corrected form because it is LSJ9's headword (Known
problems). The `source.perseus_id` of an entry is the
id of its entry in that encoding. Apart from those marks and forms,
nothing of LSJ9 is included.

The page images are the University of Toronto copy, digitized by the
Internet Archive (not in copyright); the American Book Company issue in the
Internet Archive's lending library; and the University of Illinois copies,
digitized by Google (HathiTrust).
