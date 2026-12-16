# ELAPHROS — Greek assembly G1
> Phase LXIV · DRAFT / NOT CANON · 2026-12-16. Candidate engineering terminology, not claims about historical Greek computer vocabulary. No assembler implementation.

Native source profile G1: CVL-68/RC1-L, uppercase Greek mnemonic tokens and Greek rho (Ρ) plus decimal register number 0..31, no leading zero except 0. Latin R is not Greek Ρ; no confusable folding or implicit transliteration. Decimal integers only, optional minus for signed displacement; comma, brackets, plus/minus, spaces and canonical CR LF; allow horizontal tabs as whitespace. One instruction per line, no labels, directives, expressions or comments in this bounded subset. Whitespace separates mnemonic from operands, optional around punctuation. Memory syntax Ρd,[Ρa+decimal] or Ρd,[Ρa-decimal], explicit displacement, including +0. Branch operand is signed instruction displacement relative to next PC, not byte address. Operand order follows E32 R1; all reserved fields zero. No new character allocations. Editorial Unicode spelling below represents exact Greek letter identities, not native UTF-8 source. Latin transcriptions are editorial glosses, some letters (U, J) would need a separately declared source mapping; not accepted G1 aliases. Existing Latin mnemonics remain independent notation.

|OP hex|Existing mnemonic|Greek G1|Editorial transliteration|
|---|---|---|---|
|00|FIN|ΠΑΥΣΙΣ|PAUSIS|
|01|NVM|ΑΡΙΘΜΟΣ|ARITHMOS|
|02|ALTA|ΑΝΩ|ANO|
|03|ADD|ΠΡΟΣΘΕΣΙΣ|PROSTHESIS|
|04|SVB|ΑΦΑΙΡΕΣΙΣ|APHAIRESIS|
|05|AND|ΚΑΙ|KAI|
|06|OR|Η|E|
|07|XOR|ΑΠΟΚΛΕΙΣΙΣ|APOKLEISIS|
|08|SHL|ΟΛΙΣΘΗΣΙΣ|OLISTHESIS|
|09|LEG8|ΑΝΑΓΝΩΣΙΣ8|ANAGNOSIS8|
|0A|PON32|ΓΡΑΦΗ32|GRAPHE32|
|0B|LEG32|ΑΝΑΓΝΩΣΙΣ32|ANAGNOSIS32|
|0C|PON8|ΓΡΑΦΗ8|GRAPHE8|
|0D|SI0|ΜΗΔΕΝ|MEDEN|
|0E|CALL|ΚΛΗΣΙΣ|KLESIS|
|0F|RET|ΕΠΙΣΤΡΟΦΗ|EPISTROPHE|
Η is eta, the unaccented conjunction meaning or here, not Latin H. Terminology is provisional. Protected extension service trap ΕΚΚΛΗΣΙΣ (opcode10) distinct from ΚΛΗΣΙΣ (procedure call); remaining supervisor instructions retain editorial names pending Greek terminology review.

Examples:
    ΑΡΙΘΜΟΣ Ρ1,7
    ΑΡΙΘΜΟΣ Ρ2,5
    ΠΡΟΣΘΕΣΙΣ Ρ3,Ρ1,Ρ2
    ΠΑΥΣΙΣ
Word for third instruction 0C611000, stored 00 10 61 0C. Greek mnemonic ΠΡΟΣΘΕΣΙΣ in CVL: 8F 90 8E 91 87 84 91 88 91; Greek register Ρ1 bytes 90 31; Latin R1 bytes 51 31. A complete assembler must implement exact declared encoding, reject malformed tokens/operands and report source position; no assembler or emitted binary exists.
See [E32](ELAPHROS-E32-R1.md), [CVL](CVL-68-RC1.md).
