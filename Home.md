# Formula fixing

In order to fix a formula using a longname, which is duplicate, we convert ![longname]! to C[Calculation_id] before generating a formula fixing script.

## Getting start

DAS will generate scripts to fixed formula (KPI) by using, PrOptima DB calculations, adaptor iar file, manual duplicate calculator mapping table, and PrOptima DB formula.

### PrOptima DB calculations VS adaptor calculations.

1. diff PrOptima DB calculations and adaptor calculations to generate mappings {DB_Calc_ID, IAR_Calc_ID}
2. collect changed PrOptima DB calculations in step 1. and generate mappings {DB_Longname, DB_Calc_ID}
3. loop formulas, and convert their ![DB_Longname]! to C[DB_Calc_ID]
4. fix each formula

#### How to reproduce it
```
java -jar das-1.1.7-SNAPSHOT-exec.jar -d ./resource/Calculations_pre.csv ./resource/huaw_utran_xmlcsv_nr18csv.iar ./resource/report ./resource/Formula_def.csv
```
Output: 
```
./calc_report/db_iar_kpi_script
```
There are three scripts, and one tool.log file.

### Jerry's manul calculation mappings

1. read the mapping file, which has three columns {iar_cid,	db_cid,	db_longname}.
2. like what we did in "PrOptima DB calculations VS adaptor calculations." to fix KPIs.

#### How to reproduce it
```
java -jar das-1.1.7-SNAPSHOT-exec.jar -m ./resource/PR61054_longname.csv ./resource/report ./resource/Formula_def.csv
```
Output: 
```
./calc_report/mapping_kpi_script
```
There are three scripts, and one tool.log file.

### How to verify?

Read the tool.log file, refer to the formula ID.

i.e.
Read the script huaw_utran_xmlcsv_nr18csv_formula_update.sql
```
	UPDATE formula_def 
	SET
	formula1 = '(C15012400[FDDCell,Half_Hour].Rollup(Time.CountNM)/[0.0]C15012400[FDDCell,Half_Hour].Rollup(Time.Count))',
	formula2 = null,
	formula3 = null,
	formula4 = null,
	formula5 = null
	WHERE id = 100010973;
```
Search formula ID 100010973 in tool.log
```
	formulaId;100010973;bef;(!UTRAN_50341687![FDDCell,Half_Hour].Rollup(Time.CountNM)/[0.0]!UTRAN_50341687![FDDCell,Half_Hour].Rollup(Time.Count))
	formulaId;100010973;aft;(C15010984[FDDCell,Half_Hour].Rollup(Time.CountNM)/[0.0]C15010984[FDDCell,Half_Hour].Rollup(Time.Count))
	Formula; Id: 100010973; Name: Huaw_utran_Fddcell_FSS_50341687_DA;formula;(C15010984[FDDCell,Half_Hour].Rollup(Time.CountNM)/[0.0]C15010984[FDDCell,Half_Hour].Rollup(Time.Count));calcIdNeeds2replace;[15010984]
```
it shows you how does DAS convert a formula longname !UTRAN_50341687! to C15010984.

grep formula ID 100010973 in the Formula_def.csv
```
	xavier@nakedsnake:~/calc_report$ grep 100010973 ./resource/Formula_def.csv 
	100010973	null	(!UTRAN_50341687![FDDCell,Half_Hour].Rollup(Time.CountNM)/[0.0]!UTRAN_50341687![FDDCell,Half_Hour].Rollup(Time.Count))	null	null	null	null	Huaw_utran_Fddcell_FSS_50341687_DA	<<not set>>
```
grep UTRAN_50341687 in tool.log
```
	.../UTRAN_50341687), id (15010984->15012400)
```
It shows you what's the longname "UTRAN_50341687" PrOptima Calc ID, and its new ID in the IAR file.

