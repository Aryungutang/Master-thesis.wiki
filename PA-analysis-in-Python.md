### Working in Python
>PA: Post- Author (2 mode network)

* Create the folder in C disk (C:/py)
* Copy there the data from Daria (Nets, TQ, coloring, IndexMinPQ, search, testAdd) 
* Open Python, create the path direction to created folder
```
>>> gdir = 'C:/py'
>>> import sys, os, datetime
>>> sys.path = [gdir]+sys.path
>>> from TQ import *
>>> TQ.report()

semiring =  combinatorial
add   =  add
mult  =  mul
sZero =  0
sOne  =  1
sN    =  []
sE    =  [(1, inf, 1)]
rPF   =  2

>>> TQ.sAdd(3,4)
7
>>> TQ.sMul(3,4)
12
>>> TQ.path()
>>> TQ.report()

semiring =  path
add   =  min
mult  =  add
sZero =  inf
sOne  =  0
sN    =  []
sE    =  [(1, inf, 0)]
rPF   =  2

>>> TQ.sAdd(3,4)
3
>>> TQ.sMul(3,4)
7
```
* 4. Next part of codes

```
>>> a = [(1, 5, 2), (6, 8, 1), (11, 12, 3), (14, 16, 2),
... (17, 18, 5), (19, 20, 1)]
>>> b = [(2, 3, 4), (4, 7, 3), (9, 10, 2), (13, 15, 5), (16, 21, 1)]
>>>
>>> TQ.combinatorial()
>>> s = TQ.sum(a,b)
>>> s
[(1, 2, 2), (2, 3, 6), (3, 4, 2), (4, 5, 5), (5, 6, 3), (6, 7, 4), (7, 8, 1), (9, 10, 2), (11, 12, 3), (13, 14, 5), (14, 15, 7), (15, 16, 2), (16, 17, 1), (17, 18, 6), (18, 19, 1), (19, 20, 2), (20, 21, 1)]
>>> p = TQ.prod(a,b)
>>> p
[(2, 3, 8), (4, 5, 6), (6, 7, 3), (14, 15, 10), (17, 18, 5), (19, 20, 1)]
>>> TQ.TqSummary(s)
(1, 21, 1, 7)
>>> TQ.TqSummary(p)
(2, 20, 1, 10)
```
* 5. Working well

