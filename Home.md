Welcome to the kdb- wiki!

https://en.wikipedia.org/wiki/List_of_S%26P_500_companies

PyQ Document

https://buildmedia.readthedocs.org/media/pdf/pyq/pyq-4.1.2/pyq.pdf

$echo '"J"$first .z.l' | numactl --interleave=all --physcpubind=12 /opt/q/kdb-3.6/l64/q

12

with the string from echo piped in on std in
so, it's like typing "J"$first .z.l at the interpreter like
q).z.l
"12"
"2035.01.01"
"2021.07.03"
,"1"
,"0"
,"0"
,"0"


Use of "xxd"
Look at the last 12 charts of my-pyq.tar, as suspect that "tar" "insert" an 0xA(NL line feed, new line) at the end
$tail -c 12 hal-pyq.tar | xxd
$truncate -s -X hal-pyq.tar

====================================================================================================
Query Sample #1:  the following example illustrates the use of pair-wise operation
====================================================================================================
q)f:{string[x],"-"string y}
q)f'{`abc`def`hij;til 3}
"abc - 0"
"def - 0"
"hij - 0"
q)f{`abc`def`hij;til 3}
"abc"
"def"
"hij"

===================================================================================================
Query Sample #: how to use "wj"
==================================================================================================
n:1000
MyDate:2020.02.18
t0:update `p#symbol from select from order where date=MyDate
w:(neg n;n)+\:`ordertime


=================================================================================================
Query Sample #3: how to troubleshoot "aj" type error
==================================================================================================
q)myTikcer=`GOOG
q)googTradeTbl: select from my_trade_table where date=first date, ticker=`myTicker, extime within 09:30:00 16:00:00
q)myOrderTbl: select from order type ...
q)joinTbl: aj[`extime;myOrderTbl;googTradeTbl]
`type
    [0] joinTbl:aj[`extime;myOrderTbl;googTradeTbl]

#To troubleshoot, we check if the data type on both types
q)1!select c, googTradeT:t from meta googTradeTbl  #take the first column "c" as index
q)1!select c, myOrderT:t from meta myOrderTlbl #take the first column "c" as index
q)intert:ij[1!select c, googTradeTbl:t from meta googTradeTbl; 1!select c, myOrderTbl:t from meta myOrderTbl]
q)intert
c          | googTradeT myOrderT
date       |  d         d
extime     |  n         n
qty        |  j         f
#So "qty" has different types in googTradeT and myOrderT.  That is the root cause "aj" failure

q)myOrderTbl:xcol[`time`price!`extime`trade_px;myOrderTbl]


=====================================================================================================
Query Sample: use "xcol" to rename col name
=====================================================================================================
q)t0
c1 c2 c3
---------
0 0 mi
1 1 ig
2 0 ka

q)xcols[`c2`c3!`nonsense2`nonsense3;t0]
c1  nonsense2 nonsense3
-------------------------
0 0 mi
1 1 ig
2 0 ka


=============================================================================
Query Sample: save table as "csv" file

File name is the same as table Name
=============================================================================
q) tblName: select from ajTbl ...
#save the filename before csv must be the same as tblName 
q) save `:/home/<username>tblName.csv"

=================================================================================
Query Sample: save table as "csv" file
=Convert List of type symbol and List of type float to List of Strings
=File name does NOt need to be same as table name
================================================================================
tradeTbl: update raze each string venue, " "sv/:string each venueqty from tradeTbl
`:/home/<username>/tradeTbl5.csv 0: csv 0: tradeTbl


==================================================================================
Query Sample: wj - join two tables within start time and endtime window
===================================================================================
In order to "wj", we can rename cols to "extime" during select, instead of xcols later

=The different btw "wj" and "wj1" function
== if there is no trade that happens before the window, "wj" returns the first trade that 
==   happens before the window, "wj1" returns empty

=identity function used "wj" or "wj1"
== every "time" in tbl1, follows by multiple "ordertime" in the tbl2, this is when we need to use "::", which is the identity function
===================================================================================

q)tbl1: select extime:time, orderid from order ...
q)tbl2: select extime, markettime:extime, marketqty:qty from market_trades ...
q)N:`long$10e6
q)M:`long$10e6
q)joined:wj1((tbl1`time;tbl1[`time]+N);`time;tbl1;(tbl2;(::;`ordertime)


=========================================================================
Query Sample:  use a handle and execute a query
=========================================================================
h:hsym`$"<remote hostname:port:<user>:<pass>"
h"exec ticker from select ticker from ..."

==========================================================================
Query Sample: scan a table for same symbol and same ordertime
=#1. have the same ordertime for the same symbol
=#2  still for the same symbol, where orders with ordertime on ROWS with (ordertime - n millisecond, ordertime + n millisecond) 
=#3  expands #2, for all orders, return this order and all the orders on the opposite side within the window
==========================================================================
Query for #1
q)select from mytbl where date=d, 1<(count;i) fby([] symbol;ordertime)
Query for #2
Start with one symbol, i.e. MSFT, we do not need p#symbo, we only need `s#ordertime
q)n: 10 (10 millisecond)
q)w:(neg n;n)+\:t0`ordertime
q)t1:wj1[w;`symbol`ordertime;t;(t;({count distinct x};`side))]