In short,
```
xavier@nakedsnake:~/calc_report/resource$ grep -r UTRAN_50341687 ./*
./Calculations_pre.csv:15010984	16440736	42	1	null	0	15012270	null	null	UTRAN_50341687	3	VS.DataDiscardRatio.Min	3	1
./Formula_def.csv:100010973	null	(!UTRAN_50341687![FDDCell,Half_Hour].Rollup(Time.CountNM)/[0.0]!UTRAN_50341687![FDDCell,Half_Hour].Rollup(Time.Count))	null	null	null	null	Huaw_utran_Fddcell_FSS_50341687_DA	<<not set>>
./huaw_utran_xmlcsv_nr18csv.iar_FILES/config/metadata/huaw_utran_xmlcsv_nr18csv/calculations_ref.txt:15012400,16440736,42,1,0,15012270,,,UTRAN_50341687,3,VS.DataDiscardRatio.Min,3,1,
```


## Notice

1. There are 6 duplicate calculaions in Jerry's mapping
```
14:58:46.252 [main] ERROR c.m.v.t.d.i.i.f.FormulaDefComparator - Fatal Error;duplicate longname in source calculations;longname=UTRAN_67178516
14:58:46.254 [main] ERROR c.m.v.t.d.i.i.f.FormulaDefComparator - Fatal Error;duplicate longname in source calculations;longname=UTRAN_67199482
14:58:46.254 [main] ERROR c.m.v.t.d.i.i.f.FormulaDefComparator - Fatal Error;duplicate longname in source calculations;longname=UTRAN_67199483
14:58:46.254 [main] ERROR c.m.v.t.d.i.i.f.FormulaDefComparator - Fatal Error;duplicate longname in source calculations;longname=UTRAN_67199484
14:58:46.254 [main] ERROR c.m.v.t.d.i.i.f.FormulaDefComparator - Fatal Error;duplicate longname in source calculations;longname=UTRAN_67199485
14:58:46.254 [main] ERROR c.m.v.t.d.i.i.f.FormulaDefComparator - Fatal Error;duplicate longname in source calculations;longname=UTRAN_67199486
```

```
iar_cid	db_cid	db_longname
15720293	15009486	UTRAN_67178516
15720293	15009411	UTRAN_67178516
15720297	15009491	UTRAN_67199482
15720297	15009418	UTRAN_67199482
15720298	15009492	UTRAN_67199483
15720298	15009419	UTRAN_67199483
15720299	15009493	UTRAN_67199484
15720299	15009420	UTRAN_67199484
15720300	15009494	UTRAN_67199485
15720300	15009421	UTRAN_67199485
15720301	15009487	UTRAN_67199486
15720301	15009422	UTRAN_67199486
```
Good news is that these longnames are not used in the formula.

I didn't merge the following scripts
```
./calc_report/mapping_kpi_script/PR61054_longname_csv_formula_update.sql
```
and
```
./calc_report/db_iar_kpi_script/huaw_utran_xmlcsv_nr18csv_formula_update.sql
```
but it should be easy to merge according to their formula ID.

The folder "./resource/report" is just a dummy folder.
We are focusing on formula fixing, no need to fix report in this case.

## Suggestion

1. Please find someone to merge and verify the scripts, before sending them to our customer.
2. If it is necessary, you can replace resources (calculation table, iar file, formula table, or Jerry's mapping table) and reproduce it via the above commands.


## 2016-12-18 update
Unfortunately it is hard to merge those two scripts, I add a new feature to consider manual mapping table, when doing DAS.

### PrOptima DB calculations VS adaptor calculations VS Jerry's manul calculation mappings.
1. diff PrOptima DB calculations and adaptor calculations to generate mappings {DB_Calc_ID, IAR_Calc_ID}
2. Read the mapping file, which has three columns {iar_cid,	db_cid,	db_longname}, append them to the diff calculator list. 
3. collect changed PrOptima DB calculations in step 1&2. and generate mappings {DB_Longname, DB_Calc_ID}
4. loop formulas, and convert their ![DB_Longname]! to C[DB_Calc_ID]
5. fix each formula

#### How to reproduce it
```
java -jar das-1.1.7-SNAPSHOT-exec.jar -dm ./resource/Calculations_pre.csv ./resource/huaw_utran_xmlcsv_nr18csv.iar ./resource/report ./resource/Formula_def.csv ./resource/PR61054_longname.csv
```
Output: 
```
./calc_report/merged
```
There are three scripts, and one tool.log file.