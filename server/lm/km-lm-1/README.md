# km-lm-1: Khmer language model for "Smart correction" captions

`lm.bin` is a character 8-gram model (Witten-Bell, pruned; 16.7 MB) in the
speech model's 130-symbol alphabet. The app downloads it from
`https://kve.kode4u.tech/models/km-lm-1/lm.bin` (deploy/update.sh copies it there)
and checks its SHA-256 (app/lib/asr/caption_lm.dart).

Rebuild:

```bash
python3 -I tool/asr/wiki_text.py kmwiki-latest-pages-articles.xml.bz2 > wiki.txt
python3 -I tool/asr/wiki_text.py kmwiktionary-latest-pages-articles.xml.bz2 > wikt.txt
xz -dc km.txt.xz | awk 'NR%3==0' > cc100_third.txt
python3 -I tool/asr/build_lm.py --vocab vocab.json --order 8 --max-chars 230000000 \
  --min-count 1,1,3,15,40,80,120,160 --out lm.bin wiki.txt wikt.txt cc100_third.txt
```

A new build must get a new folder (km-lm-2, ...) and new sha256/bytes in caption_lm.dart.

## Evaluation (tool/asr/decode.py, Google FLEURS km_kh test, CC BY 4.0)

Weights alpha 0.3, beta 1.5, beam 16, tuned on clips 0-299; scored on held-out clips:

| Speech model | Without | With Smart correction |
|---|---|---|
| karna-base (Standard), clips 300-770 | 16.75% CER | 14.77% CER |
| karna-large (High accuracy), clips 300-399 | 11.13% CER | 10.36% CER |

## Sources

Statistics derived from:
- Khmer Wikipedia and Khmer Wiktionary (dumps.wikimedia.org, 2026-11), CC BY-SA 4.0,
  by their contributors.
- CC-100 Khmer (data.statmt.org/cc-100, one line in three), from Common Crawl,
  used under the Common Crawl terms of use.
