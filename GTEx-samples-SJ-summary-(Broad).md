

# Random samples selection

Get 7 random files

`ls -1 GTEX*.out.tab | shuf -n 7 > GTEX_set1.txt`

Combine all files into a single list

`cat GTEX_set1.txt | xargs -I TAB cat TAB >> GTEX_set1.SJ.out.tab`

Once GTEx SJ files have been combined
* Sort them by chr, sj start, sj end, strand and motif
* Add uniq and multi sj counts

```shell
sort -t"	" -k1 -k2 -k3 -k4 -k5 GTEX_set1.SJ.out.tab \
  | awk -F"	" 'ALL=$7+$8 { print $0"\t"ALL }' \
  > tmp_GTEX_set1.SJ.out.tab
```

Summarise by chr, sj start, sj end, strand and motif

`datamash --sort groupby 1,2,3,4,5 max 7 max 8 max 10 count 1 < tmp_GTEX_set1.SJ.out.tab > GTEX_set1.SJ_summ.out.tab`