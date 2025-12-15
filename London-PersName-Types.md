## Personal Name tagging in London projects
(Abstracted from Inscriptions of Aphrodisias, Inscriptions of Roman Tripolitania, Inscriptions of Roman Cyrenaica & Inscriptions of the Northern Black Sea)

In these projects

### Each `<persName>` must take `@type`

* **attested**
   * stands for "Person attested locally"--this is most people, of course
* **emperor**
   * stands for member of imperial family
   * (in other projects involving the Greek world outside of the Roman empire we have used "**ruler**" instead of emperor, as a more catch-all term.)
* **divine**
   * divinities, including both Olympian gods, angels/saints/etc., and abstract figures such as Agathe Tyche
* **consular**
   * (not actually used, but suitable for tagging the names of eponymous consuls or archons *only* where they are used in dating formulae)
* **other**
   * primarily historical figures such as Herodotos, Pindar, occasionally used in image labels, and who fit into none of the above categories

### If you have person-list, each `<persName>` should point to it using `@ref`

(Some older projects used the deprecated `@key`.)

In IRCyr there were only authority lists for divine and imperial figures. In other projects (such as ALA 2004; IOSPE), a full prosopography of attested persons was also provided, so all `<persName>`s pointed out to person records.

* Full markup: `<persName ref="../authority/attestedpersons.xml#key">` (where "key" is shorthand for the `@xml:id` on the person record)
* Usual shorthand: `<persName ref="#key">` (good practice is to programmatically turn this in the full markup above before publication of the project; for now, indexing code works with out without full filepath)

### Index individual name forms via `@nymRef`

* `@nymRef` is on `<name>` not `<persName>`
 

on <name> rather than <perName>
This should contain a pointer to the table of regularized names, all in the nominative.
 

In practice, a full personal name tag might look something like this:

 

     <persName type="attested" key="person17"><name nymRef="#Διογένης">Δηογένου</name></persName>