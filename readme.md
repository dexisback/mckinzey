- follows medallion architecture (silver/bronze/gold) depending on how clean data is 
- why tables? tables hold information about the files.so for analytics they're needed indeed
- parquet format (unlike csv which stores row after row, this stores column by column)
- why parquet?
	- analytics read a few cols across many rows 
	- compression works better(a column full of webp, webp, avif, webp compresses to nothing)
 	- files carry min/max stat per chunk 
	- its an open standard so clichouse can read it 


parquet is not human readable though 
- iceberg helps being the layer which sits on top of many paquet files and iceberg converts them to table 
- 
