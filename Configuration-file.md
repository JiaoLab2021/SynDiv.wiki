# Generate configuration file

## Note

* If there are large inversions between the genomes, `SyRI` will throw an exception. Please ensure that your chromosome orientations are consistent.

* All genomes must be at the chromosome level, otherwise `SyRI` will throw an exception due to inconsistent chromosome numbers.

## Step-by-Step Manual Generation

### 1. Preparation

Before begin, let's assume that your genome files are all located in the "genomes" directory.

Sample names should not contain special characters, especially `_`.

```shell
tree genomes/
    genomes/
    ├── refgenome.fa
    ├── refgenome.fa.fai
    ├── An-1.fa
    ├── An-1.fa.fai
    ├── C24.fa
    ├── C24.fa.fai
    ├── Cvi.fa
    ├── Cvi.fa.fai
    ├── Eri.fa
    ├── Eri.fa.fai
    ├── Kyo.fa
    ├── Kyo.fa.fai
    ├── Ler.fa
    ├── Ler.fa.fai
    ├── Sha.fa
    └── Sha.fa.fai
```

Please note that the chromosome names in the query genome must match those in the reference genome. Such as:

```shell
grep '>' refgenome.fa An-1.fa 
    refgenome.fa:>chr1
    refgenome.fa:>chr2
    refgenome.fa:>chr3
    refgenome.fa:>chr4
    refgenome.fa:>chr5
    An-1.fa:>chr1
    An-1.fa:>chr2
    An-1.fa:>chr3
    An-1.fa:>chr4
    An-1.fa:>chr5
    ...
```

### 2. Sample id

Store the sample names to file.

```shell
ls *.fa | grep -v 'reference' | sed 's/.fa//' > sample.id
```

### 3. Chromosome id

Store the chromosome names to file.

```shell
grep '>' genomes/refgenome.fa | sed 's/>//' > chr.id
```

### 4. Alignment (nucmer)

Perform pairwise alignments using `nucmer`, filter the alignment results with `delta-filter`, and generate coordinate files using `show-coords`.

```shell
mkdir nucmer; cd nucmer
cat ../sample.id | parallel -j 10 -k "/usr/bin/time -v nucmer -l 40 -g 90 -c 100 -b 200 -t 5 -p {} ../genomes/refgenome.fa ../genomes/{}.fa 2>{}.log" &
cat ../sample.id | parallel -j 10 -k "/usr/bin/time -v delta-filter -1 -i 90 -l 100 {}.delta 1>{}.filter.delta 2>>{}.log" & 
cat ../sample.id | parallel -j 10 -k "/usr/bin/time -v show-coords -THrd {}.filter.delta 1>{}.coords 2>>{}.log" &
```

Use `show-aligns` to generate the coordinate file for the alignment.

```shell
for k in $(cat ../chr.id); do (cat ../sample.id | parallel -j 5 -k "/usr/bin/time -v show-aligns -r {}.filter.delta ${k} ${k} 1>{}.${k}.aligns 2>>{}.log" &); done & 
cat ../sample.id | parallel -j 5 -k "for i in \$(cat ../chr.id); do cat {}."$i".aligns >> {}.aligns; done" &
```

### 5. SyRI

Use `SyRI` to find synteny blocks.

```shell
mkdir syri; cd syri
cat ../sample.id | parallel -j 20 -k "/usr/bin/time -v syri -c ../nucmer/{}.coords -d ../nucmer/{}.filter.delta -r ../genomes/refgenome.fa -q ../genomes/{}.fa --nc 5 --all --prefix {}. 2>{}.log" &
```

### 6. Check

Finally, and most importantly, ensure that the chromosome order in the `syri.out` file matches that in `aligns`. You can verify this as follows:

```shell
grep 'Alignments between' An-1.aligns
cut -f1 An-1.syri.out | uniq
```

## One-Click Generation

### 1. Requirements

* `nucmer`
* `syri`

### 2. Preparation

Before begin, you need to prepare a configuration file containing the paths to the sample genomes:

```shell
# config.txt
sample1 sample1.fa
sample2 sample2.fa
...
sampleN sampleN.fa
```

The first column is the sample name, and the second column is the path to the genome sequence. Sample names and file paths should not contain special characters, especially `_`.

### 3. Run

```shell
genome2SynDiv_config -r reference.fa -c config.txt -o SynDiv.config
```