===============================================================================================
Query Sample: use "xbar" to get mid quote per second for a given symbol
=======================================================================================
q)midQuoteBySecond: update mid:(bestBid+bestOffer)%2 from select last bestBid, last bbQty, last bestOffer, last boQty by date , 0D00:00:01 xbar extime from market_data_table where ticker=MyTicker, extime within(0D09:30, 0D16:00)



==============================================================================================
Query Sample: in "q", the variable scope is current and does not get passed into any of the inside functions
= in order to use a variable inside function g:{[dd;time]}, where function g is inside function f:{[dd] g[dd;time]}
=   "dd", which represents date,  has to be passed into "g" function as a variable
========================================================================================

 


============================================================================================================
Query Sample: calculate PnL for a given symbol 
============================================================================================================
q) g:{trd: select from customers_order_tbl where date=x[`date], symbol=x[`ticker];
      exe:select date, ticker, price, qty, side from trad where mtype=`Fill`PartialFill;
      stats: select date, ticker, close:last price, pnl: sum(price*qty*dir), netqty:(qty*dir) from exec}
q)pnlist: g each symbolList

===========================================================================
Query Sample: get orderbook snapshot every 10 second with [execTm - 3min, execTm + 3min] window
Remember "til" has to be used with integers
===========================================================================
q)execTm:2019.02.28+09:50:01.185000t
q)startTm:execTm - 00:03
q)endTm:execTm + 00:03
q)snapshotTmList:startTm+0D00:00:10*til 1+"j"$second$div[endTm-startTm;00:00:10]

snapshotList:{[snapshotTm]
  0N!("snapshotTm=", string(snapshotTm));
  genOrderBookFunc(`ticker`snapshotTm;..)
 }each snapshotTmList

==# is used to multiple by 10
q)10#`A
`A`A`A`A`A`A`A`A`A`A

#Each order book is 2*5(level)=10 rows, and these 10 rows have the same timestamp as they are one snapshot
# 10#/:snapshotTmList  multiply each snapshotTm by 10
q)execTbl: 0!([] time:raze 10#/:snapshotTmList!raze snapshotList
q)execTbl: update raze each string venue, " "sv/:string each venueqty from execTbl


===============================================================================
Sample Query: Assign score to each level of book, assuming 5 levels
==============================================================================
scoreTbl: flip (`sym`numOrd`score`ptctSore`date)!(`symbol$();`long$();`date$())

f2:{[sym;dt]
  ordTmList:exec time from order where date=, symbol=...
  ordPxList:exec prc from order where date=, symbol=..
  obList:{[tm;sym] getOB[sym;tm; ..] }[;sym]each ordTmList;
  idxList:bin'[reverse each obList@`price;ordPxList];
  totalSocre:sum scoreD 1+idxList;
  :(count regTimeList), totalScore
 }

f3:{[dt]
  symList:exec symbol from symsByDate where date=dt;
  dtDict:symList!f2\:[symList;dt];
  dtTbl:flip `sym`numOrd`score!flip key[dtDict], 'value dtDict;
  dtTbl:update pctScore:score*1.0%numOrd from dtTbl;
  `scoreTbl upsert dtTbl
 }

show testDates:?[2;DtList]
f3 each testDates


================================================
Query Sample: get the first order in the day
=============================================
q)date: exec date from order where symbol=`myTicker
q)tt:{[d] exec orderId from order where date=d, entryTime=min time} each dates
q)raze tt

=========================================================================================================
Query example: aj on order_time, 
table1's order_time column is of type "t(time)"
table2's order_time column is of type "n(timespan)"
We have cast table1's "t" to "n" so that we can join
=========================================================================================================
q) update `timspan$order_time from table1

========================================================================================================
Query sample: the difference of using ", " and "and" in the where clause
"," - use filter conditions sequentially
"and" - use filter conditions at the same time
======================================================================================================
q)u:{[] a:2 1 2;b:3 4 5}
q)u
a b
---
2 3
1 4
2 5
q)select from us where a=2, next[b]=5
a b
---
2 3
q)select from us where a=a and next[b]=5
a b
---
1 4

-------------------------------------------------------------------------
Query Sample:   What is `length error?  When concancate, always use "for each" /:, :\
--------------------------------------------------------------------------
for example, sym2 is a list of type symbol

Concantenate with "C" for each symbol with the following query 
q)update sym3:("C", string sym2) from t
`length
q)update sym3;("C", /:string sym2) from t

------------------------------------------------------------------------------
Query Sample: how to use match?
match "~", when used with list, has to be ":\~" or "~\:"
------------------------------------------------------------------------------



