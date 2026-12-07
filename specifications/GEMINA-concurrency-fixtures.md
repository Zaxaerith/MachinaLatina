# GEMINA — Concurrent machine paper vectors
> Phase LXIII · DRAFT. Abstract interleaving enumeration, not CPU execution, simulation of cache hardware, benchmark or formal verification of an implementation. All numbers hex except counts.

## Counter fixture
Bare SC-R1, RAM 0..3FFF, code at 1000 immutable, counter aligned BE64 at 2000 initially zero. Both cores start PC1000, GPR zero. Shared code and data distinct. Atomic program:
| Address | Word | Assembly |
|---|---|---|
|1000|10200002|NVM R2,2|
|1004|1222000C|SHL R2,R2,12|
|1008|10100001|NVM R1,1|
|100C|42321000|ADDA64 R3,[R2],R1|
|1010|00000000|FIN|
Both cores finish: final counter2, old values (0,1) or (1,0) depending order; no lost update. 20 bytes of shared code. No timing claim. Nonatomic variant replaces instruction at 100C with LEG64 R3,[R2], ADD R3,R3,R1, PON64 R3,[R2], then FIN:
    24320000 13331000 25320000 00000000
Full variant 28 bytes; compare final RAM not instruction count as performance proxy. Both loads may see0, both stores write1. Of 20 interleavings of two ordered 3-event R/A/W sequences (ignoring initialization and FIN), 18 end at1, two at2. Counts are combinatorial, NOT probabilities or measured frequencies.

## Store buffering (SB)
Shared aligned BE64 X=0,Y=0 at 2000,2008, distinct words; initial setup external. Core0 PON64 X=1 then LEG64 Y->a; core1 PON64 Y=1 then LEG64 X->b. Each preserves local order. Six interleavings:
| (a,b) | Count under SC |
|---|---:|
|0,0|0|
|0,1|1|
|1,0|1|
|1,1|4|
Both zero would require SX<LY<SY<LX<SX, impossible in a total order. A future relaxed profile may allow this, not SC-R1.

## Message passing (MP)
Separate aligned BE64 D,F initially zero. Writer stores D=42 then F=1; reader loads F->f then D->d. Six interleavings: (f,d)=(0,0) count1, (0,42) count4, (1,42) count1, (1,0) forbidden. If reader sees flag1, it must see42, assuming no other writer or later reset. This is not an arbitrary multiword snapshot or source-level compiler guarantee.

## CAS lock contest
L=0. Each core uses expected0, desired1. Without release between attempts, exactly one returns old0, other old1. Winner can access protected data, loser must retry or stop; hardware does not enforce critical-section discipline. Owner releases L=0 after critical section, using SC store. No fairness or crash recovery. No actual machine execution.
