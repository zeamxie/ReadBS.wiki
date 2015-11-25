# Welcome to the ReadBS wiki!
@author: xie186
####[Introduction](https://github.com/zeamxie/ReadBS/wiki/_new#introduction-1) 
#####&nbsp;&nbsp;&nbsp;&nbsp;[What is ReadBS?](https://github.com/zeamxie/ReadBS/wiki/_new#what-is-readbs-1)
#####&nbsp;&nbsp;&nbsp;&nbsp;[How does ReadBS work?](https://github.com/zeamxie/ReadBS/wiki/_new#how-does-readbs-work-1)
#####&nbsp;&nbsp;&nbsp;&nbsp;[Obtaining ReadBS](https://github.com/zeamxie/ReadBS/wiki/_new#obtaining-readbs-1)


## Introduction
### What is ReadBS? 
Mose bench researcher don't have any skilles of System terminal (Linux, Mac and Windows), Perl and R. ReadBS is developped to help these people analyze BS-seq data. ReadBS is a Java GUI application for analyzing DNA methylome data. ReadBS is a flexible tool for the analysis of BS-seq data and has multiple functions. ReadBS can perform read trimming, read mapping, methylation calling, differential methylation (Under construction). After finishing development, ReadBS could be considered as a BS-seq work bench. 
### How does ReadBS work?
For read trimming, ReadBS invoke SolexaQA to accomplish this task. Then ReadBS can invoke bismark to do read mapping and methylation calling. If we need to compare two methylomes, we can use ReadBS::DMR tool to identify differentially methylated regions. 
## Obtaining ReadBS