```
>>> gdir = 'C:/py'
>>> import sys, os, datetime
>>> sys.path = [gdir]+sys.path
>>> from TQ import *
>>> from Nets import Network as N
>>> a = [(1, 5, 2), (6, 8, 1), (11, 12, 3), (14, 16, 2),
... (17, 18, 5), (19, 20, 1)]
>>> b = [(2, 3, 4), (4, 7, 3), (9, 10, 2), (13, 15, 5), (16, 21, 1)]
>>> s = TQ.sum(a,b)
>>> s
[(1, 2, 2), (2, 3, 6), (3, 4, 2), (4, 5, 5), (5, 6, 3), (6, 7, 4), (7, 8, 1), (9, 10, 2), (11, 12, 3), (13, 14, 5), (14, 15, 7), (15, 16, 2), (16, 17, 1), (17, 18, 6), (18, 19, 1), (19, 20, 2), (20, 21, 1)]
>>> cdir = 'C:/Users/Admin/Desktop/DISSER/Charts'
>>> TQmax = 12; Tmin = 0; Tmax = 21; w = 600; h = 180
>>> tit = 'temporal sum'
>>> N.TQshow(s,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
* 6. Another part of the codes with some problems
```
>>> gdir = "C:/py"
>>> wdir = "C:/Users/Admin/Desktop/DISSER/temp"
>>> ddir = "C:/Users/Admin/Desktop/DISSER"
>>> cdir = "C:/Users/Admin/Desktop/DISSER/Charts"
>>> import sys, os, re, datetime, json
>>> sys.path = [gdir]+sys.path; os.chdir(wdir)
>>> from TQ import *
>>> from Nets import Network as N
```
* This code is not working
```
PA = N.loadNetsJSON("PA.json")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: type object 'Network' has no attribute 'loadNetsJSON'
```
* But we solved it in this way
```
>>> net = wdir+"/PA.json"
>>> net
'C:/Users/Admin/Desktop/DISSER/temp/PA.json'
>>> PA = N.loadNetJSON(net)
```
* The names code is also not working for us
```
>>> namesPA
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'namesPA' is not defined
```
* Other part of the code worked and so now we can make activity distribution for some nodes
```
>>> PA._info
{'simple': False, 'mode': 2, 'multirel': False, 'temporal': True, 'Network': 'PA', 'title': 'Twitter posts and authors', 'meta': [{'date': '2019', 'title': 'data collected', 'author': 'Aryuna Radnaeva', 'email': 'aryuna.radnaeva.95@gmail.com'}, {'date': 'Sat Jun  1 14:32:59 2019', 'title': 'saved from Nets to netsJSON'}], 'legends': {'Tlabs': {'9': 'Oct-11', '10': 'Nov-11', '11': 'Dec-11', '12': 'Jan-12', '13': 'Feb-12', '14': 'Mar-12', '15': 'Apr-12', '16': 'May-12', '17': 'Jun-12', '18': 'Jul-12', '19': 'Aug-12', '20': 'Sep-12', '21': 'Oct-12', '22': 'Nov-12', '23': 'Dec-12', '24': 'Jan-13', '25': 'Feb-13', '26': 'Mar-13', '27': 'Apr-13', '28': 'May-13', '29': 'Jun-13', '30': 'Jul-13', '31': 'Aug-13', '32': 'Sep-13', '33': 'Oct-13', '34': 'Nov-13', '35': 'Dec-13', '36': 'Jan-14', '37': 'Feb-14', '38': 'Mar-14', '39': 'Apr-14', '40': 'May-14', '41': 'Jun-14', '42': 'Jul-14', '43': 'Aug-14', '44': 'Sep-14', '45': 'Oct-14', '46': 'Nov-14', '47': 'Dec-14', '48': 'Jan-15', '49': 'Feb-15', '50': 'Mar-15', '51': 'Apr-15', '52': 'May-15', '53': 'Jun-15', '54': 'Jul-15', '55': 'Aug-15', '56': 'Sep-15', '57': 'Oct-15', '58': 'Nov-15', '59': 'Dec-15', '60': 'Jan-16', '61': 'Feb-16', '62': 'Mar-16', '63': 'Apr-16', '64': 'May-16', '65': 'Jun-16', '66': 'Jul-16', '67': 'Aug-16', '68': 'Sep-16', '69': 'Oct-16', '70': 'Nov-16', '71': 'Dec-16', '72': 'Jan-17', '73': 'Feb-17', '74': 'Mar-17', '75': 'Apr-17', '76': 'May-17', '77': 'Jun-17', '78': 'Jul-17', '79': 'Aug-17', '80': 'Sep-17', '81': 'Oct-17', '82': 'Nov-17', '83': 'Dec-17', '84': 'Jan-18', '85': 'Feb-18', '86': 'Mar-18', '87': 'Apr-18'}}, 'required': {'nodes': ['id', 'mode', 'lab'], 'links': ['n1', 'n2', 'type']}, 'dim': [34305, 818], 'directed': True, 'trace': [], 'time': (9, 87)}
>>> A = list(PA.nodesMode(2))
>>> wIndeg = [ [PA._nodes[a][3]['lab'],PA.TQnetInSum(a)] for a in A ]
>>> wIndeg[1]
['Timur Osmanov', [(1, 11, 0), (11, 12, 31), (12, 13, 19), (13, 14, 8), (14, 15, 11), (15, 16, 2), (16, 21, 0), (21, 22, 1), (22, 23, 3), (23, 24, 0), (24, 25, 1), (25, 26, 0), (26, 27, 1), (27, 28, 5), (28, 29, 1), (29, 30, 6), (30, 32, 1), (32, 33, 2), (33, 34, 0), (34, 35, 5), (35, 36, 27), (36, 37, 0), (37, 38, 2), (38, 39, 4), (39, 40, 17), (40, 41, 9), (41, 42, 3), (42, 43, 14), (43, 44, 20), (44, 45, 8), (45, 46, 9), (46, 47, 2), (47, 48, 0), (48, 49, 3), (49, 50, 0), (50, 51, 5), (51, 52, 33), (52, 53, 5), (53, 55, 3), (55, 57, 0), (57, 58, 2), (58, 59, 1), (59, 60, 0), (60, 61, 9), (61, 62, 41), (62, 63, 37), (63, 64, 17), (64, 65, 19), (65, 66, 3), (66, 67, 2), (67, 68, 0), (68, 69, 1), (69, 70, 4), (70, 71, 2), (71, 72, 9), (72, 73, 2), (73, 74, 5), (74, 75, 4), (75, 76, 10), (76, 77, 3), (77, 78, 0), (78, 79, 1), (79, 80, 0), (80, 81, 5), (81, 83, 11), (83, 84, 2), (84, 85, 15), (85, 86, 4), (86, 999999999, 0)]]
>>> tq = wIndeg[1][1]
>>> TQ.TqSummary(tq)
(1, 999999999, 0, 41)
>>> TQmax = 50; Tmin = 11; Tmax = 90; w = 800; h = 500
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> tit = wIndeg[1][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='blue')
```
* Indegree counts 
```
>>> A = list(PA.nodesMode(2))
>>> wIndeg = [ [PA._nodes[a][3]['lab'],PA.TQnetInSum(a)] for a in A ]
>>> wIndeg[2]
['Victor Korb', [(1, 14, 0), (14, 15, 15), (15, 17, 7), (17, 21, 0), (21, 22, 4), (22, 23, 6), (23, 24, 10), (24, 25, 4), (25, 26, 7), (26, 27, 5), (27, 28, 2), (28, 29, 4), (29, 30, 11), (30, 31, 0), (31, 32, 2), (32, 33, 8), (33, 34, 25), (34, 35, 17), (35, 36, 9), (36, 37, 6), (37, 38, 5), (38, 39, 38), (39, 40, 56), (40, 41, 13), (41, 42, 10), (42, 43, 36), (43, 44, 1), (44, 45, 15), (45, 46, 4), (46, 47, 25), (47, 48, 40), (48, 49, 41), (49, 50, 22), (50, 51, 30), (51, 52, 95), (52, 53, 45), (53, 54, 49), (54, 55, 44), (55, 56, 31), (56, 57, 9), (57, 58, 10), (58, 59, 33), (59, 60, 27), (60, 61, 19), (61, 62, 207), (62, 63, 53), (63, 64, 145), (64, 65, 44), (65, 66, 0), (66, 67, 36), (67, 68, 23), (68, 69, 13), (69, 70, 19), (70, 71, 0), (71, 72, 13), (72, 74, 0), (74, 75, 3), (75, 76, 36), (76, 77, 15), (77, 79, 2), (79, 80, 17), (80, 81, 1), (81, 82, 6), (82, 83, 2), (83, 84, 49), (84, 85, 21), (85, 86, 36), (86, 999999999, 0)]]
>>> wIndeg[2][-1][-1]
(86, 999999999, 0)
>>> Tot = [ TQ.total(e[1]) for e in wIndeg ]
>>> L = [ i for (i,t) in enumerate(Tot) if t > 80 ]
>>> L
[0, 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 16, 18, 19, 21, 23, 25, 26, 27, 29, 30, 31, 33, 38, 44, 46, 47, 48, 50, 57, 59, 62, 67, 68, 72, 74, 81, 85, 90, 92, 95, 100, 105, 106, 107, 108, 109, 114, 115, 116, 123, 127, 130, 134, 136, 137, 144, 171, 178, 183, 186, 211, 213, 220, 263, 264, 295, 338, 345]
>>> PA._info['dim']
[34305, 818]
>>> for i in L: print(i,Tot[i],PA._nodes[34306+i][3]['lab'])
>>> wIndeg[0]
['Ivan Nizgoraev', [(1, 9, 0), (9, 10, 7), (10, 11, 108), (11, 12, 133), (12, 13, 115), (13, 14, 79), (14, 15, 122), (15, 16, 85), (16, 18, 67), (18, 19, 58), (19, 20, 9), (20, 21, 24), (21, 22, 87), (22, 23, 49), (23, 24, 16), (24, 25, 10), (25, 26, 42), (26, 27, 64), (27, 28, 77), (28, 29, 40), (29, 30, 35), (30, 31, 29), (31, 32, 56), (32, 33, 36), (33, 34, 64), (34, 35, 109), (35, 36, 56), (36, 37, 73), (37, 38, 38), (38, 39, 128), (39, 40, 101), (40, 41, 85), (41, 42, 28), (42, 43, 32), (43, 44, 30), (44, 45, 114), (45, 46, 77), (46, 47, 39), (47, 48, 118), (48, 49, 92), (49, 50, 64), (50, 51, 79), (51, 52, 249), (52, 53, 83), (53, 54, 41), (54, 55, 326), (55, 56, 158), (56, 57, 63), (57, 58, 41), (58, 59, 45), (59, 60, 33), (60, 61, 0), (61, 62, 549), (62, 63, 116), (63, 64, 372), (64, 65, 76), (65, 66, 49), (66, 67, 106), (67, 68, 222), (68, 69, 27), (69, 70, 226), (70, 71, 23), (71, 72, 145), (72, 73, 72), (73, 74, 106), (74, 75, 116), (75, 76, 136), (76, 77, 86), (77, 78, 11), (78, 79, 59), (79, 80, 184), (80, 81, 79), (81, 82, 153), (82, 83, 124), (83, 84, 245), (84, 85, 164), (85, 86, 196), (86, 87, 48), (87, 999999999, 0)]]
>>> tq = wIndeg[0][1]
>>> TQ.TqSummary(tq)
(1, 999999999, 0, 549)
>>> TQmax = 600; Tmin = 11; Tmax = 90; w = 800; h = 500
>>> tit = wIndeg[0][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='blue')
```